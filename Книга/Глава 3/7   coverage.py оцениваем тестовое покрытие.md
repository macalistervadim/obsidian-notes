## 3.7. `coverage.py`: оцениваем тестовое покрытие

### О чем эта подглава
В этой части мы настроим объективную метрику полноты тестирования с помощью инструмента `coverage.py` (через плагин `pytest-cov`), научимся отличать строковое покрытие (*line coverage*) от покрытия ветвлений (*branch coverage*), исключим из замеров инфраструктурный шум и на примере реального отчета по проекту `TradePulse` выявим непротестированные ветки кода, закрыв их точечными тестами.

* **Что сделаем:** сконфигурируем секции `[tool.coverage.run]`, `[tool.coverage.report]` и `[tool.coverage.html]` в файле `pyproject.toml`, активируем измерение ветвлений (`branch = true`), запустим первый сбор метрик командой `just test-cov`, разберем причины недобора порога в 80% (невызванные методы `BaseDAO`, сценарий аварийного отката `UnitOfWork` и инициализация `setup_logging`), напишем целевые тесты для закрытия этих пробелов и повторно верифицируем покрытие.
* **Исходное состояние проекта:** в проекте реализованы модульные и интеграционные тесты (`tests/unit/test_schemas.py`, `tests/integration/test_health.py`, `tests/integration/api/v1/test_assets.py`), а в `Justfile` добавлен рецепт `test-cov` (по итогам подглавы 3.6).
* **Ветка в репозитории:** `chapter-03-coverage` (готовый результат для тех, кто читает главу изолированно).

> **Что почитать для углубления:**
> * Официальная документация `Coverage.py`: разделы *«Branch coverage measurement»*, *«Excluding code from coverage.py»* и *«Configuration reference»*.
> * Мартин Фаулер, *«TestCoverage»* (martinfowler.com) — почему 100% покрытие не гарантирует отсутствие багов, но низкое покрытие точно указывает на слепые зоны.
> * Брайан Оккен, *«Python Testing with pytest»* (Pragmatic Bookshelf, 2022) — глава об использовании плагина `pytest-cov` в локальной разработке и CI/CD.
> * Документация `pytest-cov`: раздел *«Reporting»* (`term-missing`, `html`, `xml`).

---

### Строковое покрытие против покрытия ветвлений (Branch Coverage)

Большинство новичков измеряют только **покрытие строк (Line Coverage)** — процент исполненных строк кода во время прогона тестов. Однако в финтех-системах строковое покрытие способно создавать опасную иллюзию безопасности.

Рассмотрим упрощенный фрагмент расчета торговой комиссии:

```python
def calculate_commission(amount: Decimal, is_vip: bool) -> Decimal:
    fee = amount * Decimal("0.005")
    if is_vip:
        fee = Decimal("0")
    return fee
```

Если написать всего один тест, передающий `is_vip=True`:
* Вызовутся все 4 строки функции — **Line Coverage покажет 100%**.
* Но ветка, когда условие `if is_vip:` ложно (`False`), не проверялась ни разу!

**Покрытие ветвлений (Branch Coverage)** отслеживает не только факт выполнения каждой строки, но и переходы по всем возможным исходам условных операторов (`if / elif / else`, `try / except`, циклов `for / while`). При одном тесте (`is_vip=True`) Branch Coverage покажет честные **83%** (5 из 6 переходов) и укажет на непроверенную ветку `if -> return`.

---

### Шаг 1. Конфигурация `coverage.py` в `pyproject.toml`

Чтобы не передавать десятки флагов в командной строке при каждом запуске, вынесем правила замера покрытия в `pyproject.toml`. Особое внимание уделим исключениям (`exclude_lines`): в Python есть конструкции, которые никогда не исполняются в рантайме (блоки `if TYPE_CHECKING:` для статического анализатора `mypy`, сигнатуры `@abstractmethod`, защитный блок `if __name__ == "__main__":`). Учитывать их в статистике бессмысленно.

Откройте `pyproject.toml` и добавьте три секции конфигурации `coverage`:

