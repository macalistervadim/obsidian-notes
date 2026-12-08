### О чем эта подглава
В этой части мы настроим политику **CORS** (*Cross-Origin Resource Sharing*) для бэкенда `TradePulse`: разберем, зачем браузеры блокируют кросс-доменные запросы, почему связка `allow_origins=["*"]` и `allow_credentials=True` опасна и запрещена спецификацией CORS, вынесем разрешенные источники в `Settings` (`.env`, `.env.test`, `.env.example`), подключим `CORSMiddleware` в `src/tradepulse/main.py` и покроем поведение CORS тестами.

* **Что сделаем:** добавим параметр `cors_origins` в `Settings` (`src/tradepulse/core/config.py`) и пропишем значения для локальной разработки, тестов и примера окружения; подключим `CORSMiddleware` в `src/tradepulse/main.py` с безопасными значениями для заголовков и методов; напишем интеграционный тест проверки preflight-запросов (`OPTIONS`) и заголовков `Access-Control-Allow-Origin`; проверим проект командами `just fix` и `just qa`.
* **Исходное состояние проекта:** разобраны принципы раннего развертывания (`chapter-05-early-deploy`), в проекте работают маршруты `/health`, `/api/v1/auth/*` и `/api/v1/assets/*`, а конвейер `just qa` проходит успешно.
* **Ветка в репозитории:** `chapter-05-cors` (итоговый срез настройки CORS).

> **Что почитать для углубления:**
> * MDN Web Docs: *Cross-Origin Resource Sharing (CORS)* — разбор *preflight*-запросов (`OPTIONS`), заголовков `Origin`, `Access-Control-Allow-Origin`, `Access-Control-Allow-Credentials` и *credentialed requests*.
> * Fetch Standard (WHATWG) — формальные правила проверки источников и работы с заголовками `Authorization` / cookies при кросс-доменных запросах.
> * Официальная документация Starlette / FastAPI: раздел *«CORSMiddleware»* — порядок добавления middleware и обработка заголовков ответа.

---

### Зачем нужен CORS и как он работает в браузере

Само по себе ограничение *Same-Origin Policy* (SOP) живет **в браузере**, а не на сервере `TradePulse`. Когда веб-клиент открыт, например, на `https://app.tradepulse.io` (или локально на `http://localhost:5173`), а API отвечает на `https://api.tradepulse.io` (или `http://localhost:8000`), источник запроса (*origin* = протокол + домен + порт) отличается от источника API.

При кросс-доменном запросе браузер:
1. Для «сложных» запросов (например, `POST`/`PUT`/`DELETE` с `Content-Type: application/json` или кастомным заголовком `Authorization: Bearer ...`) сначала отправляет предварительный запрос **`OPTIONS`** (*preflight*) с заголовком `Origin` и запрошенными методом/заголовками.
2. Смотрит на ответ сервера: если в `Access-Control-Allow-Origin` нет точного совпадения с `Origin` клиента (или `*` при разрешенных credentials), браузер **блокирует чтение ответа** на стороне клиента — даже если сам FastAPI обработал запрос и вернул `200` или `201`.

Важная деталь для нашего API: поскольку `TradePulse` передает JWT в заголовке `Authorization: Bearer <token>` (и в будущем может работать с cookies или кросс-доменными клиентами), в конфигурации CORS нельзя бездумно ставить маску `*` для всех источников. Список доверенных `origin` должен быть явным и управляться через переменные окружения.

---

### Шаг 1. Добавляем настройки CORS в `Settings` (`src/tradepulse/core/config.py`)

Расширим `Settings` в `src/tradepulse/core/config.py` полем `cors_origins` — списком строк (поддерживаем как JSON-список в `.env`, так и строку с адресами через запятую с помощью валидатора).

```python
from pydantic import Field, computed_field, field_validator  
from pydantic_core import MultiHostUrl  
from pydantic_settings import BaseSettings, SettingsConfigDict  
  
  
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
  
    cors_origins: list[str] | str = Field(  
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
            return [  
                item.strip().rstrip("/") for item in raw.split(",") if item.strip()  
            ]  
        return value  
  
  
settings = Settings()  # type: ignore[call-arg]

```

Добавим пример переменной `CORS_ORIGINS` в `.env.example`, `.env` и `.env.test`:

Фрагмент кода

