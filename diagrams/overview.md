# Обзорная схема архитектуры wb-api-js

## 🎯 Цель системы

Система для **мониторинга и автоматизации** работы с Wildberries API, специализирующаяся на отслеживании коэффициентов приёмки складов и управлении автобронированием слотов.

## 🏛️ Архитектурная схема

```mermaid
graph TB
    subgraph "Внешние системы"
        WB[Wildberries Supplies API]
        TG[Telegram Bot API]
    end

    subgraph "wb-api-js Core"
        API[WildberriesApi Class<br/>🔄 Ротация ключей<br/>💾 Кеширование<br/>📊 Статистика]

        SCHEDULER[SlotsScheduler<br/>⏰ Автосинхронизация<br/>🔄 Повторные попытки<br/>📈 Мониторинг]

        subgraph "Database Layer"
            DBS[SlotsService<br/>💾 CRUD операции<br/>📊 Аналитика<br/>🧹 Очистка данных]
            US[UsersService<br/>👥 Управление пользователями<br/>🔧 Профили<br/>🔔 Уведомления]
            SHS[SlotHashesService<br/>🔍 Отслеживание слотов<br/>📱 Уведомления]
        end

        subgraph "API Layer"
            REST[REST API Server<br/>🌐 HTTP Endpoints<br/>✅ Валидация<br/>📝 Документация]
        end

        subgraph "Worker Layer"
            WORKER[Notification Worker<br/>📨 Webhook уведомления<br/>🔄 Мониторинг<br/>⚙️ Фоновые задачи]
        end
    end

    subgraph "Data Storage"
        DB[(PostgreSQL<br/>📊 6 таблиц<br/>🔍 Индексы<br/>🔄 Транзакции)]
        CACHE[(Memory Cache<br/>⚡ Быстрое сравнение<br/>💾 In-memory Map<br/>📈 Статистика)]
    end

    WB --> API
    API --> CACHE
    API --> DB
    SCHEDULER --> API
    REST --> DBS
    REST --> US
    REST --> SHS
    WORKER --> SHS
    WORKER --> TG
    DBS --> DB
    US --> DB
    SHS --> DB
```

## 📊 Ключевые метрики

| Компонент | Метрика | Значение |
|-----------|---------|----------|
| **API Keys** | Количество | 2-4 ключа |
| **Rotation** | Интервал | 6.5 сек |
| **Cache** | Тип | In-memory Map |
| **Database** | Таблиц | 6 основных |
| **API** | Endpoints | 15+ |
| **Users** | Поддержка | Неограничено |
| **Slots** | Мониторинг | По хешам |

## 🔄 Основные потоки данных

### 1. Синхронизация коэффициентов
```
Wildberries API → WildberriesApi → Cache → Database → Response
```

### 2. Уведомления пользователей
```
Database → SlotHashesService → Worker → Telegram API → User
```

### 3. REST API запросы
```
HTTP Request → REST Server → Controller → Service → Database → Response
```

## 🗂️ Структура проекта

```
wb-api-js/
├── 📁 index.ts                 # Основные классы
│   ├── WildberriesApi         # API клиент
│   └── SlotsScheduler         # Планировщик
├── 📁 db/                     # База данных
│   ├── schema.ts             # Drizzle схема
│   ├── service.ts            # Бизнес-логика
│   └── migrate.ts            # Миграции
├── 📁 api/                    # REST API
│   ├── server.ts             # Elysia сервер
│   ├── controllers/          # Контроллеры
│   └── utils.ts              # Утилиты
├── 📁 worker/                 # Фоновые процессы
│   └── notify.ts             # Уведомления
└── 📁 diagrams/              # Документация
    ├── data-flow.md          # Потоки данных
    ├── components.md         # Компоненты
    ├── interactions.md       # Взаимодействия
    └── performance.md        # Оптимизации
```

## 🚀 Ключевые возможности

### 🔄 Ротация API ключей
- Автоматическое переключение между ключами
- Соблюдение rate limits Wildberries
- Балансировка нагрузки

### 💾 Интеллектуальное кеширование
- In-memory Map для быстрого доступа
- Сравнение изменений перед сохранением
- Автоматическая инвалидация

### 📱 REST API
- Полный CRUD для пользователей
- Управление профилями автобронирования
- Статистика и аналитика

### 🔔 Автоматические уведомления
- Webhook в Telegram Bot API
- Деактивация после успешного бронирования
- Группировка уведомлений

## 🗄️ Схема базы данных

```mermaid
erDiagram
    users ||--o{ user_auto_booking_profiles : "has"
    users ||--o{ user_shops : "owns"
    shops ||--o{ user_shops : "linked"
    shops ||--o{ user_auto_booking_profiles : "used_by"
    user_auto_booking_profiles ||--o{ user_slot_hashes : "generates"
    acceptance_coefficients ||--o{ user_slot_hashes : "tracked"
```

## ⚡ Оптимизации производительности

### Database
- ✅ Композитные индексы
- ✅ Пакетные операции
- ✅ Read replicas (план)

### Memory
- ✅ In-memory кеш
- ✅ Эффективное хеширование
- ✅ Минимизация GC

### API
- ✅ Rate limiting
- ✅ Connection pooling
- ✅ Async operations

## 🔍 Мониторинг

### Метрики
- HTTP запросы к Wildberries API
- Успешность запросов
- Время отклика
- Использование памяти
- Размер кеша

### Логи
- Все операции с БД
- Отправка уведомлений
- Ошибки и исключения
- Статистика синхронизации

## 🎯 Use Cases

### 1. Автобронирование слотов
```typescript
// Создание профиля
await api.setupUserSlotTracking('user123', {
    preferredBoxTypes: ['Коробка'],
    preferredWarehouses: [507],
    dateRangeStart: new Date(),
    dateRangeEnd: new Date() + 30 дней,
    maxCoefficient: 5
});

// Автоматический мониторинг
const scheduler = new SlotsScheduler(api);
scheduler.start();
```

### 2. Мониторинг складов
```typescript
// Получение статистики
const stats = await api.getWarehouseStatsFromDb();

// Дайджест доступных слотов
const digest = await api.getAvailableSlotsDigestForUser('user123');
```

### 3. REST API использование
```bash
# Регистрация пользователя
POST /users/register
{
  "telegramId": "123456789",
  "phoneNumber": "+7..."
}

# Создание профиля
POST /auto-booking/setup
{
  "shopId": 1,
  "preferredBoxTypes": ["Коробка"],
  "preferredWarehouses": [507],
  "maxCoefficient": 5
}
```

Эта архитектура обеспечивает надёжную, масштабируемую и производительную систему для работы с Wildberries API.
