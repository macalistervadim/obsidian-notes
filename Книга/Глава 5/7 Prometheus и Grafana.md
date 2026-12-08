### О чем эта подглава
В этой части мы добавим в `TradePulse` сбор числовых метрик в формате **Prometheus** (`prometheus-client`), вынесем эндпоинт `/metrics` и middleware учета HTTP-запросов, подключим **self-hosted Prometheus** и **Grafana** прямо в единый `docker-compose.yml` через профиль `observability` в сети `tradepulse-network`, разберем как смотреть метрики в интерфейсе Prometheus и собирать понятный дашборд в Grafana (готовые дашборды vs свой дашборд и кнопки интерфейса), напишем тесты и проверим проект через `just qa`.

* **Что сделаем:** установим `prometheus-client` через `uv`; добавим настройки метрик в реальный класс `Settings` (`src/tradepulse/core/config.py`) и обновим `.env`, `.env.test` и `.env.example`; создадим модуль `src/tradepulse/core/metrics.py` со счетчиками/гистограммами HTTP-запросов и генерацией текста метрик; добавим `PrometheusMetricsMiddleware` в `src/tradepulse/api/middleware.py` и роут `/metrics`; добавим сервисы `prometheus` и `grafana` в `docker-compose.yml` под профилем `observability` и конфигурацию скрапинга `observability/prometheus.yml`; подробно разберем работу с Prometheus, готовыми и собственными дашбордами и элементами управления в Grafana; добавим тесты и прогоним `just fix` и `just qa`.
* **Исходное состояние проекта:** настроены `Logfire` и `Sentry / Bugsink` (`chapter-05-sentry-bugsink`), в `Settings` используются `ENVIRONMENT`, `DEBUG`, `POSTGRES_*`, параметры пула соединений, вычисляемое свойство `database_url`, JWT-настройки, `cors_origins`, параметры `Logfire` и `Sentry`, в `docker-compose.yml` под профилем `observability` уже работает `bugsink`, а конвейер `just qa` проходит успешно.
* **Ветка в репозитории:** `chapter-05-prometheus-grafana` (итоговый срез метрик Prometheus и стек Prometheus + Grafana).

> **Что почитать для углубления:**
> * Официальная документация Prometheus — типы метрик (*Counter*, *Gauge*, *Histogram*, *Summary*), правила именования, лейблы (*labels*) и базовый PromQL (`rate`, `histogram_quantile`).
> * Документация Grafana — подключение источника данных *Prometheus*, создание панелей (*Time series*, *Stat*) и переменные дашборда.

---

### Зачем нужны Prometheus и Grafana рядом с Logfire и Bugsink

У каждого инструмента в нашем стеке наблюдаемости своя задача:
* **Logfire** — трассировка конкретных запросов и SQL-шагов («что шло внутри этого вызова и где тормозило?»).
* **Sentry / Bugsink** — группировка исключений и стектрейсы («какие ошибки падали, с каким `request_id` и сколько раз?»).
* **Prometheus + Grafana** — **агрегированная динамика и алерты во времени** («какой RPS прямо сейчас, растет ли доля `5xx` и `4xx`, как ведет себя `p95` / `p99` времени ответа по эндпоинтам?»).

И снова все держим в одном `docker-compose.yml` под профилем `observability` и общей сетью `tradepulse-network`, чтобы локально или на VPS поднимать стек одной командой и не плодить отдельные compose-файлы.

---

### Шаг 1. Установка `prometheus-client` и обновление конфигурации (`core/config.py`)

Установим `prometheus-client` через `uv`:

```bash
uv add prometheus-client
```

Добавим в `Settings` (`src/tradepulse/core/config.py`) флаг `metrics_enabled`:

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

    # Настройки Prometheus
    metrics_enabled: bool = True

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

Обновим `.env`, `.env.example` и `.env.test`:

```env
# В .env / .env.example
METRICS_ENABLED=true
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=admin
```

