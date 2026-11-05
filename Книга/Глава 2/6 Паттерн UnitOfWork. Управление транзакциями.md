### О чем эта подглава
В этой части мы завершим проектирование надежного слоя персистентности сервиса `TradePulse`, связав изолированные репозитории в единый транзакционный контур с помощью паттерна **Unit of Work** (Единица работы).

* **Что сделаем:** разберем проблему несогласованности транзакций при одновременной работе нескольких репозиториев, спроектируем интерфейс `IUnitOfWork` и его конкретную асинхронную реализацию `UnitOfWork` на основе асинхронного контекст-менеджера (`async with`), гарантируем автоматический откат (`rollback`) при любых необработанных исключениях и интегрируем UoW в механизм Dependency Injection FastAPI.
* **Исходное состояние проекта:** в проекте определена модель `Asset`, базовый репозиторий `BaseDAO`, доменный репозиторий `AssetRepository`, а схема базы синхронизирована миграциями Alembic (по итогам подглавы 2.5).
* **Ветка в репозитории:** `chapter-02-unit-of-work` (готовый результат для тех, кто читает главу изолированно).

> **Что почитать для углубления:**
> * Мартин Фаулер, *«Шаблоны корпоративных приложений»* (Вильямс, 2018) — раздел *«Unit of Work»*.
> * Гарри Персиваль, Боб Грегори, *«Паттерны разработки сложных программных систем на Python»* (O'Reilly / O'Reilly Media, 2021) — глава о разделении репозиториев и контекста транзакций Unit of Work.
> * Документация SQLAlchemy 2.0: разделы *«Session Basics: Managing Transactions»* и *«Framing out a begin() block»*.
> * Тим Питерс, *«Программирование бэкенда на Python. Практическое руководство»* (БХВ, 2025) — проектирование атомарных операций в финансовом бэкенде.

---

### Архитектурная проблема: почему репозитории не должны управлять транзакцией

В подглаве 2.4 мы сознательно запретили вызывать метод `session.commit()` внутри `BaseDAO`. Рассмотрим сценарий проведения торговой операции на бирже, чтобы понять, к какой катастрофе приводит вызов `commit()` внутри отдельного репозитория:

1. Пользователь покупает акцию. Сервису необходимо:
   * Списать деньги с торгового счета пользователя (`account_repository.update(...)`);
   * Добавить запись об открытой позиции портфеля (`portfolio_repository.add(...)`);
   * Зафиксировать ордер в журнале аудита (`order_repository.add(...)`).
2. Если каждый репозиторий делает собственный `await session.commit()`, то в случае сбоя сети или базы данных на шаге 2 (портфель) баланс со счета уже будет списан безвозвратно.
3. Происходит нарушение свойства **атомарности (Atomicity)** стандарта ACID: бизнес-операция зафиксировалась частично, финансовый баланс системы рассинхронизирован.

С другой стороны, передавать «сырой» объект `AsyncSession` в сервисный слой бизнес-логики означает нарушить границы слоев: бизнес-логика окажется привязана к конкретной библиотеке SQLAlchemy.

**Паттерн Unit of Work** решает эту дилемму:
* Он инкапсулирует в себе жизненный цикл единой сессии базы данных.
* Предоставляет доступ ко всем необходимым доменным репозиториям (`uow.assets`, `uow.accounts`), гарантируя, что все они разделяют **одно и то же соединение и транзакцию**.
* Управляет фиксацией (`commit`) и откатом (`rollback`) на уровне всей бизнес-операции через асинхронный контекстный менеджер.

---

### Шаг 1. Проектирование абстрактного интерфейса IUnitOfWork

Следуя принципам инверсии зависимостей (Dependency Inversion Principle), сервисный слой должен зависеть от интерфейса единицы работы, а не от низкоуровневой реализации SQLAlchemy. Это позволит подменять хранилище фейковыми коллекциями в unit-тестах без базы данных.

Создайте файл `src/tradepulse/core/uow.py`:

```bash
touch src/tradepulse/core/uow.py
```

Откройте файл и определите абстрактный интерфейс `IUnitOfWork` и фабрику сессий:

```python
from abc import ABC, abstractmethod
from types import TracebackType

from tradepulse.repositories.asset import AssetRepository


class IUnitOfWork(ABC):
    """Абстрактный интерфейс паттерна Unit of Work."""

    assets: AssetRepository

    async def __aenter__(self) -> "IUnitOfWork":
        return self

    async def __aexit__(
        self,
        exc_type: type[BaseException] | None,
        exc_val: BaseException | None,
        exc_tb: TracebackType | None,
    ) -> None:
        if exc_type is not None:
            await self.rollback()
        else:
            await self.commit()

    @abstractmethod
    async def commit(self) -> None:
        """Фиксация изменений текущей транзакции."""
        raise NotImplementedError

    @abstractmethod
    async def rollback(self) -> None:
        """Откат всех незафиксированных изменений текущей транзакции."""
        raise NotImplementedError
```

