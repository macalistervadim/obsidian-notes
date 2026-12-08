## 5.5. Logfire

### О чем эта подглава
В этой части мы подключим **Pydantic Logfire** для трассировки запросов, SQL-запросов и прикладных событий в сервисе `TradePulse`: разберем, чем трассировка отличается от обычных логов, аккуратно встроим инициализацию `Logfire` в код приложения на базе реального `Settings` (`ENVIRONMENT`, `DEBUG`, `POSTGRES_*`, `database_url`, `cors_origins`), точно подберем типы для строгого `mypy` (`LogfireSendMode`), настроим поведение для `development`, `test` и `production` (чтобы тесты не падали и не стучались во внешние сервисы без токена) и проверим проект через `just qa`.

* **Что сделаем:** установим `logfire` (с интеграциями `fastapi` и `sqlalchemy`) через `uv`; добавим настройки Logfire (`logfire_token`, `logfire_service_name`, `logfire_send_to_logfire` с типом `LogfireSendMode`) в реальный класс `Settings` (`src/tradepulse/core/config.py`) и обновим `.env`, `.env.test` и `.env.example`; реализуем модуль `src/tradepulse/core/telemetry.py` с безопасной настройкой `Logfire` по окружению; подключим инструментирование `FastAPI` и `AsyncEngine` в `src/tradepulse/main.py`; добавим тест и прогоним `just fix` и `just qa`.
* **Исходное состояние проекта:** настроена политика CORS (`chapter-05-cors`), в `Settings` используются `ENVIRONMENT`, `DEBUG`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, параметры пула соединений, вычисляемое свойство `database_url` через `MultiHostUrl.build(...)`, JWT-настройки и `cors_origins`, работают маршруты `/health`, `/api/v1/auth/*` и `/api/v1/assets/*`, а конвейер `just qa` проходит успешно.
* **Ветка в репозитории:** `chapter-05-logfire` (итоговый срез интеграции Logfire).

> **Что почитать для углубления:**
> * Официальная документация Pydantic Logfire — работа с `logfire.configure()`, `instrument_fastapi`, `instrument_sqlalchemy`, ручными спанами (`logfire.span`) и режимами отправки телеметрии (`send_to_logfire`).
> * OpenTelemetry для Python — как устроены `trace_id` / `span_id`, вложенность операций (HTTP-запрос -> валидация -> сервис -> SQLAlchemy/PostgreSQL) и фильтрация чувствительных данных.

---

### Зачем нужен Logfire рядом с логами и метриками

Обычные логи отвечают на вопрос *«что произошло в конкретной точке кода?»*, а метрики Prometheus — *«сколько было запросов и какая средняя задержка?»*. **Logfire** закрывает третий слой наблюдаемости — **распределенную трассировку и живой просмотр пути запроса**:

* Вы видите единую цепочку выполнения конкретного запроса: входящий HTTP-вызов в FastAPI, проверку токена, обращение к репозиторию через `UnitOfWork`, SQL-запрос в PostgreSQL и длительность каждого шага.
* В отличие от плоского текстового лога, каждый спан несет структурированные атрибуты (параметры запроса, статус-код, SQL-текст, длительность), по которым удобно искать медленные места и аномалии.
* При этом в `test`-окружении и на локальных машинах без настроенного токена отправку во внешний облачный сборщик нужно уметь отключать или переводить в безопасный режим — иначе локальный запуск или CI упадет либо будет пытаться отправить данные куда не нужно.

---

### Шаг 1. Установка `logfire` и обновление конфигурации (`core/config.py`)

Установим `logfire` с поддержкой FastAPI и SQLAlchemy через `uv`:

```bash
uv add "logfire[fastapi,sqlalchemy]"
```

