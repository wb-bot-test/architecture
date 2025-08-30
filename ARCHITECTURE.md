# Архитектура проекта wb-api-js

## Обзор проекта

**wb-api-js** - это система для мониторинга и автоматизации работы с API Wildberries, специализирующаяся на отслеживании коэффициентов приёмки складов и управлении автобронированием слотов.

## Основные компоненты

### 🏗️ Архитектурная диаграмма

```mermaid
graph TB
    subgraph "Внешние системы"
        WB[Wildberries API]
        TG[Telegram Bot API]
    end

    subgraph "Приложение wb-api-js"
        API[REST API Server]
        SCHEDULER[SlotsScheduler]
        WORKER[Notification Worker]
        DB[(PostgreSQL Database)]
    end

    subgraph "Основные модули"
        WBA[WildberriesApi Class]
        DBS[SlotsService]
        US[UsersService]
        SHS[SlotHashesService]
    end

    WB --> WBA
    WBA --> DB
    SCHEDULER --> WBA
    WORKER --> TG
    WORKER --> DB
    API --> DBS
    API --> US
    API --> SHS
    WBA --> DBS
    DBS --> DB
    US --> DB
    SHS --> DB
```

### 📊 Компоненты системы

#### 1. **WildberriesApi** (`index.ts`)
Основной класс для взаимодействия с Wildberries API.

**Ключевые возможности:**
- Ротация API ключей для обхода ограничений
- Управление коэффициентами приёмки складов
- Кеширование данных в памяти
- Автоматическое сохранение в БД

```typescript
class WildberriesApi {
    // Ротация ключей
    private getCurrentApiKey(): string

    // Основные методы API
    async getAcceptanceCoefficients()
    async getAcceptanceOptions()
    async getWarehouses()

    // Работа с БД
    async getCoefficientsFromDb()
    async syncCoefficientsWithDb()

    // Кеш
    private updateCache()
    private getChangedRecords()
}
```

#### 2. **SlotsScheduler** (`index.ts`)
Планировщик для автоматической синхронизации данных.

```typescript
class SlotsScheduler {
    // Управление синхронизацией
    start(): void
    stop(): void

    // Обработка ошибок
    private executeSyncWithRetry()
}
```

#### 3. **База данных** (`db/`)

##### Схема данных
```mermaid
erDiagram
    acceptance_coefficients {
        serial id PK
        text hash_id
        timestamp date
        numeric coefficient
        integer warehouse_id
        text warehouse_name
        boolean allow_unload
        text box_type_name
        integer box_type_id
        jsonb storage_coef
        jsonb delivery_coef
        boolean is_sorting_center
        timestamp created_at
        timestamp updated_at
    }

    users {
        serial id PK
        text telegram_id UK
        text phone_number
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    user_auto_booking_profiles {
        serial id PK
        integer user_id FK
        integer shop_id FK
        text name
        text draft_url
        jsonb preferred_box_types
        jsonb preferred_warehouses
        timestamp date_range_start
        timestamp date_range_end
        numeric max_coefficient
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    user_slot_hashes {
        serial id PK
        integer user_id FK
        integer profile_id FK
        text coefficient_hash_id
        boolean is_monitored
        timestamp created_at
    }

    shops {
        serial id PK
        text name UK
        boolean is_fake
        timestamp created_at
        timestamp updated_at
    }

    user_shops {
        serial id PK
        integer user_id FK
        integer shop_id FK
        boolean is_owner
        timestamp created_at
    }

    acceptance_coefficients ||--o{ user_slot_hashes : "tracked by"
    users ||--o{ user_auto_booking_profiles : "has"
    users ||--o{ user_shops : "owns"
    shops ||--o{ user_auto_booking_profiles : "used by"
    shops ||--o{ user_shops : "linked to"
    user_auto_booking_profiles ||--o{ user_slot_hashes : "generates"
```

##### Сервисы базы данных

**SlotsService** - управление коэффициентами приёмки:
```typescript
class SlotsService {
    // CRUD операции
    async saveCoefficients()
    async getCoefficientsForWarehouses()

    // Аналитика
    async getWarehouseCoefficientLifetimes()
    async getAvailableSlotsDigestForUser()

    // Очистка данных
    async cleanupOldRecords()
}
```

**UsersService** - управление пользователями:
```typescript
class UsersService {
    // Управление пользователями
    async createUser()
    async getUserByTelegramId()

    // Профили автобронирования
    async createAutoBookingProfile()
    async listAutoBookingProfiles()
    async deactivateAutoBookingProfile()

    // Настройки уведомлений
    async setupUserNotificationTracking()
}
```

