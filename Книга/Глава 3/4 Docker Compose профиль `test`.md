### О чем эта подглава
В этой части мы изолируем тестовое окружение на уровне инфраструктуры с помощью механизмов профилей Docker Compose и настроим автоматический жизненный цикл схемы базы данных внутри `pytest`.

* **Что сделаем:** расширим `docker-compose.yml` новым сервисом `postgres-test`, привязанным к профилю `test` и отдельному внешнему порту (`5434`), настроим автоматическое накатывание миграций Alembic перед запуском тестов и реализуем фикстуру очистки таблиц между тестовыми сценариями для обеспечения строгой детерминированности прогонов.
* **Исходное состояние проекта:** установлены `pytest`, `pytest-asyncio`, `httpx` и `pytest-cov`, создан файл `.env.test` и настроена базовая фикстура `async_client` в `tests/conftest.py` (по итогам подглавы 3.3).
* **Ветка в репозитории:** `chapter-03-docker-test-profile` (готовый результат для тех, кто читает главу изолированно).

> **Что почитать для углубления:**
> * Официальная документация Docker Compose: раздел *«Using profiles with Compose»*.
> * Документация PostgreSQL 17: раздел *«Performance Tips: Non-Durable Settings»* (оптимизация `fsync=off` и `synchronous_commit=off` для временных тестовых БД в оперативной памяти `tmpfs`).
> * Брайан Оккен, *«Python Testing with pytest»* (Pragmatic Bookshelf, 2022) — проектирование фикстур уровня сессии (`scope="session"`) и функции (`scope="function"`).
> * Документация Alembic: раздел *«Running Alembic Programmatically»* (`alembic.command.upgrade`).

---

### Почему для тестов нужна отдельная база данных

Попытка запускать интеграционные тесты поверх основной локальной базы разработки (`tradepulse_db`) неизбежно приводит к двум классам проблем:
1. **Загрязнение данных:** тестовые сценарии создают фиктивные тикеры (`TEST_AAPL`, `FAKE_BTC`) и удаляют записи, разрушая состояние, с которым вы работаете при ручной отладке API.
2. **Недетерминированность тестов:** если в базе разработки уже лежит запись с тикером `AAPL` (созданная вами через `curl` в прошлой главе), тест проверки создания `AAPL` упадет с кодом `409 Conflict`, хотя сам код полностью исправен.

Профили Docker Compose позволяют держать описание тестовой инфраструктуры в том же файле `docker-compose.yml`, не запуская ее при обычной разработке (`--profile dev`). Более того, поскольку тестовая база является временной и ее сохранность после перезагрузки контейнера не требуется, мы можем разместить ее файлы в оперативной памяти (**`tmpfs`**), ускорив выполнение SQL-операций в 5–10 раз.

---

### Шаг 1. Добавление профиля `test` в docker-compose.yml

Откройте `docker-compose.yml` в корне проекта и добавьте сервис `postgres-test` в профиль `test`. Обратите внимание на ключевые отличия от основного сервиса `postgres`:
* **`profiles: ["test"]`** — сервис запускается исключительно при явной передаче флага `--profile test`.
* **`ports: ["5434:5432"]`** — проброс на отдельный внешний порт `5434`, чтобы избежать конфликта с базой разработки (`5432` или `5433`).
* **`tmpfs: ["/var/lib/postgresql/data"]`** — хранение данных PostgreSQL непосредственно в RAM без записи на SSD/HDD, что обеспечивает максимальную скорость создания таблиц и очистки данных.
* **Отключенный `fsync` (`command: postgres -c fsync=off ...`)** — отключение принудительного сброса буферов на диск для временного тестового инстанса.

Обновите `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:17-alpine
    container_name: tradepulse-postgres
    profiles: ["dev"]
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-tradepulse}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-tradepulse_password}
      POSTGRES_DB: ${POSTGRES_DB:-tradepulse_db}
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - postgres_dev_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-tradepulse} -d ${POSTGRES_DB:-tradepulse_db}"]
      interval: 5s
      timeout: 5s
      retries: 5

  postgres-test:
    image: postgres:17-alpine
    container_name: tradepulse-postgres-test
    profiles: ["test"]
    environment:
      POSTGRES_USER: tradepulse_test
      POSTGRES_PASSWORD: tradepulse_test_password
      POSTGRES_DB: tradepulse_test_db
    ports:
      - "5434:5432"
    # Храним тестовую БД в оперативной памяти (RAM) для максимальной скорости прогонов
    tmpfs:
      - /var/lib/postgresql/data
    # Отключаем гарантии долговечности диска (WAL fsync), так как база временная
    command: >
      postgres
      -c fsync=off
      -c synchronous_commit=off
      -c full_page_writes=off
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U tradepulse_test -d tradepulse_test_db"]
      interval: 2s
      timeout: 3s
      retries: 10

volumes:
  postgres_dev_data:
```

