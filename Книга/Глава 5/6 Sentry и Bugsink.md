## 5.6. Sentry / Bugsink

### О чем эта подглава
В этой части мы подключим сбор ошибок и исключений в `TradePulse` через `sentry-sdk`, разберем **self-hosted Bugsink** как легкую и совместимую с Sentry SDK альтернативу, добавим сервис `bugsink` в единый `docker-compose.yml` через `profiles` (`observability`) в сети `tradepulse-network` с учетом проверки `security.W009` (`SECRET_KEY` длиной от 50 символов), реализуем **middleware для группировки ошибок по запросам** (`fingerprint` + контекст запроса) и главное — пройдем **весь рабочий цикл использования Bugsink**: от входа в интерфейс и получения DSN до разбора стектрейса, поиска по `request_id`, закрытия инцидента и контроля регрессий.

* **Что сделаем:** установим `sentry-sdk[fastapi]` через `uv`; добавим настройки `sentry_dsn`, `sentry_traces_sample_rate` и `sentry_send_default_pii` в реальный класс `Settings` (`src/tradepulse/core/config.py`) и обновим `.env`, `.env.test` и `.env.example`; расширим `src/tradepulse/core/telemetry.py` инициализацией `sentry_sdk` с `before_send` и отключением отправки в `test` и при пустом DSN; напишем `RequestErrorGroupingMiddleware` в `src/tradepulse/api/middleware.py` для группировки ошибок по контексту HTTP-запроса (метод, шаблон маршрута, тип ошибки и `request_id` в тегах/контексте); добавим `bugsink` в `docker-compose.yml` с профилем `observability`, портом `8001:8000` и требованием длинного `BUGSINK_SECRET_KEY` (от 50 символов); разберем на практике работу с веб-интерфейсом Bugsink, тегами и статусами инцидентов; добавим тесты и прогоним `just fix` и `just qa`.
* **Исходное состояние проекта:** подключен `Logfire` (`chapter-05-logfire`), в `Settings` используются `ENVIRONMENT`, `DEBUG`, `POSTGRES_*`, параметры пула соединений, вычисляемое свойство `database_url`, JWT-настройки, `cors_origins` и параметры `Logfire`, инфраструктура описана в `docker-compose.yml` через `profiles`, а конвейер `just qa` проходит успешно.
* **Ветка в репозитории:** `chapter-05-sentry-bugsink` (итоговый срез трекинга ошибок и middleware группировки).

> **Что почитать для углубления:**
> * Документация Bugsink (`bugsink.com/docs`) — запуск self-hosted Bugsink через Docker / Docker Compose, совместимость с Sentry SDK, работа с DSN и правила группировки событий.
> * Документация Sentry Python SDK (`docs.sentry.io`) — `sentry_sdk.init()`, `FastApiIntegration`, `StarletteIntegration`, хуки `before_send` и кастомный `fingerprint`.

---

### Зачем нужен Sentry / Bugsink и как это выглядит в реальной работе

Трассировка в `Logfire` помогает проследить путь конкретного запроса, а **трекер ошибок** отвечает на другой критически важный вопрос: *какие необработанные исключения и сбои регулярно ломают работу сервиса в продакшене, сколько запросов они задели и где именно в коде упал стек вызовов?*

Полноценный self-hosted Sentry требует тяжелой инфраструктуры и заметных ресурсов сервера. **Bugsink** предлагает легкий путь для команды или соло-разработчика:
* **Полная совместимость с `sentry-sdk`:** меняете только `SENTRY_DSN` на адрес вашего инстанса Bugsink — код приложения и SDK остаются теми же.
* **Легкий self-hosted запуск:** поднимается тем же `docker-compose.yml` в одном профиле `observability` рядом с `postgres`, `api` / `api-dev` и `mailpit`, без создания отдельных дублирующих compose-файлов и без конфликтов портов.
* **Практическая польза при разборе багов:** вместо чтения сырых логов за весь день вы видите сгруппированные инциденты (*issues*), счетчик повторений, стек вызовов с локальными переменными, теги (`request_id`, `http.method`, `http.route`) и жизненный цикл задачи (*Resolve*, *Mute*, повторное открытие при регрессии).

---

### Шаг 1. Установка `sentry-sdk[fastapi]` и обновление конфигурации (`core/config.py`)

Установим `sentry-sdk` с интеграцией FastAPI через `uv`:

```bash
uv add "sentry-sdk[fastapi]"
```

Добавим поля `sentry_dsn`, `sentry_traces_sample_rate` и `sentry_send_default_pii` в класс `Settings` (`src/tradepulse/core/config.py`):

