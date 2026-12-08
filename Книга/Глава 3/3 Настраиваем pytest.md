### О чем эта подглава
В этой части мы установим тестовый инструментарий в группу зависимостей разработки, сконфигурируем `pytest` и плагин `pytest-asyncio` в файле `pyproject.toml`, адаптируем правила линтера `ruff` для тестового кода и спроектируем базовые фикстуры в `tests/conftest.py` для тестирования ASGI-приложения без поднятия внешнего HTTP-сервера.

* **Что сделаем:** добавим библиотеки `pytest`, `pytest-asyncio`, `httpx` и `pytest-cov` через `uv add --dev`, настроим строгий автоматический режим работы с корутинами (`asyncio_mode = "auto"`), разрешим использование оператора `assert` в тестах в конфигурации `ruff`, подготовим модуль настройки тестовой среды `.env.test` и реализуем базовую фикстуру `async_client` на базе `httpx.ASGITransport`.
* **Исходное состояние проекта:** спроектирована и создана пакетная структура каталогов `tests/unit/` и `tests/integration/` (по итогам подглавы 3.2).
* **Ветка в репозитории:** `chapter-03-pytest-setup` (готовый результат для тех, кто читает главу изолированно).

> **Что почитать для углубления:**
> * Официальная документация `pytest-asyncio`: раздел *«Modes (auto vs strict)»* и управление областью видимости цикла событий (`asyncio_default_fixture_loop_scope`).
> * Документация `HTTPX`: раздел *«Testing FastAPI / ASGI applications with ASGITransport»*.
> * Документация FastAPI: раздел *«Testing: Extended Testing with AsyncClient»*.
> * Брайан Оккен, *«Python Testing with pytest»* (Pragmatic Bookshelf, 2022) — управление жизненным циклом фикстур (`yield`-фикстуры и очистка ресурсов).

---

### Как работает тестирование асинхронного FastAPI в памяти

В классическом синхронном веб-фреймворке (например, Flask или Django) для тестирования эндпоинтов используется встроенный тестовый клиент, который напрямую вызывает WSGI-функцию приложения. В FastAPI и экосистеме ASGI все обработчики маршрутов, зависимости (`Depends`) и операции с базой данных (`asyncpg`) являются корутинами.

Для их тестирования мы связываем три компонента:
1. **`pytest-asyncio`:** перехватывает асинхронные тестовые функции (`async def test_...`) и асинхронные фикстуры (`async def my_fixture()`), планируя их выполнение в едином цикле событий `asyncio`.
2. **`httpx.AsyncClient`:** современный асинхронный HTTP-клиент, интерфейс которого максимально повторяет популярную библиотеку `requests`, но поддерживает неблокирующий `await client.get(...)`.
3. **`httpx.ASGITransport`:** транспортный адаптер, который перенаправляет HTTP-запросы от `AsyncClient` напрямую в ASGI-интерфейс объекта `app` (экземпляр `FastAPI`) в оперативной памяти — без открытия реальных TCP-портов и запуска Uvicorn.

---

### Шаг 1. Установка тестовых зависимостей через uv

Тестовые библиотеки не нужны в производственном Docker-образе. Добавим их в изолированную группу зависимостей разработки (`dev`) с помощью флага `--dev`:

```bash
uv add --dev "pytest>=8.3.0" "pytest-asyncio>=0.24.0" "httpx>=0.27.0" "pytest-cov>=6.0.0"
```

* `pytest` — ядро тестового фреймворка.
* `pytest-asyncio` — поддержка выполнения асинхронных тестов и фикстур.
* `httpx` — асинхронный ASGI/HTTP клиент (используется внутри встроенного `TestClient` самого FastAPI, а также напрямую для асинхронных тестов).
* `pytest-cov` — плагин интеграции `coverage.py` для замера покрытия кода.

Проверьте секцию `[dependency-groups]` в `pyproject.toml`: все четыре пакета зафиксированы в группе `dev`.

---

### Шаг 2. Конфигурация pytest и Ruff в pyproject.toml

В современных проектах на Python все настройки инструментов хранятся централизованно в `pyproject.toml`, без создания разрозненных файлов вроде `pytest.ini` или `.coveragerc`.

Откройте `pyproject.toml` и добавьте секцию конфигурации `pytest`:

```toml
[tool.pytest.ini_options]
# Корневой каталог поиска тестов
testpaths = ["tests"]
# Явное добавление src в PYTHONPATH при запуске pytest
pythonpath = ["src"]
# Автоматический режим для асинхронных тестов (не нужно вешать @pytest.mark.asyncio на каждый тест)
asyncio_mode = "auto"
# Единый scope цикла событий для предотвращения конфликтов пула asyncpg между тестами
asyncio_default_fixture_loop_scope = "session"
# Полезные флаги по умолчанию: подробный вывод, строгость маркеров и вывод 5 самых медленных тестов
addopts = [
    "-v",
    "--strict-markers",
    "--tb=short",
    "--durations=5",
]
# Регистрация пользовательских маркеров для выборочного запуска
markers = [
    "unit: быстрые модульные тесты без внешних зависимостей",
    "integration: интеграционные тесты с реальной базой данных PostgreSQL",
]

asyncio_default_test_loop_scope = "session"
```

#### Разбор критически важных параметров:
* **`asyncio_mode = "auto"`:** по умолчанию `pytest-asyncio` работает в режиме `strict`, требуя вручную декорировать каждую тестовую функцию и фикстуру маркером `@pytest.mark.asyncio`. Режим `"auto"` избавляет от визуального шума: любая `async def test_*` автоматически распознается и запускается как корутина.
* **`asyncio_default_fixture_loop_scope = "session"`:** ключевой параметр для работы с `SQLAlchemy` и `asyncpg`. Движок `AsyncEngine` и его пул соединений привязываются к конкретному экземпляру `Event Loop` при первом обращении. Если для каждого теста будет создаваться новый цикл событий (`function`), во втором тесте пул `asyncpg` упадет с ошибкой `RuntimeError: Task got Future attached to a different loop`. Единый цикл событий на всю сессию тестирования полностью решает эту проблему.

#### Адаптация правил Ruff для каталога `tests/`
Строгие правила безопасности `ruff` (в частности, правило `S101` из набора `flake8-bandit`) запрещают использование оператора `assert` в рабочем коде, так как при запуске Python с флагом оптимизации `-O` ассерты вырезаются из байт-кода. Однако в `pytest` оператор `assert` — главный инструмент проверок.

Убедитесь, что в `pyproject.toml` в секции `[tool.ruff.lint.per-file-ignores]` настроены исключения для тестов:

```toml
[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = [
    "S101",    # Разрешаем использование assert в тестах
    "ARG",     # Разрешаем неиспользуемые аргументы (фикстуры pytest передаются по имени)
    "PLR2004", # Разрешаем "магические" числа в тестовых проверках (например, статус-код 201)
]
```

---

### Шаг 3. Подготовка конфигурации тестового окружения

Чтобы тесты никогда не затрагивали локальную базу данных разработки (`tradepulse_db`), подготовим отдельную конфигурацию окружения для тестовых прогонов.

В `src/tradepulse/core/config.py` класс `Settings` наследуется от `BaseSettings`. Благодаря приоритету переменных окружения над `.env`-файлом в `pydantic-settings`, мы можем передавать параметры тестовой базы через переменные окружения или отдельный файл `.env.test`.

Создайте файл `.env.test` в корне проекта (и убедитесь, что он добавлен в `.gitignore`, но его шаблон зафиксирован):

```bash
cat << 'EOF' > .env.test
ENVIRONMENT=test
DEBUG=false

POSTGRES_USER=tradepulse_test
POSTGRES_PASSWORD=tradepulse_test_password
POSTGRES_HOST=localhost
POSTGRES_PORT=5434
POSTGRES_DB=tradepulse_test_db

DB_POOL_SIZE=5
DB_MAX_OVERFLOW=5
DB_ECHO=false
EOF
```

*(Порт `5434` и имя базы `tradepulse_test_db` мы свяжем с изолированным контейнером в следующей подглаве 3.4).*

---

### Шаг 4. Проектирование корневого conftest.py и фикстуры AsyncClient

Файл `tests/conftest.py` автоматически загружается фреймворком `pytest` перед запуском любых тестов. Все фикстуры, объявленные в нем, становятся доступны во всех вложенных модулях без явного импорта.

На этом этапе мы реализуем:
1. Подмену переменных окружения из `.env.test` **до** импорта модулей приложения `tradepulse`.
2. Асинхронную фикстуру `async_client`, оборачивающую приложение `FastAPI` в `ASGITransport`.

