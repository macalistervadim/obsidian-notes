### О чем эта подглава
В этой части мы соединим сервисный слой аутентификации с HTTP-транспортом FastAPI через механизм внедрения зависимостей (*Dependency Injection*): настроим извлечение Bearer-токена для OpenAPI/Swagger UI, реализуем зависимости `get_current_user`, `get_current_active_user` и типизированный алиас `CurrentUserDep`, оформим роутер `/api/v1/auth`, подключим его в `main.py`, защитим маршруты активов и приведем в порядок типизацию (`mypy`), миграции (`alembic`) и интеграционные тесты (`pytest`).

* **Что сделаем:** обновим `IUnitOfWork` и `UnitOfWork` (`src/tradepulse/core/uow.py`), чтобы в протоколе и сессии появился атрибут `users`; добавим `oauth2_scheme`, `AuthServiceDep`, `get_current_user`, `get_current_active_user` и `CurrentUserDep` в `src/tradepulse/api/dependencies.py`; реализуем роутер аутентификации (`POST /register`, `POST /login`, `POST /refresh`, `GET /me`) в `src/tradepulse/api/v1/auth.py` и подключим его в `src/tradepulse/main.py`; защитим маршруты активов через `CurrentUserDep`; убедимся, что модель `User` импортирована для Alembic и миграция применена; обновим `tests/integration/api/v1/test_assets.py` и добавим `tests/unit/test_security.py` и `tests/integration/api/v1/test_auth.py`; прогоним `just fix` и `just qa`.
* **Исходное состояние проекта:** реализованы конфигурация JWT (`core/config.py` с `JWT_SECRET_KEY` в `.env` и `.env.test`), модуль безопасности (`core/security.py`), модель `User`, репозиторий `UserRepository`, Pydantic-схемы `schemas/user.py` и `schemas/token.py`, а также сервисный слой `AuthService` (по итогам подглавы 4.4).
* **Ветка в репозитории:** `chapter-04-auth-di` (итоговый срез зависимостей, роутеров и тестов аутентификации).

> **Что почитать для углубления:**
> * Официальная документация FastAPI: разделы *«Dependencies»*, *«Sub-dependencies»* и *«OAuth2 with Password (and hashing), Bearer with JWT tokens»*.
> * RFC 6750 (*The OAuth 2.0 Authorization Framework: Bearer Token Usage*) — формат заголовка `Authorization: Bearer <token>` и заголовок ответа `WWW-Authenticate: Bearer`.
> * Документация `mypy` и `pytest`: работа с `Protocol` (`IUnitOfWork`), тестирование защищенных маршрутов с заголовком `Authorization` и контроль миграций перед запуском тестов.

---

### Шаг 1. Добавляем `users` в `IUnitOfWork` и `UnitOfWork` (`core/uow.py`)

Прежде чем писать зависимости и роутеры, проверим `src/tradepulse/core/uow.py`. Поскольку `AuthService` и `get_current_user` работают с абстракцией `IUnitOfWork`, в самом интерфейсе `IUnitOfWork` и в классе `UnitOfWork` обязательно должно быть объявлено поле `users: UserRepository`:

```python
from tradepulse.repositories.asset import AssetRepository
from tradepulse.repositories.user import UserRepository


class IUnitOfWork(Protocol):
    assets: AssetRepository
    users: UserRepository
    # ... остальные методы протокола (__aenter__, __aexit__, commit, rollback) ...


class UnitOfWork:
    assets: AssetRepository
    users: UserRepository
    # ...
    async def __aenter__(self) -> "UnitOfWork":
        self._session = self._session_factory()
        self.assets = AssetRepository(self._session)
        self.users = UserRepository(self._session)
        return self
```

Если забыть прописать `users` в `IUnitOfWork`, строгий `mypy` сразу остановит проверку с ошибкой `"IUnitOfWork" has no attribute "users" [attr-defined]`.

---

### Шаг 2. Зависимости аутентификации в `src/tradepulse/api/dependencies.py`

Вместо ручного парсинга заголовка `Authorization` и повторной проверки токена в каждом обработчике соберем цепочку зависимостей:

1. **`oauth2_scheme` (`OAuth2PasswordBearer`):** извлекает Bearer-токен из заголовка `Authorization` и добавляет схему авторизации в OpenAPI (`/openapi.json` и Swagger UI `/docs`).
2. **`AuthServiceDep`:** создает `AuthService(uow=uow)` поверх зависимости `UOWDep`.
3. **`get_current_user`:** декодирует токен с `expected_type="access"`, проверяет `sub`, загружает пользователя через `uow.users.get_by_id(...)` и при любой ошибке выбрасывает `401 Unauthorized` с заголовком `WWW-Authenticate: Bearer`.
4. **`get_current_active_user` и `CurrentUserDep`:** проверяют активность аккаунта (`is_active`) и дают удобный алиас `CurrentUserDep = Annotated[User, Depends(get_current_active_user)]`.

Обновим `src/tradepulse/api/dependencies.py`:

```python
from typing import Annotated

from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

from tradepulse.core.security import TokenValidationError, decode_token
from tradepulse.core.uow import IUnitOfWork, UnitOfWork
from tradepulse.models.user import User
from tradepulse.services.auth import AuthService

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")


async def get_uow() -> ...:
    """Существующий генератор UnitOfWork из предыдущих глав."""
    uow = UnitOfWork()
    async with uow:
        yield uow


UOWDep = Annotated[IUnitOfWork, Depends(get_uow)]


def get_auth_service(uow: UOWDep) -> AuthService:
    """Создает экземпляр AuthService в рамках текущей транзакции UoW."""
    return AuthService(uow=uow)


AuthServiceDep = Annotated[AuthService, Depends(get_auth_service)]


async def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    uow: UOWDep,
) -> User:
    """Проверяет access-токен и возвращает ORM-модель текущего пользователя."""
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Недействительные или просроченные учетные данные",
        headers={"WWW-Authenticate": "Bearer"},
    )

    try:
        payload = decode_token(token, expected_type="access")
    except TokenValidationError as exc:
        raise credentials_exception from exc

    subject = payload.get("sub")
    if not isinstance(subject, str) or not subject.isdigit():
        raise credentials_exception

    user = await uow.users.get_by_id(int(subject))
    if user is None:
        raise credentials_exception

    return user


async def get_current_active_user(
    current_user: Annotated[User, Depends(get_current_user)],
) -> User:
    """Гарантирует, что учетная запись пользователя активна."""
    if not current_user.is_active:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Учетная запись деактивирована",
        )
    return current_user


CurrentUserDep = Annotated[User, Depends(get_current_active_user)]
```

---

### Шаг 3. Роутер аутентификации (`src/tradepulse/api/v1/auth.py`) и подключение в `main.py`

Создадим файл `src/tradepulse/api/v1/auth.py`:

```bash
touch src/tradepulse/api/v1/auth.py
```

Опишем в нем четыре маршрута:
* `POST /api/v1/auth/register` — регистрация пользователя (`201 Created`, возвращает `UserResponse`).
* `POST /api/v1/auth/login` — вход по `UserLogin` (`200 OK`, возвращает `TokenPair`).
* `POST /api/v1/auth/refresh` — обновление пары токенов по `RefreshTokenRequest` (`200 OK`, возвращает `TokenPair`).
* `GET /api/v1/auth/me` — получение профиля текущего пользователя (`200 OK`, возвращает `UserResponse`).

