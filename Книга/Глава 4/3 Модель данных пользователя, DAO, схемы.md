### О чем эта подглава
В этой части мы построим фундамент аутентификации для `TradePulse`: добавим параметры JWT в конфигурацию приложения, реализуем криптографический модуль хеширования паролей и выпуска/проверки JWT-токенов, опишем ORM-модель `User`, создадим репозиторий `UserRepository` поверх `BaseDAO`, подключим его в `UnitOfWork`, сгенерируем миграцию Alembic и определим Pydantic v2 схемы пользователей и токенов.

* **Что сделаем:** установим `pwdlib[argon2]`, `pyjwt` и `email-validator` через `uv`; расширим `Settings` в `core/config.py`; реализуем `core/security.py`; создадим модель `User` (`models/user.py`) и репозиторий `UserRepository` (`repositories/user.py`); подключим `self.users` в `UnitOfWork` (`core/uow.py`); применим миграцию таблицы `users` через Alembic; опишем схемы `schemas/user.py` и `schemas/token.py`; проверим код линтером `ruff` и строгим `mypy`.
* **Исходное состояние проекта:** зафиксирована структура проекта на начало четвертой главы (`chapter-04-structure`), эндпоинты `/health` и `/api/v1/assets` работают, а `just qa` проходит успешно.
* **Ветка в репозитории:** `chapter-04-user-layer` (итоговый срез слоя данных, схем и безопасности).

> **Что почитать для углубления:**
> * Документация `pwdlib`: работа с `PasswordHash.recommended()` (Argon2id) и проверка паролей без утечки таймингов.
> * Документация `PyJWT`: кодирование (`jwt.encode`), декодирование (`jwt.decode`), проверка `exp` и обработка `PyJWTError`.
> * Документация SQLAlchemy 2.0: декларативные колонки `Mapped`, индексы `index=True`, `unique=True` и `server_default=func.now()`.
> * Документация Pydantic v2: `EmailStr`, `Field`, `ConfigDict(from_attributes=True)` и нормализация полей через `@field_validator`.

---

### Шаг 1. Установка зависимостей и обновление конфигурации

Для хеширования паролей мы выберем современный алгоритм **Argon2id** через `pwdlib[argon2]`, а для работы с JWT — библиотеку `pyjwt`. Для валидации почтовых адресов в Pydantic-схеме `EmailStr` потребуется пакет `email-validator`.

Установим зависимости через `uv`:

```bash
uv add "pwdlib[argon2]" pyjwt email-validator
```

Теперь расширим `Settings` в `src/tradepulse/core/config.py`, добавив настройки JWT и времени жизни токенов. Обратите внимание: `jwt_secret_key`
должен задаваться в окружении (`.env` и `.env.test`), чтобы секрет не попадал в исходный код.

```python
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
	...
	
    # Параметры JWT-аутентификации
    jwt_secret_key: str = Field(..., min_length=32)
    jwt_algorithm: str = "HS256"
    access_token_expire_minutes: int = 15
    refresh_token_expire_days: int = 7


settings = Settings()  # type: ignore[call-arg]
```

*(Не забудьте добавить `JWT_SECRET_KEY` — например, сгенерированный случайный ключ длиной не менее 32 символов — в ваши `.env` и `.env.test`, а также в `.env.example` с безопасным плейсхолдером).*

---

### Шаг 2. Криптографический модуль: хеширование паролей и JWT (`core/security.py`)

Создадим файл `src/tradepulse/core/security.py`:

```bash
touch src/tradepulse/core/security.py
```

Инкапсулируем в нем:
1. Хеширование и проверку паролей (`hash_password`, `verify_password`) с помощью `pwdlib`.
2. Создание `access_token` и `refresh_token` с явным полем `"type"` в полезной нагрузке (`payload`), меткой времени и сроком жизни (`exp`).
3. Декодирование и проверку токена (`decode_token`) с контролем ожидаемого типа токена (`expected_type`), чтобы `refresh_token` нельзя было подставить вместо `access_token`.