**SlotHashesService** - управление отслеживанием слотов:
```typescript
class SlotHashesService {
    // Отслеживание слотов
    async getUserTrackedSlots()
    async checkNewSlotsForUsers()

    // Управление мониторингом
    async deactivateMonitoringForUserBySlots()
}
```

#### 4. **REST API** (`api/`)

##### Структура API

```mermaid
graph LR
    subgraph "API Endpoints"
        U["/users"] --> UR["GET /users/:telegramId"]
        U --> UC["POST /users/register"]
        U --> UU["PUT /users/:telegramId"]

        AB["/auto-booking"] --> ABS["POST /auto-booking/setup"]
        AB --> ABL["GET /auto-booking/profiles"]
        AB --> ABD["DELETE /auto-booking/profiles/:id"]

        N["/notifications"] --> NS["POST /notifications/setup"]
        N --> NL["GET /notifications/profiles"]
        N --> ND["DELETE /notifications/profiles/:id"]

        S["/slots"] --> ST["GET /slots/tracked"]
        S --> SD["GET /slots/digest"]

        W["/warehouses"] --> WL["GET /warehouses"]
        W --> WS["GET /warehouses/stats"]

        R["/reference"] --> RB["GET /reference/box-types"]
    end
```

##### Контроллеры

- **users.ts** - управление пользователями и профилями
- **warehouses.ts** - статистика складов
- **reference.ts** - справочники (типы упаковок)
- **shops.ts** - управление магазинами

#### 5. **Worker для уведомлений** (`worker/`)

```mermaid
flowchart TD
    A["Запуск воркера"] --> B["Получение API ключей"]
    B --> C["Запрос свежих коэффициентов"]
    C --> D["Проверка новых слотов"]
    D --> E{"Есть новые слоты?"}

    E -->|Да| F["Отправка уведомлений"]
    E -->|Нет| G["Ожидание"]

    F --> H["Деактивация мониторинга"]
    H --> G

    G --> I["Повтор через интервал"]
    I --> C
```

## 🔄 Поток данных

### Основной поток синхронизации

```mermaid
sequenceDiagram
    participant WB as Wildberries API
    participant API as WildberriesApi
    participant Cache as Memory Cache
    participant DB as PostgreSQL
    participant SCH as SlotsScheduler
    participant WORKER as Notification Worker
    participant TG as Telegram

    SCH->>API: getAcceptanceCoefficients()
    API->>WB: HTTP Request
    WB-->>API: Response with coefficients
    API->>API: getChangedRecords()
    API->>Cache: updateCache()
    API->>DB: saveCoefficients()
    API-->>SCH: Return coefficients

    WORKER->>DB: checkNewSlotsForUsers()
    DB-->>WORKER: New slots for users
    WORKER->>TG: sendUserWebhook()
    WORKER->>DB: deactivateMonitoringForUserBySlots()
```

### Процесс автобронирования

```mermaid
flowchart TD
    A["Пользователь"] --> B["Создание профиля"]
    B --> C["Генерация хешей слотов"]
    C --> D["Сохранение в user_slot_hashes"]
    D --> E["Мониторинг слотов"]

    E --> F{"Найден подходящий слот?"}
    F -->|Да| G["Отправка уведомления"]
    F -->|Нет| H["Продолжение мониторинга"]

    G --> I["Деактивация профиля"]
    I --> J["Завершение автобронирования"]
```

## 🗂️ Структура проекта

```
wb-api-js/
├── index.ts                    # Основной класс WildberriesApi и SlotsScheduler
├── db/
│   ├── index.ts               # Подключение к БД
│   ├── schema.ts              # Схема БД и типы
│   ├── service.ts             # Сервисы для работы с данными
│   ├── migrate.ts             # Миграции БД
│   ├── dateInterval.ts        # Утилиты для работы с датами
│   └── migrations/            # SQL файлы миграций
├── api/
│   ├── server.ts              # REST API сервер
│   ├── controllers/           # Контроллеры API
│   │   ├── users.ts          # Управление пользователями
│   │   ├── warehouses.ts     # Статистика складов
│   │   ├── reference.ts      # Справочники
│   │   └── shops.ts          # Управление магазинами
│   ├── types.ts               # Типы для API
│   ├── utils.ts               # Утилиты API
│   └── examples.ts            # Примеры использования
├── worker/
│   └── notify.ts              # Worker для уведомлений
├── types.ts                   # Общие типы
├── config.example.ts          # Пример конфигурации
├── demo-sync.ts               # Демо синхронизации
└── test-*.ts                  # Файлы тестирования
```