---

### Шаг 2. Реализация UnitOfWork на базе SQLAlchemy 2.0

В том же файле `src/tradepulse/core/uow.py` реализуем конкретный класс `UnitOfWork`, работающий с фабрикой `async_sessionmaker`:

```python
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker

from tradepulse.core.database import async_session_maker
from tradepulse.repositories.asset import AssetRepository


class UnitOfWork(IUnitOfWork):
    """Асинхронная реализация Unit of Work на базе SQLAlchemy AsyncSession."""

    def __init__(
        self,
        session_factory: async_sessionmaker[AsyncSession] = async_session_maker,
    ) -> None:
        self._session_factory = session_factory
        self._session: AsyncSession | None = None

    async def __aenter__(self) -> "UnitOfWork":
        # 1. Открываем изолированную сессию при входе в контекст
        self._session = self._session_factory()

        # 2. Инициализируем репозитории с одной общей сессией
        self.assets = AssetRepository(session=self._session)
        return self

    async def __aexit__(
        self,
        exc_type: type[BaseException] | None,
        exc_val: BaseException | None,
        exc_tb: TracebackType | None,
    ) -> None:
        # Гарантируем закрытие сессии и возврат сокета в пул при любом исходе
        try:
            await super().__aexit__(exc_type, exc_val, exc_tb)
        finally:
            if self._session is not None:
                await self._session.close()
                self._session = None

    async def commit(self) -> None:
        """Явная фиксация изменений транзакции."""
        if self._session is not None:
            await self._session.commit()

    async def rollback(self) -> None:
        """Откат незафиксированных изменений транзакции."""
        if self._session is not None:
            await self._session.rollback()
```

---

### Архитектурный разбор механизма безопасности транзакций

1. **Автоматический откат при падении:**  
   Если внутри блока `async with uow:` возбуждается любое исключение (ошибка валидации бизнес-правил, сбой сети, ошибка типа `ZeroDivisionError`), управление передается в метод `__aexit__` с заполненным аргументом `exc_type`. Метод автоматически выполняет `await self.rollback()`, гарантируя, что база данных не останется в промежуточном состоянии.
2. **Гарантированное освобождение ресурсов (`finally: close()`):**  
   Даже если во время отката (`rollback`) произойдет разрыв соединения, блок `finally` принудительно закроет объект `AsyncSession`, возвращая сетевой коннект в общий пул соединений `AsyncEngine` и исключая исчерпание пула.
3. **Единый Identity Map:**  
   Поскольку все репозитории внутри одного `UnitOfWork` делят одну сессию `_session`, SQLAlchemy использует общий кэш первого уровня (*Identity Map*). Если вы запросите один и тот же актив через два разных метода в рамках одного запроса, SQLAlchemy не будет делать повторный запрос в PostgreSQL, а вернет уже существующий в памяти Python объект.

---

### Шаг 3. Интеграция Unit of Work в FastAPI Dependencies

Заменим прямую зависимость от репозиториев на чистую инъекцию `UnitOfWork`.

Откройте файл `src/tradepulse/api/dependencies.py` и обновите его:

```python
from collections.abc import AsyncGenerator
from typing import Annotated

from fastapi import Depends

from tradepulse.core.uow import IUnitOfWork, UnitOfWork


async def get_uow() -> AsyncGenerator[IUnitOfWork, None]:
    """Генератор единицы работы (Unit of Work) на время обработки запроса."""
    uow = UnitOfWork()
    async with uow:
        yield uow


# Типизированный псевдоним зависимости для чистой инъекции в контроллеры и сервисы
UOWDep = Annotated[IUnitOfWork, Depends(get_uow)]
```

Обратите внимание: зависимость `get_uow` оборачивает выдачу объекта в контекстный менеджер `async with uow:`. Это означает, что если эндпоинт завершился успешно (HTTP 200/201), транзакция автоматически зафиксируется (`commit`), а если упал с ошибкой (например, `HTTPException`) — автоматически откатится (`rollback`).

---

### Шаг 4. Практический пример: атомарный эндпоинт создания актива

Продемонстрируем работу `UnitOfWork` на практике. Создадим контроллер для регистрации новых активов.

Сначала опишем DTO-схему в `src/tradepulse/schemas/asset.py`:

```bash
touch src/tradepulse/schemas/asset.py
```

Откройте созданный файл:

```python
from datetime import datetime
from decimal import Decimal
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field

AssetType = Literal["stock", "bond", "crypto", "currency"]


class AssetCreate(BaseModel):
    ticker: str = Field(..., min_length=1, max_length=16, examples=["AAPL"])
    name: str = Field(..., min_length=1, max_length=128, examples=["Apple Inc."])
    asset_type: AssetType = Field(..., examples=["stock"])
    current_price: Decimal = Field(..., gt=0, examples=[ Decimal("225.5000") ])


class AssetResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    ticker: str
    name: str
    asset_type: str
    current_price: Decimal
    created_at: datetime
```