```python
from datetime import UTC, datetime, timedelta
from typing import Any, Literal
from uuid import uuid4

import jwt
from pwdlib import PasswordHash

from tradepulse.core.config import settings

TokenType = Literal["access", "refresh"]

_password_hasher = PasswordHash.recommended()


class TokenValidationError(Exception):
    """Ошибка проверки, подписи, срока жизни или типа JWT-токена."""


def hash_password(password: str) -> str:
    """Возвращает криптографический хеш пароля."""
    return _password_hasher.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    """Проверяет соответствие открытого пароля сохраненному хешу."""
    return _password_hasher.verify(plain_password, hashed_password)


def _create_token(
    subject: str,
    token_type: TokenType,
    expires_delta: timedelta,
) -> str:
    """Формирует подписанный JWT-токен заданного типа."""
    now = datetime.now(UTC)
    expire_at = now + expires_delta
    payload: dict[str, Any] = {
        "sub": subject,
        "type": token_type,
        "jti": str(uuid4()),
        "iat": now,
        "exp": expire_at,
    }
    return jwt.encode(
        payload,
        settings.jwt_secret_key,
        algorithm=settings.jwt_algorithm,
    )


def create_access_token(user_id: int | str) -> str:
    """Создает короткоживущий access-токен."""
    return _create_token(
        subject=str(user_id),
        token_type="access",
        expires_delta=timedelta(minutes=settings.access_token_expire_minutes),
    )


def create_refresh_token(user_id: int | str) -> str:
    """Создает обновляющий refresh-токен."""
    return _create_token(
        subject=str(user_id),
        token_type="refresh",
        expires_delta=timedelta(days=settings.refresh_token_expire_days),
    )


def decode_token(
    token: str,
    expected_type: TokenType | None = None,
) -> dict[str, Any]:
    """Декодирует JWT-токен и проверяет его валидность и тип."""
    try:
        payload = jwt.decode(
            token,
            settings.jwt_secret_key,
            algorithms=[settings.jwt_algorithm],
        )
    except jwt.PyJWTError as exc:
        raise TokenValidationError("Недействительный или просроченный токен") from exc

    subject = payload.get("sub")
    token_type = payload.get("type")

    if not isinstance(subject, str) or not subject:
        raise TokenValidationError("В токене отсутствует корректный субъект (sub)")

    if expected_type is not None and token_type != expected_type:
        raise TokenValidationError(
            f"Ожидался токен типа '{expected_type}', получен '{token_type}'"
        )

    return payload
```

---

### Шаг 3. ORM-модель `User` (`models/user.py`)

Создадим модель пользователя в `src/tradepulse/models/user.py`. Используем уникальные индексы на `email` и `username`, храним `hashed_password` (никогда не сам пароль) и явно задаем `is_active` и `created_at`:

```bash
touch src/tradepulse/models/user.py
```

```python
from datetime import datetime

from sqlalchemy import Boolean, DateTime, Integer, String, func
from sqlalchemy.orm import Mapped, mapped_column

from tradepulse.core.database import Base


class User(Base):
    """ORM-модель пользователя платформы TradePulse."""

    __tablename__ = "users"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
    email: Mapped[str] = mapped_column(
        String(255),
        unique=True,
        index=True,
        nullable=False,
    )
    username: Mapped[str] = mapped_column(
        String(64),
        unique=True,
        index=True,
        nullable=False,
    )
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    is_active: Mapped[bool] = mapped_column(
        Boolean,
        default=True,
        server_default="true",
        nullable=False,
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )
```

Не забудьте импортировать `User` там, где собирается `Base.metadata` для Alembic (например, в `migrations/env.py` или в общем реестре моделей), чтобы `autogenerate` увидел таблицу `users`.

---

### Шаг 4. Репозиторий `UserRepository` и подключение к `UnitOfWork`

Создадим `src/tradepulse/repositories/user.py`, унаследовав его от нашего обобщенного `BaseDAO[User]`:

```bash
touch src/tradepulse/repositories/user.py
```

```python
from sqlalchemy.ext.asyncio import AsyncSession

from tradepulse.models.user import User
from tradepulse.repositories.base import BaseDAO


class UserRepository(BaseDAO[User]):
    """Репозиторий для работы с сущностью User."""

    def __init__(self, session: AsyncSession) -> None:
        super().__init__(model=User, session=session)

    async def get_by_email(self, email: str) -> User | None:
        """Поиск пользователя по нормализованному email."""
        return await self.find_one_or_none(email=email.strip().lower())

    async def get_by_username(self, username: str) -> User | None:
        """Поиск пользователя по username."""
        return await self.find_one_or_none(username=username.strip())
```

Теперь подключим `UserRepository` внутрь `UnitOfWork` (`src/tradepulse/core/uow.py`), чтобы `uow.users` был доступен в рамках единой транзакции наряду с `uow.assets`:

```python
from tradepulse.repositories.asset import AssetRepository
from tradepulse.repositories.user import UserRepository

Внутри интерфейса / класса UnitOfWork при входе в контекст (__aenter__):
# self._session = self._session_factory()
# self.assets = AssetRepository(self._session)
# self.users = UserRepository(self._session)
```