```
# В .env / .env.example для локальной разработки фронтенда
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

Фрагмент кода

```
# В .env.test для изолированного тестового контура
CORS_ORIGINS=http://localhost:3000,https://app.tradepulse.io
```

### Шаг 2. Подключаем `CORSMiddleware` в `src/tradepulse/main.py`

Подключим `CORSMiddleware` в `src/tradepulse/main.py` сразу при создании экземпляра `FastAPI`:

Python

```
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from tradepulse.api.v1 import assets, auth
from tradepulse.core.config import settings

app = FastAPI(title="TradePulse API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "Accept", "X-Request-ID"],
)

app.include_router(auth.router, prefix="/api/v1")
app.include_router(assets.router, prefix="/api/v1")
```

Обратим внимание на параметры:

- `allow_origins=settings.cors_origins` — только явные адреса (`http://localhost:5173`, `https://app.tradepulse.io`), без wildcard `*`.
    
- `allow_credentials=True` — разрешает передачу credentials (cookies / авторизационных данных в браузерном fetch/XHR).
    
- `allow_methods` и `allow_headers` — явно перечисляем допустимые методы и заголовки (`Authorization`, `Content-Type`, `X-Request-ID`), не оставляя «дыр» на лишние заголовки.
    

### Шаг 3. Тестируем политику CORS (`tests/integration/test_cors.py`)

Проверим два сценария:

1. _Preflight_-запрос (`OPTIONS`) с разрешенного `Origin` возвращает `200` и заголовок `Access-Control-Allow-Origin` с этим же источником.
    
2. Запрос с недоверенного `Origin` (например, `https://evil.example.com`) не получает `Access-Control-Allow-Origin` для этого домена.
    

Создадим файл `tests/integration/test_cors.py`:

Bash

```
touch tests/integration/test_cors.py
```

Python

```
from httpx import AsyncClient
import pytest

pytestmark = pytest.mark.integration


async def test_cors_preflight_allows_configured_origin(async_client: AsyncClient) -> None:
    """Preflight-запрос OPTIONS с разрешенного origin возвращает корректные CORS-заголовки."""
    allowed_origin = "http://localhost:3000"
    response = await async_client.options(
        "/api/v1/auth/login",
        headers={
            "Origin": allowed_origin,
            "Access-Control-Request-Method": "POST",
            "Access-Control-Request-Headers": "Authorization, Content-Type",
        },
    )

    assert response.status_code == 200
    assert response.headers.get("access-control-allow-origin") == allowed_origin
    assert response.headers.get("access-control-allow-credentials") == "true"


async def test_cors_rejects_untrusted_origin_header(async_client: AsyncClient) -> None:
    """Запрос с незнакомого origin не получает заголовок доступа для этого origin."""
    untrusted_origin = "[https://evil.example.com](https://evil.example.com)"
    response = await async_client.get(
        "/health",
        headers={"Origin": untrusted_origin},
    )

    assert response.status_code == 200
    assert response.headers.get("access-control-allow-origin") != untrusted_origin
```

### Шаг 4. Проверка качества (`just fix` и `just qa`)

Проверим форматирование, линтинг, строгую типизацию и весь набор тестов:

Bash

```
just fix
just qa
```

> **Грабли: Частые ошибки при настройке CORS в FastAPI**
> 
> 1. **Комбинация `allow_origins=["*"]` и `allow_credentials=True`:** по спецификации CORS браузер игнорирует wildcard `*`, когда разрешены credentials — в продакшене всегда задавайте явный список доменов в `CORS_ORIGINS`.
>     
> 2. **Лишний слеш в конце `Origin` (`https://app.tradepulse.io/`):** заголовок `Origin` в браузере не содержит завершающего слеша (`https://app.tradepulse.io`). Если в списке окажется `https://app.tradepulse.io/`, сравнение строк может не совпасть — нормализуйте значения через `.rstrip("/")`.
>     
> 3. **Смешение HTTP и HTTPS на боевом домене:** если фронтенд открыт по `https://app.tradepulse.io`, а в `CORS_ORIGINS` указан `http://app.tradepulse.io`, браузер отклонит запрос из-за несовпадения схемы.
>     

### Контрольная точка

К этому моменту настроена политика CORS для `TradePulse`:

1. В `Settings` (`core/config.py`) добавлен параметр `cors_origins` с поддержкой конфигурации через окружение (`.env`, `.env.test`, `.env.example`).
    
2. В `src/tradepulse/main.py` подключен `CORSMiddleware` с явным списком разрешенных источников, методов и заголовков.
    
3. Добавлены интеграционные тесты `tests/integration/test_cors.py` и проверен конвейер `just qa`.
    

Рабочий пример кода этого этапа доступен в ветке:

`https://github.com/macalistervadim/tradepulse/tree/chapter-05-cors`