```toml
[tool.coverage.run]
# Измеряем покрытие только исходного кода нашего пакета
source = ["src/tradepulse"]
# Обязательно включаем анализ ветвлений (if/else, try/except)
branch = true
# Исключаем служебные файлы инициализации без логики
omit = [
    "src/tradepulse/__init__.py",
    "src/tradepulse/*/__init__.py",
]

[tool.coverage.report]
# Показывать номера конкретных непокрытых строк прямо в терминале
show_missing = true
# Показывать все файлы, чтобы видеть общую картину по модулям
skip_covered = false
# Точность округления процентов до двух знаков
precision = 2
# Минимальный порог покрытия: если упадет ниже 80%, pytest завершится с ошибкой
fail_under = 80.0
# Стандартные конструкции, которые не должны снижать метрику покрытия
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "if __name__ == .__main__.:",
    "@abstractmethod",
    "raise NotImplementedError",
    "\\.\\.\\.",
]

[tool.coverage.html]
# Каталог для генерации интерактивного HTML-отчета
directory = "htmlcov"
```

#### Убедитесь, что артефакты покрытия добавлены в `.gitignore`
При запуске замеров `coverage.py` создает бинарный файл базы данных `.coverage` и папку с HTML-отчетом `htmlcov/`. Убедитесь, что в корневом `.gitignore` присутствуют соответствующие строки:

```gitignore
.coverage
.coverage.*
htmlcov/
```

---

### Шаг 2. Первый замер покрытия и диагностика пробелов

Запустим полный цикл тестирования со сбором метрик покрытия через подготовленный ранее рецепт `Justfile`:

```bash
just test-cov
```

Все 14 тестов пройдут, однако `pytest-cov` завершится с ненулевым кодом возврата и выведет диагностическую таблицу:

```text
Name                                   Stmts   Miss Branch BrPart   Cover   Missing
-----------------------------------------------------------------------------------
src/tradepulse/api/dependencies.py        16      1      0      0  93.75%   17
src/tradepulse/api/v1/__init__.py          0      0      0      0 100.00%
src/tradepulse/api/v1/assets.py           17      0      4      0 100.00%
src/tradepulse/core/config.py             21      0      0      0 100.00%
src/tradepulse/core/database.py           16      3      0      0  81.25%   43-45
src/tradepulse/core/logger.py             18     11      4      0  31.82%   14-44
src/tradepulse/core/uow.py                33      1      8      3  90.24%   16, 68->exit, 74->exit, 79->exit
src/tradepulse/main.py                    32     15      0      0  53.12%   18-34, 50-53
src/tradepulse/models/asset.py            18      1      0      0  94.44%   45
src/tradepulse/repositories/asset.py      11      0      0      0 100.00%
src/tradepulse/repositories/base.py       33     14      0      0  57.58%   19, 23-25, 34-36, 44, 48-55, 59-63
src/tradepulse/schemas/asset.py           21      1      2      1  91.30%   21
-----------------------------------------------------------------------------------
TOTAL                                    236     54     18      4  76.38%
Coverage HTML written to dir htmlcov
FAIL Required test coverage of 80.0% not reached. Total coverage: 76.38%
```

#### О чем говорят колонки этого отчета:
* **`Stmts` / `Miss`:** общее количество исполняемых инструкций в файле и число ни разу не вызванных инструкций.
* **`Branch` / `BrPart`:** общее количество точек ветвления и число ветвлений, пройденных только в одну сторону (*Partially covered branches*).
* **`Missing`:** точные номера строк и переходов (например, `68->exit`), которые не были затронуты тестами.

#### Разбор найденных слепых зон:
1. **`src/tradepulse/repositories/base.py` — 57.58% (строки 19, 23–25, 34–36, 48–55, 59–63):** в текущих эндпоинтах используются только `add()` и `find_one_or_none()`. Методы обобщенного репозитория `get_by_id()`, `find_all()`, `update()` и `delete()` еще не подключены к REST API и остаются непроверенными.
2. **`src/tradepulse/core/logger.py` — 31.82% (строки 14–44):** функция `setup_logging()` вызывается внутри контекста `lifespan` в `main.py`. Поскольку `httpx.ASGITransport` не запускает `lifespan` автоматически, ветки конфигурации логгера для `dev`, `test` и `prod` ни разу не исполнялись.
3. **`src/tradepulse/core/uow.py` — 90.24%:** в тестах API мы проверяли бизнес-откат через `HTTPException` внутри контроллера, но не проверяли откат транзакции при внезапном необработанном исключении внутри блока `async with uow:`.

