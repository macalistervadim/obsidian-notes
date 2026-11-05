### О чем эта подглава
В этой части мы спроектируем обобщенный слой доступа к данным на базе паттерна Repository (Data Access Object), изолирующий предметную логику сервиса `TradePulse` от специфики генерации SQL-запросов и ORM-движка.

* **Что сделаем:** создадим первую доменную ORM-модель финансового актива (`Asset`), спроектируем базовый класс `BaseDAO` с использованием современного синтаксиса обобщенного программирования Python 3.12+ (PEP 695 type parameters), реализуем асинхронные CRUD-операции (поиск по ID, выборка списков, вставка, удаление) в синтаксисе SQLAlchemy 2.0 и создадим специализированный репозиторий `AssetRepository`.
* **Исходное состояние проекта:** в модуле `core/database.py` настроен асинхронный пул соединений `asyncpg` и фабрика `async_sessionmaker`, эндпоинт `/health` переведен на зависимость `DBSessionDep` через `Annotated` (по итогам подглавы 2.3).
* **Ветка в репозитории:** `chapter-02-base-dao` (готовый результат для тех, кто читает главу изолированно).

> **Что почитать для углубления:**
> * Мартин Фаулер, *«Шаблоны корпоративных приложений»* (Вильямс, 2018) — детальный разбор шаблона Repository.
> * Документация SQLAlchemy 2.0: разделы *«ORM Mapped Class Overview»* и *«Select Statements»*.
> * PEP 695 — Type Parameter Syntax (нативный синтаксис дженериков в Python 3.12+).
> * Тим Питерс, *«Программирование бэкенда на Python. Практическое руководство»* (БХВ, 2025) — проектирование слоя доступа к данным и изоляция транзакций.

---

### Архитектурный смысл паттерна Repository

Распространенный антипаттерн в проектах на FastAPI — прямой вызов методов ORM-сессии (`db.execute(select(...))`, `db.add(...)`) внутри функций-эндпоинтов. При таком подходе возникают критические проблемы:
1. **Протекание абстракций:** контроллеры API оказываются жестко привязаны к синтаксису конкретной ORM. Замена ORM или оптимизация низкоуровневых запросов требует переписывания транспортного слоя.
2. **Трудности модульного тестирования:** бизнес-логику сложно протестировать изолированно без поднятия реального экземпляра PostgreSQL.
3. **Дублирование типовых запросов:** код выборки по первичному ключу, пагинации и фильтрации копируется между десятками обработчиков.

**Паттерн Repository** создает абстракцию коллекции объектов, находящихся в оперативной памяти. Бизнес-слой оперирует методами `get_by_id()`, `find_all()`, `add()`, не задумываясь о том, как именно формируется SQL-запрос под капотом.

---

### Шаг 1. Первая доменная модель: финансовый актив (Asset)

Для проверки работы репозитория создадим базовую сущность инвестиционной платформы `TradePulse` — торгуемый актив (акция, облигация, фонд или валютная пара).

В SQLAlchemy 2.0 декларативные модели описываются через строго типизированные конструкции `Mapped[...]` и функцию `mapped_column()`.

Создайте файл `src/tradepulse/models/asset.py`:

```bash
touch src/tradepulse/models/asset.py
```

Откройте файл и опишите модель `Asset`:

```python
from datetime import datetime
from decimal import Decimal
from typing import Literal

from sqlalchemy import DateTime, Numeric, String, func
from sqlalchemy.orm import Mapped, mapped_column

from tradepulse.core.database import Base

AssetType = Literal["stock", "bond", "crypto", "currency"]


class Asset(Base):
    __tablename__ = "assets"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    ticker: Mapped[str] = mapped_column(
        String(16),
        unique=True,
        index=True,
        nullable=False,
    )
    name: Mapped[str] = mapped_column(String(128), nullable=False)
    asset_type: Mapped[str] = mapped_column(String(32), nullable=False)

    # В финтех-системах стоимость фиксируется строго через Decimal/Numeric, а не Float
    current_price: Mapped[Decimal] = mapped_column(
        Numeric(precision=18, scale=4),
        nullable=False,
    )

    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False,
    )

    def __repr__(self) -> str:
        # Внутри f-строки с двойными кавычками используем одинарные кавычки для литералов
        return f"<Asset price="{self.current_price}" ticker="{self.ticker}">"
```