Добавим параметры Logfire в существующий класс `Settings` (`src/tradepulse/core/config.py`), сохраняя все текущие поля (`ENVIRONMENT`, `DEBUG`, `POSTGRES_*`, параметры пула, `jwt_*`, вычисляемое свойство `database_url` через `MultiHostUrl.build(...)` и `cors_origins`). Обратим особое внимание на тип `LogfireSendMode = bool | Literal["if-token-present"] | None`: `logfire.configure(..., send_to_logfire=...)` требует именно этот узкий тип, поэтому при чтении из `.env` преобразуем строки вроде `"true"`, `"false"` или `"if-token-present"` в валидаторе до проверки типов:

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
LOGFIRE_TOKEN=
LOGFIRE_SERVICE_NAME=tradepulse-api
LOGFIRE_SEND_TO_LOGFIRE=false
```

```env
# В .env.test (в тестах отправку во внешний Logfire всегда держим выключенной)
ENVIRONMENT=test
LOGFIRE_TOKEN=
LOGFIRE_SERVICE_NAME=tradepulse-api-test
LOGFIRE_SEND_TO_LOGFIRE=false
```

---

### Шаг 2. Модуль телеметрии с Logfire (`src/tradepulse/core/telemetry.py`)

Создадим файл `src/tradepulse/core/telemetry.py`, который инкапсулирует конфигурацию `logfire` и инструментирование приложения и движка SQLAlchemy:

```bash
touch src/tradepulse/core/telemetry.py
```

```python
from fastapi import FastAPI
import logfire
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
```

Обратим внимание на важные детали:
* В окружении `ENVIRONMENT == "test"` мы принудительно отключаем отправку (`should_send = False`), чтобы автотесты были быстрыми, изолированными и не зависели от сети или внешнего токена.
* Для асинхронного `AsyncEngine` в `logfire.instrument_sqlalchemy(...)` передается `engine.sync_engine` — именно его инструментирует слой SQLAlchemy/OpenTelemetry.

---

### Шаг 3. Подключаем `setup_logfire` в `src/tradepulse/main.py`

Вызовем `setup_logfire(app, engine, settings)` в `src/tradepulse/main.py` после создания экземпляра `app` и подключения middleware/роутеров:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from tradepulse.api.v1 import assets, auth
from tradepulse.core.config import settings
from tradepulse.core.database import engine
from tradepulse.core.telemetry import setup_logfire

app = FastAPI(title="TradePulse API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "Accept", "X-Request-ID"],
)

setup_logfire(app=app, engine=engine, app_settings=settings)

app.include_router(auth.router, prefix="/api/v1")
app.include_router(assets.router, prefix="/api/v1")
```

---

### Шаг 4. Тест инициализации телеметрии и проверка `just qa`

Добавим модульный тест `tests/unit/test_telemetry.py`, который проверяет, что `setup_logfire` отрабатывает без ошибок в тестовом окружении при пустом `logfire_token`:

```bash
touch tests/unit/test_telemetry.py
```

```python
from fastapi import FastAPI
import pytest

from tradepulse.core.config import Settings
from tradepulse.core.database import engine
from tradepulse.core.telemetry import setup_logfire

pytestmark = pytest.mark.unit


def test_setup_logfire_in_test_env_without_token() -> None:
    """setup_logfire корректно работает в окружении test без внешнего токена."""
    test_app = FastAPI()
    test_settings = Settings(
        _env_file=None,  # type: ignore[call-arg]
        ENVIRONMENT="test",
        jwt_secret_key="test-secret-key-for-unit-tests-123456",
        logfire_token=None,
        logfire_send_to_logfire=False,
    )

    setup_logfire(app=test_app, engine=engine, app_settings=test_settings)
```

Запустим форматирование и полный конвейер проверки:

```bash
just fix
just qa
```

> **Грабли: Частые ошибки при подключении Logfire**  
> 1. **Несовместимый тип `send_to_logfire` в строгом `mypy` (`bool | str` вместо `bool | Literal["if-token-present"] | None`):** `logfire.configure` принимает узкий тип `LogfireSendMode`, поэтому используйте алиас `LogfireSendMode` и приводите строковые значения из `.env` в `@field_validator("logfire_send_to_logfire", mode="before")`.  
> 2. **Падение при запуске или в тестах из-за отсутствия `LOGFIRE_TOKEN`:** если не задать `logfire_token: str | None = None` и не контролировать `send_to_logfire`, попытка инициализации без авторизации может прервать старт приложения или CI-прогона.  
> 3. **Передача `AsyncEngine` напрямую вместо `engine.sync_engine`:** `logfire.instrument_sqlalchemy` ожидает синхронный объект движка SQLAlchemy (`engine.sync_engine`), на котором строятся события выполнения запросов.  
> 4. **Утечка чувствительных данных в трейсы:** следите за тем, чтобы пароли, токены и секреты не попадали в атрибуты ручных спанов (`logfire.span(...)` / `logfire.info(...)`).

---

### Контрольная точка
К этому моменту в `TradePulse` подключен `Logfire`:
1. Установлен пакет `logfire[fastapi,sqlalchemy]` и добавлены настройки Logfire (`logfire_token`, `logfire_service_name`, `logfire_send_to_logfire: LogfireSendMode`) в реальный `Settings` (`ENVIRONMENT`, `DEBUG`, `POSTGRES_*`, `database_url`, `cors_origins`) и файлы окружения (`.env`, `.env.test`, `.env.example`).
2. Создан модуль `src/tradepulse/core/telemetry.py` с безопасным поведением для разных окружений и инструментированием FastAPI и SQLAlchemy.
3. Интеграция подключена в `src/tradepulse/main.py`, добавлен тест `tests/unit/test_telemetry.py` и проверен конвейер `just qa`.

Рабочий пример кода этого этапа доступен в ветке:  
`https://github.com/macalistervadim/tradepulse/tree/chapter-05-logfire`