```python
from fastapi import APIRouter, HTTPException, status

from tradepulse.api.dependencies import AuthServiceDep, CurrentUserDep
from tradepulse.schemas.token import RefreshTokenRequest, TokenPair
from tradepulse.schemas.user import UserLogin, UserRegister, UserResponse
from tradepulse.services.auth import (
    InactiveUserError,
    InvalidCredentialsError,
    InvalidTokenError,
    UserAlreadyExistsError,
)

router = APIRouter(prefix="/auth", tags=["Auth"])


@router.post(
    "/register",
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Регистрация нового пользователя",
)
async def register(
    payload: UserRegister,
    auth_service: AuthServiceDep,
) -> UserResponse:
    try:
        user = await auth_service.register(payload)
    except UserAlreadyExistsError as exc:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail=str(exc),
        ) from exc

    return UserResponse.model_validate(user)


@router.post(
    "/login",
    response_model=TokenPair,
    summary="Вход в систему и получение пары JWT-токенов",
)
async def login(
    payload: UserLogin,
    auth_service: AuthServiceDep,
) -> TokenPair:
    try:
        user = await auth_service.authenticate(payload)
    except InvalidCredentialsError as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=str(exc),
            headers={"WWW-Authenticate": "Bearer"},
        ) from exc
    except InactiveUserError as exc:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail=str(exc),
        ) from exc

    return auth_service.issue_token_pair(user)


@router.post(
    "/refresh",
    response_model=TokenPair,
    summary="Обновление пары токенов по refresh-токену",
)
async def refresh_tokens(
    payload: RefreshTokenRequest,
    auth_service: AuthServiceDep,
) -> TokenPair:
    try:
        return await auth_service.refresh(payload)
    except InvalidTokenError as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=str(exc),
            headers={"WWW-Authenticate": "Bearer"},
        ) from exc
    except InactiveUserError as exc:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail=str(exc),
        ) from exc


@router.get(
    "/me",
    response_model=UserResponse,
    summary="Профиль текущего аутентифицированного пользователя",
)
async def read_current_user(current_user: CurrentUserDep) -> UserResponse:
    return UserResponse.model_validate(current_user)
```

Теперь подключим `auth.router` в `src/tradepulse/main.py`:

```python
from tradepulse.api.v1 import assets, auth

app.include_router(auth.router, prefix="/api/v1")
app.include_router(assets.router, prefix="/api/v1")
```

Убедитесь, что в `src/tradepulse/api/v1/auth.py` на верхнем уровне определен объект `router = APIRouter(...)` и что в `src/tradepulse/api/v1/__init__.py` нет циклического импорта или перезаписи имени `auth` — иначе `mypy` выдаст ошибку `Module has no attribute "router" [attr-defined]`.

---

### Шаг 4. Защита эндпоинтов активов через `CurrentUserDep`

Подключим `current_user: CurrentUserDep` к операциям с активами в `src/tradepulse/api/v1/assets.py`:

```python
from fastapi import APIRouter, HTTPException, status

from tradepulse.api.dependencies import CurrentUserDep, UOWDep
from tradepulse.schemas.asset import AssetCreate, AssetResponse

router = APIRouter(prefix="/assets", tags=["Assets"])


@router.post(
    "",
    response_model=AssetResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Регистрация нового актива",
)
async def create_asset(
    payload: AssetCreate,
    uow: UOWDep,
    current_user: CurrentUserDep,
) -> AssetResponse:
    _ = current_user
    existing_asset = await uow.assets.get_by_ticker(payload.ticker)
    if existing_asset:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail=f"Актив с тикером '{payload.ticker}' уже зарегистрирован в системе",
        )

    asset = await uow.assets.add(
        ticker=payload.ticker.upper(),
        name=payload.name,
        asset_type=payload.asset_type,
        current_price=payload.current_price,
    )
    return AssetResponse.model_validate(asset)


@router.get(
    "/{ticker}",
    response_model=AssetResponse,
    summary="Получение актива по тикеру",
)
async def get_asset(
    ticker: str,
    uow: UOWDep,
    current_user: CurrentUserDep,
) -> AssetResponse:
    _ = current_user
    asset = await uow.assets.get_by_ticker(ticker)
    if not asset:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Актив с тикером '{ticker}' не найден",
        )
    return AssetResponse.model_validate(asset)
```

---

### Шаг 5. Перед запуском тестов: миграция таблицы `users` и обновление тестов активов

После добавления `CurrentUserDep` в `assets.py` запросы к `/api/v1/assets` без заголовка `Authorization` начинают возвращать `401 Unauthorized`. Поэтому до запуска `just qa` нужно выполнить два подготовительных действия:

1. **Убедиться, что `User` импортирован в реестре моделей (`src/tradepulse/models/__init__.py`)** и сгенерирована/применена миграция Alembic для таблицы `users`:
   ```python
   from tradepulse.models.asset import Asset
   from tradepulse.models.user import User

   __all__ = ["Asset", "User"]
   ```
   ```bash
   uv run alembic revision --autogenerate -m "create users table"
   just migrate
   ```
   *(Если пропустить этот шаг, тесты упадут с `sqlalchemy.exc.ProgrammingError: relation "users" does not exist` — в том числе при обращении к БД в фикстурах или при очистке таблиц).*

2. **Обновить `tests/integration/api/v1/test_assets.py`:** добавить фикстуру `auth_headers` (регистрирует тестового пользователя, логинится через `/api/v1/auth/login` и возвращает `{"Authorization": f"Bearer {token}"}`) и передавать `headers=auth_headers` в запросы к `/api/v1/assets`.

```python
from decimal import Decimal

from httpx import AsyncClient
import pytest
from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncEngine, AsyncSession

from tradepulse.models.asset import Asset

pytestmark = pytest.mark.integration


@pytest.fixture
async def auth_headers(async_client: AsyncClient) -> dict[str, str]:
    """Регистрирует пользователя, логинится и возвращает заголовок Authorization."""
    register_payload = {
        "email": "assets_tester@tradepulse.io",
        "username": "assets_tester",
        "password": "StrongPassword123!",
    }
    register_response = await async_client.post("/api/v1/auth/register", json=register_payload)
    assert register_response.status_code == 201

    login_response = await async_client.post(
        "/api/v1/auth/login",
        json={
            "login": "assets_tester@tradepulse.io",
            "password": "StrongPassword123!",
        },
    )
    assert login_response.status_code == 200
    token = login_response.json()["access_token"]
    return {"Authorization": f"Bearer {token}"}


async def test_create_asset_success(
    async_client: AsyncClient,
    test_engine: AsyncEngine,
    auth_headers: dict[str, str],
) -> None:
    """Успешное создание актива через API и проверка записи в таблице assets."""
    payload = {
        "ticker": "aapl",
        "name": "Apple Inc.",
        "asset_type": "stock",
        "current_price": "225.5000",
    }

    response = await async_client.post("/api/v1/assets", json=payload, headers=auth_headers)

    assert response.status_code == 201
    body = response.json()
    assert body["id"] == 1
    assert body["ticker"] == "AAPL"
    assert body["name"] == "Apple Inc."
    assert body["asset_type"] == "stock"
    assert Decimal(body["current_price"]) == Decimal("225.5000")
    assert "created_at" in body

    async with AsyncSession(test_engine) as session:
        result = await session.execute(select(Asset).where(Asset.ticker == "AAPL"))
        db_asset = result.scalar_one_or_none()
        assert db_asset is not None
        assert db_asset.name == "Apple Inc."
        assert db_asset.current_price == Decimal("225.5000")


async def test_create_duplicate_asset_returns_conflict(
    async_client: AsyncClient,
    test_engine: AsyncEngine,
    auth_headers: dict[str, str],
) -> None:
    """Попытка создать дубликат тикера возвращает 409 Conflict и не плодит записи."""
    payload = {
        "ticker": "BTC",
        "name": "Bitcoin",
        "asset_type": "crypto",
        "current_price": "68500.0000",
    }
    first_response = await async_client.post("/api/v1/assets", json=payload, headers=auth_headers)
    assert first_response.status_code == 201

    duplicate_payload = {
        "ticker": "btc",
        "name": "Bitcoin Duplicate",
        "asset_type": "crypto",
        "current_price": "69000.0000",
    }
    second_response = await async_client.post(
        "/api/v1/assets",
        json=duplicate_payload,
        headers=auth_headers,
    )

    assert second_response.status_code == 409
    assert "BTC" in second_response.json()["detail"]

    async with AsyncSession(test_engine) as session:
        count_result = await session.execute(select(func.count()).select_from(Asset))
        assert count_result.scalar_one() == 1


async def test_get_asset_by_ticker_success(
    async_client: AsyncClient,
    auth_headers: dict[str, str],
) -> None:
    """Получение созданного актива по тикеру без учета регистра."""
    await async_client.post(
        "/api/v1/assets",
        json={
            "ticker": "MSFT",
            "name": "Microsoft Corporation",
            "asset_type": "stock",
            "current_price": "420.1500",
        },
        headers=auth_headers,
    )

    response = await async_client.get("/api/v1/assets/msft", headers=auth_headers)

    assert response.status_code == 200
    data = response.json()
    assert data["ticker"] == "MSFT"
    assert data["name"] == "Microsoft Corporation"


async def test_get_nonexistent_asset_returns_not_found(
    async_client: AsyncClient,
    auth_headers: dict[str, str],
) -> None:
    """Запрос несуществующего актива возвращает 404 Not Found."""
    response = await async_client.get("/api/v1/assets/UNKNOWN_TICKER", headers=auth_headers)

    assert response.status_code == 404
    assert "UNKNOWN_TICKER" in response.json()["detail"]


async def test_create_asset_invalid_json_returns_422(
    async_client: AsyncClient,
    auth_headers: dict[str, str],
) -> None:
    """Передача отрицательной цены через HTTP отклоняется FastAPI со статусом 422."""
    invalid_payload = {
        "ticker": "TSLA",
        "name": "Tesla Inc.",
        "asset_type": "stock",
        "current_price": "-100.00",
    }

    response = await async_client.post(
        "/api/v1/assets",
        json=invalid_payload,
        headers=auth_headers,
    )

    assert response.status_code == 422
```