---

### Шаг 3. Визуальный инспектор `htmlcov`

Для наглядного просмотра непокрытых веток `coverage.py` сгенерировал интерактивный HTML-отчет в каталоге `htmlcov/`. Откройте его в браузере:

```bash
open htmlcov/index.html
```

*(На Linux используйте `xdg-open htmlcov/index.html`, в WSL — `explorer.exe htmlcov/index.html`).*

В отчете строки подсвечиваются тремя цветами:
* **Зеленый** — полностью протестированные инструкции;
* **Красный** — невызванные методы и ветки (например, `update` и `delete` в `base.py`);
* **Желтый** — частичные ветвления, сработавшие только в одном направлении.

---

### Шаг 4. Закрываем слепые зоны целевыми тестами

Напишем два компактных тестовых модуля, чтобы закрыть непроверенные методы `BaseDAO`, аварийный откат `UnitOfWork` и конфигурацию логгера `setup_logging`.

#### 1. Модульный тест конфигурации логгера (`tests/unit/test_logger.py`)
Создайте файл `tests/unit/test_logger.py`:

```bash
touch tests/unit/test_logger.py
```

Проверим инициализацию `structlog` для всех трех окружений (`dev`, `test`, `prod`):

```python
import pytest

from tradepulse.core.logger import EnvironmentType, setup_logging

pytestmark = pytest.mark.unit


@pytest.mark.parametrize("env", ["dev", "test", "prod"])
def test_setup_logging_environments(env: EnvironmentType) -> None:
    """Проверка конфигурации structlog для всех окружений (dev, test, prod)."""
    setup_logging(env=env)
```

#### 2. Интеграционные тесты `BaseDAO` и `UnitOfWork` (`tests/integration/test_uow_and_dao.py`)
Создайте файл `tests/integration/test_uow_and_dao.py`:

```bash
touch tests/integration/test_uow_and_dao.py
```

Проверим полный жизненный цикл CRUD-методов `BaseDAO` (`add`, `get_by_id`, `find_one_or_none`, `find_all`, `update`, `delete`) и автоматический откат транзакции при необработанном исключении:

```python
from decimal import Decimal

import pytest
from sqlalchemy.ext.asyncio import AsyncEngine, AsyncSession, async_sessionmaker

from tradepulse.core.uow import UnitOfWork

pytestmark = pytest.mark.integration


def _make_uow(test_engine: AsyncEngine) -> UnitOfWork:
    """Фабрика UnitOfWork, привязанная к тестовому движку."""
    session_factory = async_sessionmaker(
        bind=test_engine,
        class_=AsyncSession,
        expire_on_commit=False,
    )
    return UnitOfWork(session_factory=session_factory)


async def test_base_dao_crud_lifecycle(test_engine: AsyncEngine) -> None:
    """Проверка полного цикла CRUD в BaseDAO: add, get_by_id, find_one_or_none, find_all, update, delete."""
    uow = _make_uow(test_engine)

    # 1. Create (add)
    async with uow:
        created = await uow.assets.add(
            ticker="GOOGL",
            name="Alphabet Inc.",
            asset_type="stock",
            current_price=Decimal("175.2000"),
        )
        asset_id = created.id

    # 2. Read (get_by_id, find_one_or_none, find_all)
    async with uow:
        fetched = await uow.assets.get_by_id(asset_id)
        assert fetched is not None
        assert fetched.ticker == "GOOGL"

        found_one = await uow.assets.find_one_or_none(ticker="GOOGL")
        assert found_one is not None
        assert found_one.id == asset_id

        all_assets = await uow.assets.find_all(skip=0, limit=10)
        assert len(all_assets) == 1

    # 3. Update
    async with uow:
        updated = await uow.assets.update(
            asset_id,
            current_price=Decimal("180.5000"),
        )
        assert updated is not None
        assert updated.current_price == Decimal("180.5000")

    # 4. Delete
    async with uow:
        deleted = await uow.assets.delete(asset_id)
        assert deleted is True

        # Повторное удаление несуществующей записи возвращает False
        deleted_again = await uow.assets.delete(asset_id)
        assert deleted_again is False


async def test_uow_rollback_on_unhandled_exception(
    test_engine: AsyncEngine,
) -> None:
    """Необработанное исключение внутри блока async with uow откатывает транзакцию."""
    uow = _make_uow(test_engine)

    with pytest.raises(RuntimeError, match="Simulated failure"):
        async with uow:
            await uow.assets.add(
                ticker="AMZN",
                name="Amazon.com Inc.",
                asset_type="stock",
                current_price=Decimal("190.0000"),
            )
            # Имитируем внезапный сбой до выхода из контекста
            raise RuntimeError("Simulated failure")

    # Проверяем в новой сессии, что запись AMZN не попала в базу данных
    async with uow:
        asset = await uow.assets.get_by_ticker("AMZN")
        assert asset is None
```