Проверим запуск изолированного тестового контейнера:

```bash
docker compose --profile test up postgres-test -d
```

Убедитесь, что контейнер перешел в статус `healthy`:

```bash
docker compose --profile test ps
```

---

### Шаг 2. Программный накат миграций Alembic и очистка таблиц в conftest.py

Теперь свяжем `pytest` с развернутым контейнером `postgres-test`. Нам необходимо решить две задачи:
1. **Инициализация схемы (`scope="session"`, `autouse=True`):** перед запуском самого первого теста в сессии `pytest` должен автоматически применить все актуальные миграции Alembic (`upgrade head`) к пустой базе `tradepulse_test_db`. Это гарантирует, что тесты проверяют именно ту схему таблиц и индексов, которая описана в ревизиях, а не сгенерированную в обход миграций через `Base.metadata.create_all()`.
2. **Изоляция данных между тестами (`scope="function"`, `autouse=True`):** после каждого отдельного теста таблицы должны очищаться (`TRUNCATE ... RESTART IDENTITY CASCADE`), чтобы тесты могли выполняться в любом порядке без взаимного влияния.

Обновите файл `tests/conftest.py`:

```python
from collections.abc import AsyncGenerator
import os
from pathlib import Path

from alembic import command
from alembic.config import Config
from dotenv import load_dotenv
import pytest
from httpx import ASGITransport, AsyncClient
from sqlalchemy import text
from sqlalchemy.pool import NullPool
from sqlalchemy.ext.asyncio import AsyncEngine, create_async_engine

# 1. Загружаем тестовые переменные окружения ДО импорта приложения и настроек
ROOT_DIR = Path(__file__).resolve().parent.parent
env_test_path = ROOT_DIR / ".env.test"

if env_test_path.exists():
    load_dotenv(dotenv_path=env_test_path, override=True)
else:
    os.environ.setdefault("ENVIRONMENT", "test")
    os.environ.setdefault("POSTGRES_USER", "tradepulse_test")
    os.environ.setdefault("POSTGRES_PASSWORD", "tradepulse_test_password")
    os.environ.setdefault("POSTGRES_HOST", "localhost")
    os.environ.setdefault("POSTGRES_PORT", "5434")
    os.environ.setdefault("POSTGRES_DB", "tradepulse_test_db")

# Импортируем модули приложения строго после загрузки .env.test
from tradepulse.core.config import settings  # noqa: E402
from tradepulse.core.database import Base  # noqa: E402
from tradepulse.main import app  # noqa: E402


@pytest.fixture(scope="session", autouse=True)
def apply_migrations() -> None:
    """Однократно применяет все миграции Alembic к тестовой БД перед стартом тестов."""
    alembic_cfg = Config(str(ROOT_DIR / "alembic.ini"))
    alembic_cfg.set_main_option("script_location", str(ROOT_DIR / "migrations"))
    # Передаем URL тестовой базы данных в конфигурацию Alembic
    alembic_cfg.set_main_option("sqlalchemy.url", settings.database_url)

    # Применяем миграции до актуальной ревизии head
    command.upgrade(alembic_cfg, "head")


@pytest.fixture(scope="session")
async def test_engine() -> AsyncGenerator[AsyncEngine, None]:
    """Создает изолированный движок для служебных операций очистки БД в тестах."""
    engine = create_async_engine(
        settings.database_url,
        poolclass=NullPool,
    )
    yield engine
    await engine.dispose()


@pytest.fixture(scope="function", autouse=True)
async def clean_tables(
    apply_migrations: None,
    test_engine: AsyncEngine,
) -> AsyncGenerator[None, None]:
    """Гарантирует пустое состояние всех таблиц перед каждым тестом."""
    yield

    # Собираем имена всех зарегистрированных в метаданных таблиц
    table_names = [table.name for table in Base.metadata.sorted_tables]
    if not table_names:
        return

    tables_str = ", ".join(f'"{name}"' for name in table_names)
    async with test_engine.begin() as conn:
        # Быстрая очистка с обнулением счетчиков автоинкремента (ID снова начинаются с 1)
        await conn.execute(text(f"TRUNCATE TABLE {tables_str} RESTART IDENTITY CASCADE;"))


@pytest.fixture(scope="function")
async def async_client() -> AsyncGenerator[AsyncClient, None]:
    """Асинхронный HTTP-клиент для прямого тестирования ASGI-приложения."""
    transport = ASGITransport(app=app)
    async with AsyncClient(
        transport=transport,
        base_url="http://testserver",
    ) as client:
        yield client
```

