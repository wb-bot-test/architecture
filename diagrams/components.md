# Диаграмма компонентов системы

## 1. Архитектура компонентов

```mermaid
graph TB
    subgraph "Внешние интерфейсы"
        WB_API[Wildberries Supplies API]
        TG_BOT[Telegram Bot API]
        HTTP_CLIENT[HTTP Clients]
    end

    subgraph "API Layer (api/)"
        ELYSIA[Elysia Server]
        USERS_CTRL[Users Controller]
        WAREHOUSES_CTRL[Warehouses Controller]
        REFERENCE_CTRL[Reference Controller]
        SHOPS_CTRL[Shops Controller]
    end

    subgraph "Business Logic Layer (index.ts, db/)"
        WB_API_CLASS[WildberriesApi Class]
        SLOTS_SCHEDULER[SlotsScheduler Class]
        SLOTS_SERVICE[SlotsService]
        USERS_SERVICE[UsersService]
        SLOT_HASHES_SERVICE[SlotHashesService]
    end

    subgraph "Data Access Layer (db/)"
        DRIZZLE_ORM[Drizzle ORM]
        POSTGRES[(PostgreSQL)]
        MIGRATIONS[Migrations]
    end

    subgraph "Worker Layer (worker/)"
        NOTIFICATION_WORKER[Notification Worker]
    end

    subgraph "Core Utilities"
        CACHE[Memory Cache]
        HASH_UTILS[Hash Generators]
        DATE_UTILS[Date Utilities]
        VALIDATION[Validation Utils]
    end

    HTTP_CLIENT --> ELYSIA
    WB_API --> WB_API_CLASS
    WB_API_CLASS --> TG_BOT

    ELYSIA --> USERS_CTRL
    ELYSIA --> WAREHOUSES_CTRL
    ELYSIA --> REFERENCE_CTRL
    ELYSIA --> SHOPS_CTRL

    USERS_CTRL --> USERS_SERVICE
    WAREHOUSES_CTRL --> SLOTS_SERVICE
    REFERENCE_CTRL --> SLOTS_SERVICE
    SHOPS_CTRL --> USERS_SERVICE

    WB_API_CLASS --> SLOTS_SERVICE
    SLOTS_SCHEDULER --> WB_API_CLASS
    SLOTS_SCHEDULER --> SLOTS_SERVICE

    USERS_SERVICE --> DRIZZLE_ORM
    SLOTS_SERVICE --> DRIZZLE_ORM
    SLOT_HASHES_SERVICE --> DRIZZLE_ORM

    DRIZZLE_ORM --> POSTGRES
    MIGRATIONS --> POSTGRES

    NOTIFICATION_WORKER --> SLOT_HASHES_SERVICE
    NOTIFICATION_WORKER --> TG_BOT

    WB_API_CLASS --> CACHE
    WB_API_CLASS --> HASH_UTILS
    SLOTS_SERVICE --> DATE_UTILS
    ELYSIA --> VALIDATION
```

## 2. Детальная структура классов

### WildberriesApi Class

```mermaid
classDiagram
    class WildberriesApi {
        -apiKeys: string[]
        -currentKeyIndex: number
        -baseUrl: string
        -autoSave: boolean
        -rotationInterval: number
        -lastRequestTime: number
        -stats: SyncStats
        -dbService: SlotsService
        -lastRecordsCache: Map
        -cacheInitialized: boolean

        +constructor(config)
        +getAcceptanceCoefficients()
        +getAcceptanceOptions()
        +getWarehouses()
        +syncCoefficientsWithDb()
        +getCoefficientsFromDb()
        +getAvailableSlotsFromDb()
        +cleanupOldRecords()
        +getStats()
        +getCacheStats()
        +clearCache()
        +rotateApiKey()

        -getCurrentApiKey()
        -makeRequest()
        -waitForNextRequest()
        -initializeCache()
        -getChangedRecords()
        -updateCache()
    }
```

### SlotsScheduler Class

```mermaid
classDiagram
    class SlotsScheduler {
        -api: WildberriesApi
        -intervalId: NodeJS.Timeout
        -isRunning: boolean
        -intervalSeconds: number
        -maxRetries: number
        -retryDelay: number
        -warehouseIds: string

        +constructor(api, options)
        +start()
        +stop()
        +getStatus()
        +updateSettings()

        -executeSyncWithRetry()
    }
```

## 3. Структура базы данных

### Основные таблицы

```mermaid
erDiagram
    acceptance_coefficients ||--o{ user_slot_hashes : "tracked"
    users ||--o{ user_auto_booking_profiles : "has"
    users ||--o{ user_shops : "owns"
    users ||--o{ user_notification_hashes : "monitors"
    users ||--o{ user_notification_profiles : "has"

    shops ||--o{ user_auto_booking_profiles : "used_by"
    shops ||--o{ user_shops : "linked_to"

    user_auto_booking_profiles ||--o{ user_slot_hashes : "generates"
    user_auto_booking_profiles ||--o{ user_notification_hashes : "generates"

    acceptance_coefficients {
        serial id PK
        text hash_id UK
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
        text coefficient_hash_id UK
        boolean is_monitored
        timestamp created_at
    }
```

## 4. API Endpoints структура

```mermaid
graph LR
    subgraph "User Management"
        UR[GET /users/:telegramId]
        UC[POST /users/register]
        UU[PUT /users/:telegramId]
        UD[DELETE /users/:telegramId/deactivate]
        UA[POST /users/:telegramId/activate]
    end

    subgraph "Auto Booking"
        ABS[POST /auto-booking/setup]
        ABL[GET /auto-booking/profiles]
        ABD[DELETE /auto-booking/profiles/:id]
    end

    subgraph "Notifications"
        NS[POST /notifications/setup]
        NL[GET /notifications/profiles]
        ND[DELETE /notifications/profiles/:id]
    end

    subgraph "Slots & Warehouses"
        ST[GET /slots/tracked]
        SD[GET /slots/digest]
        SI[GET /slots/digest?intervalDays=-7]
        WL[GET /warehouses]
        WS[GET /warehouses/stats]
        WSI[GET /warehouses/stats?intervalDays=-7]
    end

    subgraph "Reference Data"
        RB[GET /reference/box-types]
        SG[GET /shops]
        SGB[GET /shops/:shopId]
        USL[GET /user-shops/:telegramId]
    end

    subgraph "System"
        USR[GET /users/stats]
        UL[GET /users/all-active]
    end
```

## 5. Процесс инициализации

```mermaid
flowchart TD
    A["Запуск приложения"] --> B["Загрузка конфигурации"]
    B --> C["Инициализация Drizzle ORM"]
    C --> D["Проверка подключения к БД"]

    D --> E{"БД доступна?"}
    E -->|Нет| F["Ошибка подключения"]
    E -->|Да| G["Запуск миграций"]

    G --> H["Инициализация WildberriesApi"]
    H --> I["Настройка кеша"]
    I --> J["Запуск REST API сервера"]

    J --> K{"Запуск воркера?"}
    K -->|Да| L["Инициализация Notification Worker"]
    K -->|Нет| M["Готово к работе"]

    L --> N["Подключение к Telegram Bot API"]
    N --> M

    M --> O["Приложение готово"]
```