Зарегистрируйте экспорт модели в `src/tradepulse/models/__init__.py`:

```python
from tradepulse.models.asset import Asset

__all__ = ["Asset"]
```

---

### Шаг 2. Проектирование BaseDAO и синтаксис PEP 695

Исторически дженерики в Python требовали импорта `TypeVar` и наследования от `Generic[T]`:
```python
# Устаревший подход (до Python 3.12)
from typing import Generic, TypeVar

ModelType = TypeVar("ModelType", bound=Base)


class BaseDAO(Generic[ModelType]): ...
```

Начиная с Python 3.12 (спецификация **PEP 695**), язык поддерживает лаконичный синтаксис параметров типов (*type parameters*). Правило `UP046` в составе `ruff` помечает использование `Generic[...]` устаревшим. Мы описываем ограничение типа напрямую в сигнатуре класса: `class BaseDAO[ModelType: Base]:`.

Создайте файл `src/tradepulse/repositories/base.py`:

```bash
touch src/tradepulse/repositories/base.py
```

Откройте файл и реализуйте абстракцию `BaseDAO`:

```python
from collections.abc import Sequence
from typing import Any

from sqlalchemy import delete, select, update
from sqlalchemy.ext.asyncio import AsyncSession

from tradepulse.core.database import Base


class BaseDAO[ModelType: Base]:
    """Базовый класс слоя доступа к данным (Data Access Object / Repository)."""

    def __init__(self, model: type[ModelType], session: AsyncSession) -> None:
        self.model = model
        self.session = session

    async def get_by_id(self, obj_id: Any) -> ModelType | None:
        """Получение одной записи по первичному ключу."""
        return await self.session.get(self.model, obj_id)

    async def find_one_or_none(self, **filter_by: Any) -> ModelType | None:
        """Поиск единственной записи по заданным критериям фильтрации."""
        query = select(self.model).filter_by(**filter_by)
        result = await self.session.execute(query)
        return result.scalar_one_or_none()

    async def find_all(
        self,
        skip: int = 0,
        limit: int = 100,
        **filter_by: Any,
    ) -> Sequence[ModelType]:
        """Выборка списка сущностей с поддержкой пагинации и фильтрации."""
        query = select(self.model).filter_by(**filter_by).offset(skip).limit(limit)
        result = await self.session.execute(query)
        return result.scalars().all()

    async def add(self, **data: Any) -> ModelType:
        """Создание нового объекта в рамках текущей сессии."""
        instance = self.model(**data)
        self.session.add(instance)
        await self.session.flush()
        await self.session.refresh(instance)
        return instance

    async def update(self, obj_id: Any, **data: Any) -> ModelType | None:
        """Атомарное обновление полей записи."""
        query = (
            update(self.model)
            .where(self.model.id == obj_id)  # type: ignore[attr-defined]
            .values(**data)
            .returning(self.model)
        )
        result = await self.session.execute(query)
        return result.scalar_one_or_none()

    async def delete(self, obj_id: Any) -> bool:
        """Удаление записи по первичному ключу."""
        query = (
            delete(self.model)
            .where(self.model.id == obj_id)  # type: ignore[attr-defined]
        )
        result = await self.session.execute(query)
        return bool(result.rowcount and result.rowcount > 0)
```

---

### Архитектурные особенности реализации BaseDAO

1. **Использование `flush()` вместо `commit()`:**  
   Методы `add()` и `update()` вызывают `await self.session.flush()`, но **не вызывают `commit()`**. Репозиторий отвечает исключительно за генерацию SQL-запросов и отправку их в транзакционный буфер, но не управляет границами транзакции. За фиксацию (`commit`) или откат (`rollback`) отвечает прикладной сервисный слой или Unit of Work.
2. **Безопасная пагинация (`offset / limit`):**  
   Метод `find_all()` по умолчанию ограничивает выборку (`limit=100`), предотвращая аварийное исчерпание памяти при случайном запросе таблицы из миллионов котировок.