Откройте `tests/conftest.py` и добавьте базовую конфигурацию:

```python
from collections.abc import AsyncGenerator
import os
from pathlib import Path

from dotenv import load_dotenv
import pytest
from httpx import ASGITransport, AsyncClient

# 1. Загружаем тестовые переменные окружения ДО импорта приложения и настроек
env_test_path = Path(__file__).resolve().parent.parent / ".env.test"
if env_test_path.exists():
    load_dotenv(dotenv_path=env_test_path, override=True)
else:
    os.environ.setdefault("ENVIRONMENT", "test")
    os.environ.setdefault("POSTGRES_PORT", "5434")
    os.environ.setdefault("POSTGRES_DB", "tradepulse_test_db")

# Импортируем приложение только после инициализации тестового окружения
from tradepulse.main import app  # noqa: E402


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

*(Примечание: библиотека `python-dotenv` уже установлена в проекте как транзитивная зависимость `pydantic-settings[dotenv]` или `uvicorn`).*

#### Важный нюанс с `lifespan` в `ASGITransport`
По умолчанию `httpx.ASGITransport` обрабатывает HTTP-запросы, но **не запускает** события жизненного цикла приложения (`lifespan` — инициализацию пула или логирования) автоматически. Если в `lifespan` вашего приложения выполняется критическая инициализация ресурсов (например, подключение к Redis или прогрев кэша), для запуска событий старта и остановки используется пакет `asgi-lifespan` (`LifespanManager`). В нашем приложении `AsyncEngine` и `async_session_maker` инициализируются лениво при первом запросе к базе данных, поэтому `ASGITransport` работает напрямую без дополнительных оберток.

---

### Шаг 5. Пробный запуск pytest и проверка Quality Gate

Проверим, что `pytest` корректно видит структуру каталогов, загружает конфигурацию из `pyproject.toml` и не конфликтует с линтерами:

```bash
uv run pytest
```

Ожидаемый вывод (пока без тестовых функций):
```text
============================= test session starts ==============================
platform darwin -- Python 3.13.0, pytest-8.3.3, pluggy-1.5.0
rootdir: /Users/macbook/WORK/projects/book/tradepulse
configfile: pyproject.toml
testpaths: tests
plugins: asyncio-0.24.0, cov-6.0.0, anyio-4.6.0
asyncio: mode=Mode.AUTO, default_loop_scope=session
collected 0 items

============================ no tests ran in 0.01s =============================
```

Обратите внимание на строку `asyncio: mode=Mode.AUTO, default_loop_scope=session` — это подтверждает, что асинхронный раннер настроен верно.

Запустим проверку форматирования и строгой типизации:

```bash
just check
```

Вывод:
```text
uv run ruff check .
All checks passed!
uv run mypy src
Success: no issues found in 14 source files
```

> **Грабли: Ошибка `RuntimeError: Task got Future attached to a different loop`**  
> Одна из самых частых проблем при тестировании асинхронного SQLAlchemy в Python: глобальный объект `engine` (созданный в `tradepulse/core/database.py`) привязывает свой пул соединений `asyncpg` к тому циклу событий `asyncio`, в котором был выполнен самый первый SQL-запрос.  
> Если в `pyproject.toml` не указать `asyncio_default_fixture_loop_scope = "session"` (или если использовать устаревшие ручные фикстуры переопределения `event_loop`), то каждый следующий тест получит новый цикл событий, в то время как `engine` продолжит хранить сокеты в старом цикле.  
> Единый `session`-скоуп для цикла событий гарантирует, что все тесты и фикстуры выполняются в одном `Event Loop`.

---

### Контрольная точка
К этому моменту тестовый раннер полностью настроен:
1. В группу `dev` добавлены библиотеки `pytest`, `pytest-asyncio`, `httpx` и `pytest-cov`.
2. В `pyproject.toml` активирован автоматический асинхронный режим (`asyncio_mode = "auto"`) с единым циклом событий на всю сессию (`session`).
3. Правила `ruff` адаптированы для поддержки `assert` и фикстур в каталоге `tests/`.
4. В `tests/conftest.py` реализована загрузка изолированного тестового окружения и базовая фикстура `async_client` на базе `ASGITransport`.

Рабочий пример кода этого этапа доступен в ветке:  
https://github.com/macalistervadim/tradepulse/tree/chapter-03-pytest-setup