---

### Шаг 5. Повторный замер и прохождение порога `fail_under`

Перезапустим сбор метрик покрытия:

```bash
just test-cov
```

Теперь все 19 тестов успешно проходят, а показатели покрытия уверенно преодолевают установленный барьер в **80.0%**:

```text
Name                                   Stmts   Miss Branch BrPart   Cover   Missing
-----------------------------------------------------------------------------------
src/tradepulse/api/dependencies.py        16      1      0      0  93.75%   17
src/tradepulse/api/v1/__init__.py          0      0      0      0 100.00%
src/tradepulse/api/v1/assets.py           17      0      4      0 100.00%
src/tradepulse/core/config.py             21      0      0      0 100.00%
src/tradepulse/core/database.py           16      3      0      0  81.25%   43-45
src/tradepulse/core/logger.py             18      0      4      0 100.00%
src/tradepulse/core/uow.py                33      1      8      3  90.24%   16, 68->exit, 74->exit, 79->exit
src/tradepulse/main.py                    32     15      0      0  53.12%   18-34, 50-53
src/tradepulse/models/asset.py            18      1      0      0  94.44%   45
src/tradepulse/repositories/asset.py      11      0      0      0 100.00%
src/tradepulse/repositories/base.py       33      1      0      0  96.97%   44
src/tradepulse/schemas/asset.py           21      1      2      1  91.30%   21
-----------------------------------------------------------------------------------
TOTAL                                    236     23     18      4  87.80%
Coverage HTML written to dir htmlcov
Required test coverage of 80.0% reached. Total coverage: 87.80%
============================== 19 passed in 0.89s ==============================
```

Покрытие `logger.py` выросло с **31.82%** до **100.00%**, `repositories/base.py` — с **57.58%** до **96.97%**, а общее покрытие ветвлений и инструкций проекта составило **87.80%**.

> **Грабли: Гонка за 100% покрытием ради самой цифры**  
> Начинающие команды иногда ставят `fail_under = 100.0`, пытаясь покрыть тестами каждую строчку проекта. На практике это приводит к написанию хрупких, искусственных тестов ради обхода системных проверок (например, блока `if __name__ == "__main__":` в `main.py` или генератора дефолтной сессии `get_db`, которую мы намеренно переопределяем в тестах).  
> В промышленной разработке оптимальным порогом для бэкенд-сервисов считается **80–85%** общего покрытия при **95–100%** покрытии критической бизнес-логики и финансовых расчетов. Для редких системных веток допустимо точечно использовать комментарий `# pragma: no cover`.

---

### Контрольная точка
К этому моменту подсистема оценки качества тестирования настроена:
1. В `pyproject.toml` сконфигурирован `coverage.py` с измерением ветвлений (`branch = true`), фильтрацией технического кода (`exclude_lines`) и автоматическим контролем минимального порога `fail_under = 80.0`.
2. С помощью отчета `term-missing` и HTML-инспектора выявлены и закрыты непротестированные методы `BaseDAO`, сценарий аварийного отката `UnitOfWork` и инициализация `setup_logging`.
3. Общее тестовое покрытие проекта `TradePulse` достигло **87.80%**.

Рабочий пример кода этого этапа доступен в ветке:  
https://github.com/macalistervadim/tradepulse/tree/chapter-03-coverage