---

### Шаг 5. Миграция Alembic для таблицы `users`

Сгенерируем новую ревизию Alembic и применим ее к базе данных:

```bash
uv run alembic revision --autogenerate -m "create users table"
just migrate
```

Напомним: сгенерированные файлы в `migrations/versions/` уже исключены из `ruff` через `extend-exclude = ["migrations/versions"]` в `pyproject.toml` (как мы настроили в третьей главе), поэтому проверка стиля не споткнется об автогенерированный шаблон.

---

### Шаг 6. Pydantic v2 схемы пользователей и токенов

Разделим контракты на два модуля: `src/tradepulse/schemas/user.py` и `src/tradepulse/schemas/token.py`.

#### `src/tradepulse/schemas/user.py`

```bash
touch src/tradepulse/schemas/user.py
```

```python
from datetime import datetime

from pydantic import BaseModel, ConfigDict, EmailStr, Field, field_validator


class UserRegister(BaseModel):
    """Входная схема регистрации нового пользователя."""

    email: EmailStr = Field(..., examples=["trader@tradepulse.io"])
    username: str = Field(
        ...,
        min_length=3,
        max_length=64,
        pattern=r"^[a-zA-Z0-9_-]+$",
        examples=["quant_trader"],
    )
    password: str = Field(
        ...,
        min_length=8,
        max_length=128,
        examples=["StrongPass123!"],
    )

    @field_validator("email")
    @classmethod
    def normalize_email(cls, value: str) -> str:
        return value.strip().lower()

    @field_validator("username")
    @classmethod
    def normalize_username(cls, value: str) -> str:
        return value.strip()


class UserLogin(BaseModel):
    """Входная схема аутентификации по логину (email или username) и паролю."""

    login: str = Field(..., min_length=1, max_length=255, examples=["trader@tradepulse.io"])
    password: str = Field(..., min_length=1, max_length=128, examples=["StrongPass123!"])

    @field_validator("login")
    @classmethod
    def normalize_login(cls, value: str) -> str:
        cleaned = value.strip()
        return cleaned.lower() if "@" in cleaned else cleaned


class UserResponse(BaseModel):
    """Публичное представление пользователя без конфиденциальных полей."""

    model_config = ConfigDict(from_attributes=True)

    id: int
    email: EmailStr
    username: str
    is_active: bool
    created_at: datetime
```

#### `src/tradepulse/schemas/token.py`

```bash
touch src/tradepulse/schemas/token.py
```

```python
from pydantic import BaseModel, Field


class TokenPair(BaseModel):
    """Пара access- и refresh-токенов аутентификации."""

    access_token: str
    refresh_token: str
    token_type: str = "bearer"


class RefreshTokenRequest(BaseModel):
    """Запрос на обновление пары токенов по refresh-токену."""

    refresh_token: str = Field(..., min_length=1)
```

> **Грабли: Случайная утечка `hashed_password` в ответах API**  
> Никогда не включайте `hashed_password` в выходные схемы (`UserResponse`) и не возвращайте ORM-модель `User` напрямую из эндпоинта без явного преобразования в `UserResponse.model_validate(user)`. В Pydantic v2 при `model_config = ConfigDict(from_attributes=True)` в схему попадут только поля, объявленные в `UserResponse`, что гарантирует отсутствие утечки хеша пароля.

---

### Проверка слоя данных и безопасности

Проверим форматирование, строгую типизацию и текущие тесты:

```bash
uv run ruff check .
uv run mypy src
```

Оба инструмента должны отработать без ошибок, подготавливая почву для следующего шага — реализации бизнес-логики в сервисном слое.

---

### Контрольная точка
К этому моменту реализован базовый слой данных, безопасности и контрактов для аутентификации:
1. В `Settings` добавлены параметры JWT (`jwt_secret_key`, `jwt_algorithm`, сроки жизни `access` и `refresh` токенов), установлены `pwdlib[argon2]`, `pyjwt` и `email-validator`.
2. Реализованы функции хеширования паролей и выпуска/проверки `access` и `refresh` токенов в `core/security.py`.
3. Созданы модель `User`, репозиторий `UserRepository`, миграция таблицы `users`, обновлен `UnitOfWork` и описаны Pydantic-схемы `schemas/user.py` и `schemas/token.py`.

Рабочий пример кода этого этапа доступен в ветке: `https://github.com/macalistervadim/tradepulse/tree/chapter-04-user-layer`