---

### Шаг 6. Тесты безопасности и аутентификации (`test_security.py` и `test_auth.py`)

Добавим модульный тест `tests/unit/test_security.py` и интеграционный тест `tests/integration/api/v1/test_auth.py`.

#### `tests/unit/test_security.py`

```bash
touch tests/unit/test_security.py
```

```python
import pytest

from tradepulse.core.security import (
    TokenValidationError,
    create_access_token,
    create_refresh_token,
    decode_token,
    hash_password,
    verify_password,
)

pytestmark = pytest.mark.unit


def test_password_hashing_and_verification() -> None:
    """Хеш отличается от исходного пароля и корректно проверяется."""
    raw_password = "SuperSecretPassword123!"
    hashed = hash_password(raw_password)

    assert hashed != raw_password
    assert verify_password(raw_password, hashed) is True
    assert verify_password("WrongPassword", hashed) is False


def test_access_and_refresh_token_lifecycle() -> None:
    """Выпуск и декодирование access/refresh токенов с проверкой типа."""
    access = create_access_token(user_id=42)
    refresh = create_refresh_token(user_id=42)

    access_payload = decode_token(access, expected_type="access")
    refresh_payload = decode_token(refresh, expected_type="refresh")

    assert access_payload["sub"] == "42"
    assert access_payload["type"] == "access"
    assert refresh_payload["sub"] == "42"
    assert refresh_payload["type"] == "refresh"

    with pytest.raises(TokenValidationError):
        decode_token(refresh, expected_type="access")


def test_invalid_token_raises_error() -> None:
    """Поврежденная строка токена вызывает TokenValidationError."""
    with pytest.raises(TokenValidationError):
        decode_token("not.a.valid.jwt", expected_type="access")
```

#### `tests/integration/api/v1/test_auth.py`

```bash
touch tests/integration/api/v1/test_auth.py
```