```python
from typing import Literal

from pydantic import Field, computed_field, field_validator
from pydantic_core import MultiHostUrl
from pydantic_settings import BaseSettings, SettingsConfigDict

LogfireSendMode = bool | Literal["if-token-present"] | None


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )

    # Базовые параметры окружения
    ENVIRONMENT: str = "development"
    DEBUG: bool = False

    # Параметры подключения к PostgreSQL
    POSTGRES_USER: str = "tradepulse"
    POSTGRES_PASSWORD: str = "tradepulse_password"
    POSTGRES_HOST: str = "localhost"
    POSTGRES_PORT: int = 5432
    POSTGRES_DB: str = "tradepulse_db"

    # Параметры пула соединений
    DB_POOL_SIZE: int = 10
    DB_MAX_OVERFLOW: int = 20
    DB_POOL_TIMEOUT: int = 30
    DB_ECHO: bool = False

    jwt_secret_key: str = Field(..., min_length=32)
    jwt_algorithm: str = "HS256"
    access_token_expire_minutes: int = 15
    refresh_token_expire_days: int = 7

    # Настройки Logfire
    logfire_token: str | None = None
    logfire_service_name: str = "tradepulse-api"
    logfire_send_to_logfire: LogfireSendMode = False

    # Настройки Sentry / Bugsink
    sentry_dsn: str | None = None
    sentry_traces_sample_rate: float = Field(default=0.0, ge=0.0, le=1.0)
    sentry_send_default_pii: bool = False

    @computed_field  # type: ignore[prop-decorator]
    @property
    def database_url(self) -> str:
        """Динамически формирует валидную строку подключения postgresql+asyncpg."""
        return str(
            MultiHostUrl.build(
                scheme="postgresql+asyncpg",
                username=self.POSTGRES_USER,
                password=self.POSTGRES_PASSWORD,
                host=self.POSTGRES_HOST,
                port=self.POSTGRES_PORT,
                path=self.POSTGRES_DB,
            )
        )

    cors_origins: str | list[str] = Field(
        default=[
            "http://localhost:3000",
            "http://localhost:5173",
        ]
    )

    @field_validator("cors_origins", mode="before")
    @classmethod
    def parse_cors_origins(cls, value: object) -> object:
        """Поддерживает ввод origins строкой через запятую или списком."""
        if isinstance(value, str):
            raw = value.strip()
            if not raw:
                return []
            if raw.startswith("["):
                return value
            return [item.strip().rstrip("/") for item in raw.split(",") if item.strip()]
        return value

    @field_validator("logfire_send_to_logfire", mode="before")
    @classmethod
    def parse_logfire_send_mode(cls, value: object) -> object:
        """Приводит строковые значения из .env к bool, 'if-token-present' или None."""
        if isinstance(value, str):
            normalized = value.strip().lower()
            if normalized in {"1", "true", "yes", "on"}:
                return True
            if normalized in {"0", "false", "no", "off"}:
                return False
            if normalized == "if-token-present":
                return "if-token-present"
            if normalized in {"", "none", "null"}:
                return None
        return value


settings = Settings()  # type: ignore[call-arg]
```

Добавим переменные в `.env.example`, `.env` и `.env.test`:

```env
# В .env / .env.example
SENTRY_DSN=
SENTRY_TRACES_SAMPLE_RATE=0.0
SENTRY_SEND_DEFAULT_PII=false
BUGSINK_SECRET_KEY=
```

```env
# В .env.test
SENTRY_DSN=
SENTRY_TRACES_SAMPLE_RATE=0.0
SENTRY_SEND_DEFAULT_PII=false
```

---

### Шаг 2. Middleware для группировки ошибок по запросам (`src/tradepulse/api/middleware.py`)

Когда один и тот же тип ошибки происходит в разных HTTP-эндпоинтах или с разными ID в URL (`/api/v1/assets/123` и `/api/v1/assets/456`), важно управлять тем, как ошибка попадает в Sentry/Bugsink и возвращается клиенту:
* выделять и пробрасывать `X-Request-ID` (или генерировать UUID, если заголовок не передан);
* записывать в scope Sentry/Bugsink метаданные запроса (`method`, `route_pattern`, `request_id`) и задавать осмысленный `fingerprint` на базе `method`, шаблона маршрута (`route.path`, а не «сырого» пути с динамическим ID) и типа исключения;
* не класть уникальный `request_id` в сам `fingerprint` — иначе каждое падение создаст отдельную группу и сломает агрегацию (`request_id` кладем в теги и контекст).

Создадим `src/tradepulse/api/middleware.py`:

```bash
touch src/tradepulse/api/middleware.py
```

```python
import uuid

from fastapi import Request, Response
import sentry_sdk
from starlette.middleware.base import BaseHTTPMiddleware, RequestResponseEndpoint
from starlette.types import ASGIApp


def _resolve_route_pattern(request: Request) -> str:
    """Возвращает шаблон маршрута FastAPI (например, /api/v1/assets/{id}) или путь запроса."""
    route = request.scope.get("route")
    route_path = getattr(route, "path", None)
    if isinstance(route_path, str) and route_path:
        return route_path
    return request.url.path


class RequestErrorGroupingMiddleware(BaseHTTPMiddleware):
    """Привязывает контекст запроса и группирует исключения по методу, маршруту и типу ошибки."""

    def __init__(self, app: ASGIApp) -> None:
        super().__init__(app)

    async def dispatch(
        self,
        request: Request,
        call_next: RequestResponseEndpoint,
    ) -> Response:
        request_id = request.headers.get("X-Request-ID") or str(uuid.uuid4())
        request.state.request_id = request_id
        route_pattern = _resolve_route_pattern(request)

        with sentry_sdk.new_scope() as scope:
            scope.set_tag("request_id", request_id)
            scope.set_tag("http.method", request.method)
            scope.set_tag("http.route", route_pattern)
            scope.set_context(
                "http_request",
                {
                    "request_id": request_id,
                    "method": request.method,
                    "path": request.url.path,
                    "route": route_pattern,
                },
            )

            try:
                response = await call_next(request)
            except Exception as exc:
                scope.fingerprint = [
                    "tradepulse-request-error",
                    request.method,
                    route_pattern,
                    type(exc).__qualname__,
                ]
                sentry_sdk.capture_exception(exc)
                raise

        response.headers["X-Request-ID"] = request_id
        return response
```

---

### Шаг 3. Подключаем `sentry_sdk` в `telemetry.py` и middleware в `main.py`

В актуальном `sentry-sdk` `sentry_sdk.init(...)` не принимает keyword-аргумент `send_default_pii`, а `StarletteIntegration()` и `FastApiIntegration()` не принимают `transaction_style` — строгий `mypy` подсветит эти аргументы как `[call-arg]`. Поэтому контроль отправки пользовательских данных и чувствительных заголовков удобно реализовать в хуке `before_send` на основе `app_settings.sentry_send_default_pii`.

Обновим `src/tradepulse/core/telemetry.py`:

```python
from typing import Any

from fastapi import FastAPI
import logfire
import sentry_sdk
from sentry_sdk.integrations.fastapi import FastApiIntegration
from sentry_sdk.integrations.starlette import StarletteIntegration
from sqlalchemy.ext.asyncio import AsyncEngine

from tradepulse.core.config import LogfireSendMode, Settings


def setup_logfire(
    app: FastAPI,
    engine: AsyncEngine,
    app_settings: Settings,
) -> None:
    """Настраивает Logfire и подключает инструментирование FastAPI и SQLAlchemy."""
    should_send: LogfireSendMode = (
        False
        if app_settings.ENVIRONMENT == "test"
        else app_settings.logfire_send_to_logfire
    )

    logfire.configure(
        token=app_settings.logfire_token,
        service_name=app_settings.logfire_service_name,
        environment=app_settings.ENVIRONMENT,
        send_to_logfire=should_send,
        console=False,
    )
    logfire.instrument_fastapi(app)
    logfire.instrument_sqlalchemy(
        engine=engine.sync_engine,
        skip_dep_check=True,
    )


def _make_before_send(
    send_default_pii: bool,
) -> Any:
    """Формирует хук before_send с учетом настройки отправки PII."""

    def before_send(event: dict[str, Any], hint: dict[str, Any]) -> dict[str, Any] | None:
        del hint
        if not send_default_pii:
            event.pop("user", None)
            request_data = event.get("request")
            if isinstance(request_data, dict):
                headers = request_data.get("headers")
                if isinstance(headers, dict):
                    headers.pop("authorization", None)
                    headers.pop("Authorization", None)
                    headers.pop("cookie", None)
                    headers.pop("Cookie", None)
        return event

    return before_send


def setup_sentry(app_settings: Settings) -> None:
    """Инициализирует Sentry SDK (совместимый с Sentry и self-hosted Bugsink)."""
    if app_settings.ENVIRONMENT == "test" or not app_settings.sentry_dsn:
        return

    sentry_sdk.init(
        dsn=app_settings.sentry_dsn,
        environment=app_settings.ENVIRONMENT,
        traces_sample_rate=app_settings.sentry_traces_sample_rate,
        before_send=_make_before_send(app_settings.sentry_send_default_pii),
        integrations=[
            StarletteIntegration(),
            FastApiIntegration(),
        ],
    )
```