```env
# В .env.test
METRICS_ENABLED=true
```

---

### Шаг 2. Модуль метрик (`src/tradepulse/core/metrics.py`)

Создадим модуль `src/tradepulse/core/metrics.py` с двумя базовыми метриками:
* `tradepulse_http_requests_total` (`Counter`) — счетчик запросов по методу, шаблону маршрута (`route`) и HTTP-статусу (`status`);
* `tradepulse_http_request_duration_seconds` (`Histogram`) — гистограмма длительности обработки запроса по методу и шаблону маршрута.

Лейблы держим ограниченными и предсказуемыми (используем шаблон маршрута `/api/v1/assets/{asset_id}`, а не «сырой» URL с миллионами уникальных ID, чтобы не устроить *high cardinality* и не забить память Prometheus).

```bash
touch src/tradepulse/core/metrics.py
```

```python
from prometheus_client import CONTENT_TYPE_LATEST, Counter, Histogram, generate_latest

HTTP_REQUESTS_TOTAL = Counter(
    "tradepulse_http_requests_total",
    "Total number of HTTP requests processed by TradePulse API.",
    labelnames=("method", "route", "status"),
)

HTTP_REQUEST_DURATION_SECONDS = Histogram(
    "tradepulse_http_request_duration_seconds",
    "HTTP request duration in seconds.",
    labelnames=("method", "route"),
    buckets=(0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0),
)


def observe_http_request(
    method: str,
    route: str,
    status_code: int,
    duration_seconds: float,
) -> None:
    """Фиксирует счетчик и длительность HTTP-запроса в метриках Prometheus."""
    status_str = str(status_code)
    HTTP_REQUESTS_TOTAL.labels(method=method, route=route, status=status_str).inc()
    HTTP_REQUEST_DURATION_SECONDS.labels(method=method, route=route).observe(duration_seconds)


def render_prometheus_metrics() -> tuple[bytes, str]:
    """Формирует payload метрик в текстовом формате Prometheus."""
    return generate_latest(), CONTENT_TYPE_LATEST
```

---

### Шаг 3. Middleware для замера запросов и эндпоинт `/metrics`

Добавим `PrometheusMetricsMiddleware` в `src/tradepulse/api/middleware.py` (рядом с `RequestErrorGroupingMiddleware`), чтобы каждый запрос измерялся по времени и фиксировал статус (`500` при необработанном исключении, иначе реальный `response.status_code`), а сам `/metrics` не раздувал статистику лишним шумом.

Обновим `src/tradepulse/api/middleware.py`:

```python
import time
import uuid

from fastapi import Request, Response
import sentry_sdk
from starlette.middleware.base import BaseHTTPMiddleware, RequestResponseEndpoint
from starlette.types import ASGIApp

from tradepulse.core.metrics import observe_http_request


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


class PrometheusMetricsMiddleware(BaseHTTPMiddleware):
    """Записывает счетчик и длительность HTTP-запросов для Prometheus."""

    def __init__(self, app: ASGIApp) -> None:
        super().__init__(app)

    async def dispatch(
        self,
        request: Request,
        call_next: RequestResponseEndpoint,
    ) -> Response:
        if request.url.path == "/metrics":
            return await call_next(request)

        started_at = time.perf_counter()
        status_code = 500
        try:
            response = await call_next(request)
            status_code = response.status_code
            return response
        finally:
            route_pattern = _resolve_route_pattern(request)
            elapsed = time.perf_counter() - started_at
            observe_http_request(
                method=request.method,
                route=route_pattern,
                status_code=status_code,
                duration_seconds=elapsed,
            )
```

Подключим `PrometheusMetricsMiddleware` и эндпоинт `GET /metrics` в `src/tradepulse/main.py`:

```python
from fastapi import FastAPI, HTTPException, Response
from fastapi.middleware.cors import CORSMiddleware

from tradepulse.api.middleware import (
    PrometheusMetricsMiddleware,
    RequestErrorGroupingMiddleware,
)
from tradepulse.api.v1 import assets, auth
from tradepulse.core.config import settings
from tradepulse.core.database import engine
from tradepulse.core.metrics import render_prometheus_metrics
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
app.add_middleware(PrometheusMetricsMiddleware)

setup_logfire(app=app, engine=engine, app_settings=settings)

app.include_router(auth.router, prefix="/api/v1")
app.include_router(assets.router, prefix="/api/v1")


@app.get("/metrics")
async def metrics_endpoint() -> Response:
    """Отдает метрики приложения в формате Prometheus."""
    if not settings.metrics_enabled:
        raise HTTPException(status_code=404, detail="Metrics disabled")

    payload, content_type = render_prometheus_metrics()
    return Response(content=payload, media_type=content_type)
```

---

### Шаг 4. Конфиг Prometheus и сервисы `prometheus` + `grafana` в `docker-compose.yml`

Создадим файл конфигурации скрапинга `observability/prometheus.yml` (внутри сети `tradepulse-network` Prometheus будет опрашивать сервис `api` или `api-dev` по порту `8000` на пути `/metrics`):

```bash
mkdir -p observability
```

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "tradepulse-api"
    metrics_path: "/metrics"
    static_configs:
      - targets: ["api:8000", "api-dev:8000"]
```

Добавим сервисы `prometheus` и `grafana` в наш единый `docker-compose.yml` под профилем `observability` (рядом с `bugsink`), пробросив порты `9090:9090` для Prometheus и `3001:3000` для Grafana (чтобы не конфликтовать с фронтендом на `3000` и API на `8000`):

```yaml
  prometheus:
    image: prom/prometheus:latest
    container_name: tradepulse-prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
    ports:
      - "9090:9090"
    volumes:
      - ./observability/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    networks:
      - tradepulse-network
    profiles:
      - observability
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: tradepulse-grafana
    ports:
      - "3001:3000"
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_ADMIN_USER:-admin}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD:-admin}
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - tradepulse-network
    profiles:
      - observability
    restart: unless-stopped
```

И добавим тома `prometheus_data` и `grafana_data` в секцию `volumes:` того же `docker-compose.yml`:

```yaml
volumes:
  postgres_data:
    driver: local
  postgres_dev_data:
  bugsink_data:
  prometheus_data:
  grafana_data:
```

Поднимаем весь стек наблюдаемости (`bugsink`, `prometheus`, `grafana`) одной командой по профилю:

```bash
docker compose --profile observability up -d
```

---

### Шаг 5. Как пользоваться Prometheus и Grafana на практике

Когда контейнеры подняты (`docker compose --profile observability up -d`), сам по себе Prometheus просто складывает временные ряды в свою базу, а Grafana ждет, пока вы покажете ей, откуда брать данные и что рисовать. Разберем по шагам, как работать с обоими интерфейсами — от быстрой проверки в Prometheus до готовых и своих дашбордов в Grafana.

#### 1. Проверяем сбор метрик и PromQL в Prometheus (`http://localhost:9090`)
* **Смотрим статус целей (`Status -> Target health`):** здесь видно, дотянулся ли Prometheus до нашего API по `/metrics`. В job `tradepulse-api` цель `api:8000` или `api-dev:8000` должна быть в статусе `UP` (если поднят только один профиль сервиса, второй таргет может быть `DOWN` — это ожидаемо).
* **Тестируем запросы во вкладке `Graph`:** в верхней строке вводим PromQL-выражение, жмем **Execute** и переключаемся между **Table** (текущие значения) и **Graph** (график во времени). Справа сверху можно выбрать временное окно (например, `15m`, `1h`, `6h`) и шаг обновления (`Refresh`).
* **Полезные базовые запросы под наш сервис:**
  * RPS по эндпоинтам: `sum(rate(tradepulse_http_requests_total[1m])) by (route, method)`
  * Доля ошибок `5xx`: `sum(rate(tradepulse_http_requests_total{status=~"5.."}[5m])) / sum(rate(tradepulse_http_requests_total[5m]))`
  * Оценка `p95` времени ответа: `histogram_quantile(0.95, sum(rate(tradepulse_http_request_duration_seconds_bucket[5m])) by (le, route))`

