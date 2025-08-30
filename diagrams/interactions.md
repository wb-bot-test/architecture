# Диаграммы взаимодействия компонентов

## 1. Последовательность запуска системы

```mermaid
sequenceDiagram
    participant App as Application
    participant Config as Configuration
    participant DB as Database
    participant API as WildberriesApi
    participant Cache as Memory Cache
    participant Server as REST Server
    participant Worker as Notification Worker

    App->>Config: Load environment variables
    Config-->>App: Configuration object

    App->>DB: Initialize Drizzle ORM
    DB-->>App: Database connection

    App->>DB: Run migrations if needed
    DB-->>App: Migration status

    App->>API: new WildberriesApi(config)
    API->>DB: Initialize SlotsService
    DB-->>API: Service ready

    API->>Cache: Initialize empty cache
    Cache-->>API: Cache ready

    App->>Server: Start Elysia server
    Server-->>App: Server listening on port

    App->>Worker: Start notification worker
    Worker->>API: Get API instance
    Worker->>DB: Connect to database
    DB-->>Worker: Connection ready

    Worker->>Worker: Begin monitoring loop
```

## 2. Процесс получения коэффициентов

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant Server as Elysia Server
    participant API as WildberriesApi
    participant WB as Wildberries API
    participant Cache as Memory Cache
    participant DB as PostgreSQL

    Client->>Server: GET /api/v1/acceptance/coefficients
    Server->>API: getAcceptanceCoefficients()

    API->>API: getCurrentApiKey() - ротация ключей
    API->>API: waitForNextRequest() - rate limiting

    API->>WB: HTTP GET request
    WB-->>API: JSON response with coefficients

    API->>Cache: Check if cache initialized
    Cache-->>API: Cache status

    alt Cache not initialized
        API->>DB: Load recent records for cache
        DB-->>API: Recent records
        API->>Cache: Populate cache
    end

    API->>API: getChangedRecords(coefficients, cache)
    API->>Cache: Update cache with new records

    API->>DB: saveCoefficients(changedRecords)
    DB-->>API: Save confirmation

    API-->>Server: Return coefficients with stats
    Server-->>Client: JSON response
```

## 3. Создание профиля автобронирования

```mermaid
sequenceDiagram
    participant User as Telegram User
    participant Bot as Telegram Bot
    participant API as REST API
    participant UsersCtrl as UsersController
    participant UsersSvc as UsersService
    participant DB as Database

    User->>Bot: /setup_auto_booking command
    Bot->>User: Request configuration data

    User->>Bot: Send preferences (warehouses, box types, dates, max coefficient)
    Bot->>API: POST /auto-booking/setup

    API->>UsersCtrl: setupAutoBooking()
    UsersCtrl->>UsersSvc: createAutoBookingProfile()

    UsersSvc->>DB: Check if user exists
    DB-->>UsersSvc: User data or null

    alt User not exists
        UsersSvc->>DB: createUser()
        DB-->>UsersSvc: New user created
    end

    UsersSvc->>DB: Check/create shop
    DB-->>UsersSvc: Shop ID

    UsersSvc->>UsersSvc: Generate slot hashes
    UsersSvc->>DB: Insert user_auto_booking_profiles
    DB-->>UsersSvc: Profile created

    UsersSvc->>DB: Bulk insert user_slot_hashes
    DB-->>UsersSvc: Hashes created

    UsersSvc-->>UsersCtrl: Success response
    UsersCtrl-->>API: JSON response
    API-->>Bot: Profile setup confirmation
    Bot-->>User: Success message with profile ID
```

## 4. Процесс уведомлений

```mermaid
sequenceDiagram
    participant Worker as Notification Worker
    participant API as WildberriesApi
    participant WB as Wildberries API
    participant DB as Database
    participant HashesSvc as SlotHashesService
    participant TG as Telegram Bot API
    participant User as Telegram User

    Worker->>API: getAcceptanceCoefficients()
    API->>WB: Fetch latest coefficients
    WB-->>API: New coefficients data
    API-->>Worker: Coefficients array

    Worker->>HashesSvc: checkNewSlotsForUsers(coefficients)
    HashesSvc->>DB: Query user_slot_hashes where is_monitored=true
    DB-->>HashesSvc: Tracked hashes

    HashesSvc->>HashesSvc: Generate coefficient hashes for new slots
    HashesSvc->>DB: Match tracked hashes with new slots
    DB-->>HashesSvc: Users with new slots

    HashesSvc-->>Worker: Map<telegramId, slots[]>

    loop For each user with new slots
        Worker->>TG: Send webhook with slot info
        TG-->>Worker: Delivery status

        alt Notification delivered
            Worker->>HashesSvc: deactivateMonitoringForUserBySlots()
            HashesSvc->>DB: Update is_monitored=false for profile
            DB-->>HashesSvc: Update confirmation

            HashesSvc->>DB: Set profile is_active=false
            DB-->>HashesSvc: Profile deactivated
        end
    end

    Worker->>Worker: Wait for next interval
```

## 5. REST API запрос пользователя

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant Server as Elysia Server
    participant Ctrl as Controller
    participant Svc as Service
    participant DB as Database

    Client->>Server: GET /users/:telegramId
    Server->>Server: Validate telegramId parameter

    Server->>Ctrl: getUserByTelegramId(telegramId)
    Ctrl->>Svc: getUserByTelegramId(telegramId)

    Svc->>DB: SELECT * FROM users WHERE telegram_id = ?
    DB-->>Svc: User record or null

    alt User found
        Svc->>Svc: transformUserToResponse(user)
        Svc-->>Ctrl: UserResponse
    else User not found
        Svc-->>Ctrl: null
    end

    Ctrl-->>Server: ApiResponse<UserResponse>
    Server->>Client: JSON response

    note over Client,DB: Error handling at each step
```

## 6. Синхронизация с базой данных

```mermaid
sequenceDiagram
    participant API as WildberriesApi
    participant DB as Database
    participant CoeffSvc as SlotsService

    API->>CoeffSvc: syncCoefficientsWithDb(warehouseIDs)
    CoeffSvc->>API: getAcceptanceCoefficients(warehouseIDs, false)
    API->>API: Fetch from Wildberries API
    API-->>CoeffSvc: Fresh coefficients

    CoeffSvc->>CoeffSvc: getChangedRecords(coefficients)
    CoeffSvc->>DB: saveCoefficients(changedRecords)
    DB-->>CoeffSvc: Records saved count

    CoeffSvc->>DB: SELECT statistics queries
    DB-->>CoeffSvc: Statistics data

    CoeffSvc-->>API: Sync result object
    API-->>API: Return sync stats
```

## 7. Очистка старых данных

```mermaid
sequenceDiagram
    participant API as WildberriesApi
    participant Svc as SlotsService
    participant DB as Database

    API->>Svc: cleanupOldRecords(daysToKeep)
    Svc->>Svc: Calculate cutoff date

    Svc->>DB: DELETE FROM acceptance_coefficients WHERE created_at < cutoff
    DB-->>Svc: Deleted records count

    alt Cleanup successful
        Svc->>Svc: Log cleanup statistics
        Svc-->>API: Records deleted count
    else Error occurred
        Svc->>Svc: Log error
        Svc-->>API: Throw error
    end

    API-->>API: Return cleanup result
```