---

### Архитектурный разбор механизма изоляции

1. **Программный запуск Alembic (`command.upgrade(alembic_cfg, "head")`):**  
   Вместо дублирования создания схемы через `metadata.create_all()`, мы вызываем сам `Alembic` программно. Это дает двойную пользу:
   * Тестовая база гарантированно идентична продакшен-схеме до последнего индекса и ограничения.
   * Каждый прогон тестов автоматически проверяет работоспособность самих скриптов миграций — если в новой миграции допущена синтаксическая ошибка, тестовый прогон мгновенно это обнаружит.
2. **Очистка через `TRUNCATE ... RESTART IDENTITY CASCADE`:**  
   Выполнение очистки после завершения каждого теста (`yield` в начале фикстуры `clean_tables`) сбрасывает не только строки, но и последовательности первичных ключей (`SERIAL` / `IDENTITY`). В каждом тесте первая созданная запись гарантированно получит `id = 1`.
3. **Использование `NullPool` в служебном движке `test_engine`:**  
   Для служебных операций `TRUNCATE` мы используем отдельный `test_engine` с отключенным пулом соединений (`NullPool`), чтобы не конкурировать за сокеты с основным пулом приложения `tradepulse.core.database.engine`.

---

### Шаг 3. Проверка работы тестовой инфраструктуры

Убедимся, что контейнер `postgres-test` запущен, и выполним тестовый прогон `pytest` вместе с проверкой линтеров:

```bash
uv run pytest
```

При запуске `pytest` выполнит фикстуру `apply_migrations` (в консоли появятся информационные логи Alembic о накате миграции `create assets table` на базу `tradepulse_test_db` на порту `5434`):

```text
============================= test session starts ==============================
platform darwin -- Python 3.13.0, pytest-8.3.3, pluggy-1.5.0
rootdir: /Users/macbook/WORK/projects/book/tradepulse
configfile: pyproject.toml
testpaths: tests
plugins: asyncio-0.24.0, cov-6.0.0, anyio-4.6.0
asyncio: mode=Mode.AUTO, default_loop_scope=session
collected 0 items

============================ no tests ran in 0.14s =============================
```

Проверим, что новый код в `tests/conftest.py` соответствует правилам форматирования и типизации:

```bash
just fix
just check
```

> **Грабли: Ошибка `RuntimeError: asyncio.run() cannot be called from a running event loop` при вызове Alembic**  
> Функция `alembic.command.upgrade()` внутри себя вызывает `asyncio.run(...)` (из функции `run_migrations_online()` в `migrations/env.py`).  
> Если объявить фикстуру `apply_migrations` как асинхронную (`async def apply_migrations()`), `pytest-asyncio` запустит ее внутри уже работающего цикла событий, и вызов `asyncio.run()` внутри Alembic упадет с `RuntimeError`.  
> Именно поэтому фикстура `apply_migrations` объявлена как **синхронная** (`def apply_migrations() -> None:`) со скоупом `session` — она отрабатывает до инициализации асинхронного цикла событий тестов.

---

### Контрольная точка
К этому моменту изолированная тестовая инфраструктура готова:
1. В `docker-compose.yml` добавлен высокоскоростной контейнер `postgres-test` (на `tmpfs` в RAM) в профиле `test` на порту `5434`.
2. В `tests/conftest.py` реализован программный накат миграций Alembic перед стартом тестовой сессии.
3. Настроена автоматическая очистка всех таблиц с обнулением счетчиков `ID` после каждого теста.

Рабочий пример кода этого этапа доступен в ветке:  
https://github.com/macalistervadim/tradepulse/tree/chapter-03-docker-test-profile