```python
from httpx import AsyncClient
import pytest

pytestmark = pytest.mark.integration


async def test_register_login_me_and_refresh_flow(async_client: AsyncClient) -> None:
    """Полный сквозной сценарий: регистрация -> вход -> /me -> обновление токенов."""
    register_resp = await async_client.post(
        "/api/v1/auth/register",
        json={
            "email": "Trader@TradePulse.IO",
            "username": "trader_one",
            "password": "StrongPassword123!",
        },
    )
    assert register_resp.status_code == 201
    user_data = register_resp.json()
    assert user_data["email"] == "trader@tradepulse.io"
    assert user_data["username"] == "trader_one"
    assert "hashed_password" not in user_data

    dup_resp = await async_client.post(
        "/api/v1/auth/register",
        json={
            "email": "trader@tradepulse.io",
            "username": "another_user",
            "password": "StrongPassword123!",
        },
    )
    assert dup_resp.status_code == 409

    bad_login_resp = await async_client.post(
        "/api/v1/auth/login",
        json={
            "login": "trader@tradepulse.io",
            "password": "WrongPassword!",
        },
    )
    assert bad_login_resp.status_code == 401

    login_resp = await async_client.post(
        "/api/v1/auth/login",
        json={
            "login": "trader@tradepulse.io",
            "password": "StrongPassword123!",
        },
    )
    assert login_resp.status_code == 200
    tokens = login_resp.json()
    assert tokens["token_type"] == "bearer"
    assert tokens["access_token"]
    assert tokens["refresh_token"]

    unauthorized_me = await async_client.get("/api/v1/auth/me")
    assert unauthorized_me.status_code == 401

    me_resp = await async_client.get(
        "/api/v1/auth/me",
        headers={"Authorization": f"Bearer {tokens['access_token']}"},
    )
    assert me_resp.status_code == 200
    assert me_resp.json()["id"] == user_data["id"]

    refresh_resp = await async_client.post(
        "/api/v1/auth/refresh",
        json={"refresh_token": tokens["refresh_token"]},
    )
    assert refresh_resp.status_code == 200
    new_tokens = refresh_resp.json()
    assert new_tokens["access_token"]
    assert new_tokens["refresh_token"]


async def test_protected_assets_endpoint_requires_auth(async_client: AsyncClient) -> None:
    """Анонимный запрос к защищенному маршруту /api/v1/assets/AAPL возвращает 401."""
    resp = await async_client.get("/api/v1/assets/AAPL")
    assert resp.status_code == 401
```

---

### Шаг 7. Финальная проверка качества (`just fix` и `just qa`)

Прогоним форматирование и полный конвейер проверки:

```bash
just fix
just qa
```

> **Грабли: Частые ошибки при подключении аутентификации и прогоне тестов**  
> 1. **`"IUnitOfWork" has no attribute "users"` в `mypy`:** добавьте `users: UserRepository` не только в `UnitOfWork`, но и в протокол/базовый класс `IUnitOfWork` (`src/tradepulse/core/uow.py`).  
> 2. **`Module has no attribute "router"` в `src/tradepulse/main.py`:** убедитесь, что в `src/tradepulse/api/v1/auth.py` объявлен `router = APIRouter(...)` и отсутствует циклический импорт или теневой импорт в `src/tradepulse/api/v1/__init__.py`.  
> 3. **`relation "users" does not exist` при запуске `pytest`:** убедитесь, что `User` импортирован в `src/tradepulse/models/__init__.py` (чтобы `Base.metadata` содержала таблицу `users`), сгенерирована миграция Alembic и применена команда `just migrate`.  
> 4. **Массовый `401 Unauthorized` в старых тестах `/api/v1/assets`:** после добавления `CurrentUserDep` анонимные запросы к роутерам активов перестают проходить — добавьте в тесты заголовок `Authorization: Bearer <access_token>`.  
> 5. **Попытка передать `refresh_token` в `Authorization: Bearer ...`:** `get_current_user` проверяет `expected_type="access"`, поэтому `refresh_token` в заголовке авторизации будет отклонен с `401`.

---

### Контрольная точка
К этому моменту реализована и проверена полная цепочка аутентификации на базе JWT:
1. В `IUnitOfWork` и `UnitOfWork` добавлен репозиторий `users`, а в `api/dependencies.py` настроены `oauth2_scheme`, `AuthServiceDep`, `get_current_user`, `get_current_active_user` и `CurrentUserDep`.
2. Реализован роутер `/api/v1/auth` (`/register`, `/login`, `/refresh`, `/me`), подключенный в `main.py`, а маршруты активов защищены через `CurrentUserDep`.
3. Применена миграция таблицы `users`, обновлены тесты активов с учетом авторизации, добавлены тесты `test_security.py` и `test_auth.py` и проверен конвейер `just qa`.

Рабочий пример кода этого этапа доступен в ветке:  
`https://github.com/macalistervadim/tradepulse/tree/chapter-04-auth-di`