3. **Строгая статическая типизация:**  
   Благодаря конструкции `class BaseDAO[ModelType: Base]` статический анализатор `mypy` точно определяет тип возвращаемого объекта. Вызов `repo.get_by_id(1)` возвращает `Asset | None`, обеспечивая полноценное автодополнение атрибутов модели в IDE.

---

### Шаг 3. Реализация доменного репозитория AssetRepository

Если для конкретной сущности требуются специализированные выборки (например, поиск актива по биржевому тикеру с игнорированием регистра), мы создаем дочерний класс от `BaseDAO` и расширяем его.

Создайте файл `src/tradepulse/repositories/asset.py`:

```bash
touch src/tradepulse/repositories/asset.py
```

Откройте файл и реализуйте репозиторий:

```python
from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncSession

from tradepulse.models.asset import Asset
from tradepulse.repositories.base import BaseDAO


class AssetRepository(BaseDAO[Asset]):
    """Специализированный репозиторий для финансовых активов."""

    def __init__(self, session: AsyncSession) -> None:
        super().__init__(model=Asset, session=session)

    async def get_by_ticker(self, ticker: str) -> Asset | None:
        """Поиск актива по биржевому тикеру без учета регистра символов."""
        query = select(self.model).where(
            func.upper(self.model.ticker) == ticker.strip().upper()
        )
        result = await self.session.execute(query)
        return result.scalar_one_or_none()
```

Зарегистрируйте экспорт в `src/tradepulse/repositories/__init__.py`:

```python
from tradepulse.repositories.asset import AssetRepository
from tradepulse.repositories.base import BaseDAO

__all__ = ["AssetRepository", "BaseDAO"]
```

---

### Шаг 4. Подключение репозитория через FastAPI Dependencies

Свяжем экземпляр репозитория с контекстом входящего HTTP-запроса через механизм `typing.Annotated`.

Создайте модуль провайдеров зависимостей `src/tradepulse/api/dependencies.py`:

```bash
touch src/tradepulse/api/dependencies.py
```

Откройте файл и добавьте фабрику репозитория:

```python
from typing import Annotated

from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

from tradepulse.core.database import get_db_session
from tradepulse.repositories.asset import AssetRepository

# Зависимость базовой асинхронной сессии БД
SessionDep = Annotated[AsyncSession, Depends(get_db_session)]


def get_asset_repository(session: SessionDep) -> AssetRepository:
    """Провайдер экземпляра AssetRepository с текущей сессией запроса."""
    return AssetRepository(session=session)


# Готовый типизированный псевдоним зависимости для использования в роутерах
AssetRepoDep = Annotated[AssetRepository, Depends(get_asset_repository)]
```

---

### Шаг 5. Верификация типизации и чистоты кода

Запустим проверку качества кодовой базы:

```bash
just check
```

Вывод терминала:
```text
uv run ruff check .
All checks passed!
uv run mypy src
Success: no issues found in 11 source files
```

> **Грабли: Ошибка mypy [attr-defined] на `self.model.id`**  
> При написании обобщенного класса `BaseDAO[ModelType: Base]` статический анализатор `mypy` знает только то, что `ModelType` является наследником `Base`. Он не может гарантировать, что у каждой будущей таблицы поле первичного ключа называется строго `id`.  
> В методах `update()` и `delete()` строка `.where(self.model.id == obj_id)` снабжается комментарием `# type: ignore[attr-defined]` для подавления ложного предупреждения без потери строгости типизации внешнего API.

---

### Контрольная точка
К этому моменту спроектирован независимый слой доступа к данным:
1. Создана ORM-модель финансового актива `Asset` с финансово-точной типизацией стоимости (`Numeric`).
2. Разработан базовый класс `BaseDAO` с нативным синтаксисом параметров типов PEP 695 (`class BaseDAO[ModelType: Base]:`).
3. Реализованы асинхронные методы `get_by_id`, `find_one_or_none`, `find_all`, `add`, `update`, `delete`.
4. Создан доменный репозиторий `AssetRepository` с выборкой по тикеру и зарегистрирован провайдер зависимости `AssetRepoDep`.

Рабочий пример кода этого этапа доступен в ветке:  
https://github.com/macalistervadim/tradepulse/tree/chapter-02-base-dao