Экспортируйте схемы в `src/tradepulse/schemas/__init__.py`:

```python
from tradepulse.schemas.asset import AssetCreate, AssetResponse

__all__ = ["AssetCreate", "AssetResponse"]
```

Теперь создадим роутер активов в `src/tradepulse/api/v1/assets.py`:

```bash
touch src/tradepulse/api/v1/assets.py
```

Откройте файл и реализуйте обработчики с инъекцией `UOWDep`:

```python
from fastapi import APIRouter, HTTPException, status

from tradepulse.api.dependencies import UOWDep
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
) -> AssetResponse:
    # 1. Проверяем бизнес-правило уникальности тикера
    existing_asset = await uow.assets.get_by_ticker(payload.ticker)
    if existing_asset:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail=f"Актив с тикером '{payload.ticker}' уже зарегистрирован в системе",
        )

    # 2. Создаем сущность через репозиторий в рамках транзакции UoW
    asset = await uow.assets.add(
        ticker=payload.ticker.upper(),
        name=payload.name,
        asset_type=payload.asset_type,
        current_price=payload.current_price,
    )

    # Фиксация произойдет автоматически при успешном выходе из генератора зависимости get_uow
    return AssetResponse.model_validate(asset)


@router.get(
    "/{ticker}",
    response_model=AssetResponse,
    summary="Получение актива по тикеру",
)
async def get_asset(
    ticker: str,
    uow: UOWDep,
) -> AssetResponse:
    asset = await uow.assets.get_by_ticker(ticker)
    if not asset:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Актив с тикером '{ticker}' не найден",
        )
    return AssetResponse.model_validate(asset)
```

Подключите роутер в `src/tradepulse/main.py`:

```python
from tradepulse.api.v1.assets import router as assets_router

# ... после объявления app = FastAPI(...)
app.include_router(assets_router, prefix="/api/v1")
```

---

### Шаг 5. Практическая проверка транзакционной целостности

Запустим сервер разработки:

```bash
just run
```

#### 1. Успешное создание актива
Отправим POST-запрос на создание акции компании Apple:

```bash
curl -i -X POST http://127.0.0.1:8000/api/v1/assets \
  -H "Content-Type: application/json" \
  -d '{"ticker": "AAPL", "name": "Apple Inc.", "asset_type": "stock", "current_price": 225.50}'
```

Ответ сервера (`201 Created`):
```json
{
  "id": 1,
  "ticker": "AAPL",
  "name": "Apple Inc.",
  "asset_type": "stock",
  "current_price": "225.5000",
  "created_at": "2026-10-28T15:30:00.123456Z"
}
```

Транзакция успешно зафиксирована в базе данных PostgreSQL.

#### 2. Проверка отката транзакции при конфликте
Повторим точно такой же запрос:

```bash
curl -i -X POST http://127.0.0.1:8000/api/v1/assets \
  -H "Content-Type: application/json" \
  -d '{"ticker": "AAPL", "name": "Apple Inc.", "asset_type": "stock", "current_price": 225.50}'
```

Ответ сервера (`409 Conflict`):
```json
{
  "detail": "Актив с тикером 'AAPL' уже зарегистрирован в системе"
}
```

Благодаря `HTTPException` выполнение функции прервалось, контекстный менеджер выполнил `rollback()`, и дублирующая запись не нарушила целостность уникального индекса.

---

### Шаг 6. Валидация через Quality Gate

Запустим линтер и строгую проверку типов:

```bash
just fix
just check
```

Вывод:
```text
uv run ruff check .
All checks passed!
uv run mypy src
Success: no issues found in 14 source files
```

> **Грабли: Ошибка сессии "PendingRollbackError"**  
> Если внутри блока `async with uow:` происходит ошибка уровня базы данных (например, прямое нарушение уникальности `IntegrityError`), сессия SQLAlchemy переходит в состояние *flushed / broken*.  
> Любая попытка выполнить новый запрос в этой же сессии без предварительного `await session.rollback()` вызовет исключение `PendingRollbackError`. Контекст-менеджер нашего `UnitOfWork` полностью предотвращает эту проблему, автоматически вызывая `rollback()` в блоке `__aexit__` при любом исключении.

---

### Контрольная точка
К этому моменту спроектирован завершенный транзакционный контур:
1. Создан интерфейс `IUnitOfWork` и его асинхронная реализация `UnitOfWork`.
2. Репозитории изолированы от прямого управления транзакцией (`commit`/`rollback`).
3. Механизм Dependency Injection FastAPI адаптирован под транзакционный контекст с гарантированным освобождением ресурсов.
4. Реализован и протестирован первый прикладной REST-эндпоинт регистрации торговых активов.

Рабочий пример кода этого этапа доступен в ветке:  
https://github.com/macalistervadim/tradepulse/tree/chapter-02-unit-of-work