#### 2. Подключаем источник данных в Grafana (`http://localhost:3001`)
* Заходим в Grafana под логином и паролем из `GF_SECURITY_ADMIN_USER` и `GF_SECURITY_ADMIN_PASSWORD` (по умолчанию `admin` / `admin`; при первом входе Grafana может предложить сменить пароль).
* В левом меню открываем **Connections -> Data sources -> Add data source** и выбираем **Prometheus**.
* В поле **Connection / URL** указываем `http://prometheus:9090` (так контейнеры общаются внутри общей сети `tradepulse-network`), при необходимости проверяем **Scrape interval** и жмем **Save & test** внизу страницы — должен появиться зеленый статус, что источник данных подключен успешно.

#### 3. Готовые дашборды vs свой дашборд с нуля: что выбрать
Не обязательно рисовать каждый график вручную с нуля — на практике комбинируют оба подхода:
* **Готовые дашборды сообщества (Grafana Dashboards / `grafana.com/grafana/dashboards`):** отлично подходят для типовых задач (например, общие метрики HTTP/веб-сервисов или инфраструктурных экспортеров), когда хочется быстро получить готовый набор панелей и переменных. Импортируются через **Dashboards -> New -> Import** по ID дашборда или через вставку JSON-модели. Минус — чужие дашборды часто завязаны на имена метрик и лейблов других экспортеров (например, `http_requests_received_total` вместо наших `tradepulse_http_requests_total`), поэтому под свои кастомные метрики их все равно приходится адаптировать.
* **Свой дашборд под задачи проекта:** лучше всего собирать под свои метрики (`tradepulse_http_requests_total`, `tradepulse_http_request_duration_seconds`) и реальные сценарии API. Такой дашборд не перегружен лишними графиками, сразу показывает проблемные ручки и легко сохраняется в JSON для репозитория.

#### 4. Собираем свой дашборд и разбираемся с кнопками интерфейса Grafana
* Переходим в **Dashboards -> New -> New dashboard**.
* **Кнопка `Add` (или `Add visualization`):** добавляет новую панель на сетку дашборда. В редакторе панели внизу в блоке **Query** выбираем наш data source `Prometheus`, пишем PromQL в поле **Metric / Code** (кнопка переключения между конструктором **Builder** и текстовым редактором **Code** обычно находится справа на строке запроса) и жмем **Run queries** (или иконку обновления/выполнения запроса), чтобы обновить превью.
* **Справа в редакторе панели** настраиваем тип визуализации (*Time series* для графиков во времени, *Stat* или *Gauge* для текущего числа вроде RPS или доли ошибок), заголовок панели в блоке **Panel options** и единицы измерения (**Standard options -> Unit**, например `req/s`, `percent (0.0-1.0)` или `seconds (s)`).
* **Кнопка `Apply` в правом верхнем углу редактора панели:** сохраняет панель и возвращает на сетку дашборда (если нажать крестик или **Discard**, изменения по панели не применятся).
* **На самой сетке дашборда:** каждую панель можно перетащить за заголовок, потянуть за правый нижний угол, чтобы изменить размер, а через меню на самой панели (три точки) — дублировать (**Duplicate**), отредактировать (**Edit**) или удалить (**Remove**).
* **Кнопка `Save dashboard` (иконка дискеты вверху справа):** фиксирует сам дашборд — задаем название, при необходимости папку и жмем **Save**.
* **Селектор времени и автообновление в правом верхнем углу:** выпадающий список интервала (например, `Last 15 minutes`, `Last 1 hour`, `Last 6 hours`) и кнопка автообновления (**Refresh interval**, например `5s`, `10s`, `30s`) позволяют наблюдать за нагрузкой в реальном времени во время прогона запросов или нагрузочного теста.