Обновим `src/tradepulse/main.py` — вызовем `setup_sentry(settings)` и подключим `RequestErrorGroupingMiddleware` поверх `CORSMiddleware`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from tradepulse.api.middleware import RequestErrorGroupingMiddleware
from tradepulse.api.v1 import assets, auth
from tradepulse.core.config import settings
from tradepulse.core.database import engine
from tradepulse.core.telemetry import setup_logfire, setup_sentry

app = FastAPI(title="TradePulse API")

setup_sentry(settings)

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "Accept", "X-Request-ID"],
)
app.add_middleware(RequestErrorGroupingMiddleware)

setup_logfire(app=app, engine=engine, app_settings=settings)

app.include_router(auth.router, prefix="/api/v1")
app.include_router(assets.router, prefix="/api/v1")
```

---

### Шаг 4. Добавляем `bugsink` в `docker-compose.yml` через `profiles`

В проекте уже используется единый `docker-compose.yml` с профилями (`dev`, `test`, `prod`, `tools`) и общей сетью `tradepulse-network`. При старте Bugsink выполняет `bugsink-manage check --deploy --fail-level WARNING`: если `SECRET_KEY` короче 50 символов или имеет мало уникальных символов, проверка падает с ошибкой **`security.W009`**, и контейнер уходит в перезапуск.

Сгенерируем стойкий ключ длиной больше 50 символов и запишем его в `BUGSINK_SECRET_KEY` в `.env`:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(50))"
```

Добавим сервис `bugsink` в `docker-compose.yml` с профилем `observability`, портом `"8001:8000"` (чтобы не конфликтовать с `api` / `api-dev` на `8000`) и требованием `${BUGSINK_SECRET_KEY}` без слабого дефолта:

```yaml
  bugsink:
    image: bugsink/bugsink:latest
    container_name: tradepulse-bugsink
    ports:
      - "8001:8000"
    environment:
      SECRET_KEY: ${BUGSINK_SECRET_KEY}
      CREATE_SUPERUSER: ${BUGSINK_SUPERUSER:-admin@tradepulse.local:admin}
      PORT: "8000"
      BEHIND_HTTPS_PROXY: "True"
    volumes:
      - bugsink_data:/app/data
    networks:
      - tradepulse-network
    profiles:
      - observability
    restart: unless-stopped
```

И добавим том `bugsink_data` в секцию `volumes:` того же `docker-compose.yml`:

```yaml
volumes:
  postgres_data:
    driver: local
  postgres_dev_data:
  bugsink_data:
```

Поднимаем сервис профильно:

```bash
docker compose --profile observability up -d
```

---

### Шаг 5. Как пользоваться Bugsink на практике: от входа до разбора багов

Когда контейнер запущен, сам по себе он просто ждет события — вся польза начинается в веб-интерфейсе и в повседневном цикле разбора ошибок:

1. **Первый вход и получение DSN:**
   * Открываем `http://localhost:8001`.
   * Входим под учетной записью суперпользователя (по умолчанию `admin` / `admin`, если не меняли через `CREATE_SUPERUSER`).
   * При необходимости создаем команду (*Team*) и нажимаем **New Project** (например, `tradepulse-api`), после чего копируем выданный **DSN** и записываем его в `SENTRY_DSN`.

2. **Как читать инциденты и стектрейсы:**
   * При необработанном исключении в API Bugsink группирует похожие события в один *Issue* и показывает счетчик повторений.
   * В карточке инцидента в первую очередь смотрим **стек вызовов (*stacktrace*)**: кадры нашего кода (`src/tradepulse/...`) помогают сразу увидеть место падения и значения локальных переменных.
   * В тегах и контексте смотрим `request_id`, `http.method` и `http.route` — по `request_id` легко сопоставить упавший запрос с ответом клиенту (`X-Request-ID`) и логами приложения.

3. **Рабочий цикл после исправления бага:**
   * Когда баг пофикшен и выкачен, переводим инцидент в статус **Resolved** (либо *Muted*, если ошибка пока не требует действий).
   * Если проблема вернется после исправления, Bugsink зафиксирует регрессию и снова поднимет инцидент.

---

### Шаг 6. Тесты middleware группировки ошибок и проверка `just qa`

Добавим модульный тест `tests/unit/test_middleware.py`, который проверяет проброс `X-Request-ID` и корректную установку `scope.fingerprint` по методу, маршруту и классу исключения:

```bash
touch tests/unit/test_middleware.py
```

```python
from fastapi import FastAPI
from httpx import ASGITransport, AsyncClient
import pytest
import sentry_sdk

from tradepulse.api.middleware import RequestErrorGroupingMiddleware

pytestmark = pytest.mark.unit


async def test_request_error_grouping_middleware_sets_request_id_and_fingerprint(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    """Middleware пробрасывает X-Request-ID и задает группировку при необработанном исключении."""
    captured_fingerprints: list[list[str] | None] = []

    def fake_capture_exception(exc: BaseException) -> None:
        del exc
        current_scope = sentry_sdk.get_isolation_scope()
        captured_fingerprints.append(current_scope.fingerprint)

    monkeypatch.setattr(sentry_sdk, "capture_exception", fake_capture_exception)

    test_app = FastAPI()
    test_app.add_middleware(RequestErrorGroupingMiddleware)

    @test_app.get("/api/v1/assets/{asset_id}")
    async def broken_asset_endpoint(asset_id: int) -> dict[str, int]:
        raise RuntimeError(f"boom for {asset_id}")

    transport = ASGITransport(app=test_app, raise_app_exceptions=False)
    async with AsyncClient(transport=transport, base_url="http://testserver") as client:
        response = await client.get(
            "/api/v1/assets/42",
            headers={"X-Request-ID": "req-test-123"},
        )

    assert response.status_code == 500
    assert response.headers.get("x-request-id") == "req-test-123"
    assert captured_fingerprints == [
        [
            "tradepulse-request-error",
            "GET",
            "/api/v1/assets/{asset_id}",
            "RuntimeError",
        ]
    ]
```

Запустим форматирование и полный конвейер проверки:

```bash
just fix
just qa
```

> **Грабли: Частые ошибки при настройке и использовании Sentry / Bugsink**  
> 1. **Ошибка `security.W009` при старте Bugsink из-за короткого `SECRET_KEY`:** Bugsink на старте выполняет проверку безопасности и не запускается, если `SECRET_KEY` короче 50 символов или содержит мало уникальных символов — генерируйте ключ от 50+ символов (например, через `secrets.token_urlsafe(50)`) и задавайте его через `BUGSINK_SECRET_KEY`.  
> 2. **Передача `send_default_pii` в `sentry_sdk.init(...)` или `transaction_style` в интеграции:** в актуальной версии `sentry-sdk` строгий `mypy` ругается на эти аргументы (`[call-arg]`); управляйте очисткой `user` и заголовков (`Authorization`, `Cookie`) через `before_send` при `not app_settings.sentry_send_default_pii`.  
> 3. **Конфликт портов или отдельный compose-файл вместо профилей:** держим `bugsink` в общем `docker-compose.yml` под профилем `observability` в сети `tradepulse-network` и на порту `8001:8000`, чтобы не мешать `api` / `api-dev` на `8000`.  
> 4. **Добавление `request_id` в `fingerprint`:** уникальный `request_id` в `scope.fingerprint` плодит отдельную группу на каждый упавший запрос и ломает группировку — держите `request_id` в тегах и контексте.  
> 5. **Использование `request.url.path` вместо шаблона маршрута (`route.path`):** пути с динамическими ID (`/assets/1`, `/assets/2`) раздувают количество групп; используйте шаблон маршрута `/api/v1/assets/{asset_id}`, если он доступен.

---

### Контрольная точка
К этому моменту в `TradePulse` настроено отслеживание ошибок и разобран рабочий процесс с Bugsink:
1. Установлен `sentry-sdk[fastapi]` и добавлены параметры `sentry_dsn`, `sentry_traces_sample_rate` и `sentry_send_default_pii` в `Settings` и файлы окружения.
2. Реализован `RequestErrorGroupingMiddleware` (`src/tradepulse/api/middleware.py`) с поддержкой `X-Request-ID`, контекста запроса и группировки исключений по методу, маршруту и классу ошибки.
3. Подключена инициализация `setup_sentry` с `before_send` в `telemetry.py` и `main.py`, сервис `bugsink` с проверкой стойкого `BUGSINK_SECRET_KEY` (50+ символов) добавлен в `docker-compose.yml` через `profiles` (`observability`), разобран разбор инцидентов в Bugsink, добавлен тест `tests/unit/test_middleware.py` и проверен конвейер `just qa`.

Рабочий пример кода этого этапа доступен в ветке:  
`https://github.com/macalistervadim/tradepulse/tree/chapter-05-sentry-bugsink`