## 🔧 Технологии

- **Язык**: TypeScript
- **База данных**: PostgreSQL с Drizzle ORM
- **API**: REST API с Elysia.js
- **Кеширование**: In-memory Map для быстрого сравнения
- **Уведомления**: Webhook в Telegram Bot API
- **Миграции**: Drizzle Kit

## 🚀 Ключевые особенности

### 1. **Ротация API ключей**
```typescript
// Автоматическая ротация для обхода ограничений Wildberries
private getCurrentApiKey(): string {
    if (this.apiKeys.length > 1 && (now - this.lastRequestTime) >= this.rotationInterval) {
        this.currentKeyIndex = (this.currentKeyIndex + 1) % this.apiKeys.length;
    }
    return this.apiKeys[this.currentKeyIndex]!;
}
```

### 2. **Интеллектуальное кеширование**
- Хранение последних записей в памяти
- Сравнение с существующими данными перед сохранением
- Автоматическое обновление кеша

### 3. **Хеширование для отслеживания**
```typescript
// Генерация уникальных хешей для слотов
generateHashId(date: Date, warehouseID: number, boxTypeName: string): string
generateCoefficientHashId(baseHashId: string, coefficient: number): string
```

### 4. **Профили автобронирования**
- Поддержка множественных профилей на пользователя
- Фильтрация по типам упаковок, складам и коэффициентам
- Автоматическая деактивация после успешного бронирования

### 5. **REST API**
- Полный CRUD для пользователей и профилей
- Статистика и аналитика по складам
- Digest для быстрого получения актуальных слотов

## 📈 Мониторинг и метрики

### Статистика API
```typescript
interface SyncStats {
    totalRequests: number;
    successfulRequests: number;
    failedRequests: number;
    lastSyncTime: Date;
    currentKeyIndex: number;
}
```

### Статистика кеша
```typescript
getCacheStats(): {
    size: number;
    initialized: boolean;
    memoryUsage: NodeJS.MemoryUsage;
}
```

## 🔄 Процессы и воркеры

### Основной планировщик
- Автоматическая синхронизация с настраиваемым интервалом
- Повторные попытки при ошибках
- Логирование всех операций

### Notification Worker
- Мониторинг новых доступных слотов
- Отправка уведомлений пользователям
- Деактивация профилей после успешного оповещения

## 🛡️ Безопасность и оптимизация

### Rate Limiting
- Автоматическая ротация API ключей
- Настраиваемые интервалы между запросами
- Обработка ошибок и повторные попытки

### Оптимизация БД
- Индексы на часто используемые поля
- Композитные индексы для сложных запросов
- Пакетная вставка данных

### Кеширование
- In-memory кеш для быстрого сравнения
- Автоматическая инвалидация устаревших данных
- Минимизация запросов к БД

## 🚀 Развёртывание

### Docker Compose
```yaml
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: wb_slots
      POSTGRES_USER: postgresql
      POSTGRES_PASSWORD: password

  api:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db
```

### Переменные окружения
```bash
DATABASE_URL=postgresql://user:password@localhost:5432/wb_slots
API_KEYS=key1,key2,key3
TELEGRAM_BOT_TOKEN=your_bot_token
```

## 📝 Использование

### Базовый пример
```typescript
const api = new WildberriesApi({
    apiKeys: ['key1', 'key2'],
    autoSave: true
});

// Получение коэффициентов
const coefficients = await api.getAcceptanceCoefficients();

// Запуск планировщика
const scheduler = new SlotsScheduler(api, {
    intervalSeconds: 6.5,
    maxRetries: 3
});
scheduler.start();
```

### Создание профиля автобронирования
```typescript
await api.setupUserSlotTracking('telegram_id', {
    preferredBoxTypes: ['Коробка', 'Монопаллета'],
    preferredWarehouses: [507, 117501],
    dateRangeStart: new Date('2024-01-01'),
    dateRangeEnd: new Date('2024-12-31'),
    maxCoefficient: 5
});
```

Эта архитектура обеспечивает надёжную и масштабируемую систему для мониторинга Wildberries API с автоматическим бронированием слотов и уведомлениями пользователей.