Для старта достаточно собрать 3 базовые панели:
1. **Request Rate (RPS)** — `sum(rate(tradepulse_http_requests_total[1m])) by (route)` в виде *Time series*.
2. **HTTP 5xx Error Rate** — `sum(rate(tradepulse_http_requests_total{status=~"5.."}[5m])) or vector(0)` в виде *Stat* или *Time series*.
3. **Response Latency p95** — `histogram_quantile(0.95, sum(rate(tradepulse_http_request_duration_seconds_bucket[5m])) by (le, route))` в секундах (*Time series*).

---

### Шаг 6. Тесты метрик и эндпоинта `/metrics` и проверка `just qa`

Добавим тест `tests/unit/test_metrics.py`, который проверяет работу middleware замера запросов и отдачу `/metrics` в формате Prometheus:

```bash
touch tests/unit/test_metrics.py
```

```python
from fastapi import FastAPI
from httpx import ASGITransport, AsyncClient
import pytest

from tradepulse.api.middleware import PrometheusMetricsMiddleware
from tradepulse.core.metrics import render_prometheus_metrics

pytestmark = pytest.mark.unit


async def test_prometheus_metrics_middleware_records_request() -> None:
    """Middleware фиксирует счетчик и длительность запроса в метриках Prometheus."""
    test_app = FastAPI()
    test_app.add_middleware(PrometheusMetricsMiddleware)

    @test_app.get("/api/v1/ping")
    async def ping() -> dict[str, str]:
        return {"status": "ok"}

    transport = ASGITransport(app=test_app)
    async with AsyncClient(transport=transport, base_url="http://testserver") as client:
        response = await client.get("/api/v1/ping")

    assert response.status_code == 200
    payload, content_type = render_prometheus_metrics()
    assert "text/plain" in content_type
    text = payload.decode("utf-8")
    assert "tradepulse_http_requests_total" in text
    assert "tradepulse_http_request_duration_seconds" in text
```

Запустим форматирование и полный конвейер проверки:

```bash
just fix
just qa
```

> **Грабли: Частые ошибки при настройке Prometheus и Grafana**  
> 1. **Высокая кардинальность лейблов (*high cardinality*):** никогда не кладите в лейблы метрик сырой `request.url.path` с ID сущностей, `user_id` или `request_id` — иначе число временных рядов в Prometheus вырастет лавинообразно и съест память. Используйте шаблон маршрута (`route.path`).  
> 2. **Опрос `/metrics` самого себя без исключения:** если middleware считает каждый запрос к `/metrics`, это добавляет лишний шум в статистику; пропускайте `/metrics` в middleware.  
> 3. **Конфликт портов с приложением и фронтендом:** держим Grafana на `3001:3000`, Prometheus на `9090:9090`, Bugsink на `8001:8000`, а `api` / `api-dev` на `8000:8000` в единой сети `tradepulse-network` под профилем `observability`.

---

### Контрольная точка
К этому моменту в `TradePulse` настроен сбор метрик и полный стек наблюдаемости в `docker-compose.yml`:
1. Установлен `prometheus-client`, добавлена настройка `metrics_enabled` в `Settings` и файлы окружения.
2. Реализован модуль `src/tradepulse/core/metrics.py`, `PrometheusMetricsMiddleware` в `src/tradepulse/api/middleware.py` и эндпоинт `/metrics` в `src/tradepulse/main.py`.
3. Добавлены сервисы `prometheus` и `grafana` в `docker-compose.yml` через `profiles` (`observability`) с конфигом `observability/prometheus.yml`, подробно разобраны работа с Prometheus, готовые и свои дашборды и интерфейс Grafana, добавлен тест `tests/unit/test_metrics.py` и проверен конвейер `just qa`.

Рабочий пример кода этого этапа доступен в ветке:  
`https://github.com/macalistervadim/tradepulse/tree/chapter-05-prometheus-grafana`
