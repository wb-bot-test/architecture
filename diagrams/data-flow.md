# Диаграммы потоков данных

## 1. Основной поток синхронизации

```mermaid
sequenceDiagram
    participant WB as Wildberries API
    participant API as WildberriesApi
    participant Cache as Memory Cache
    participant DB as PostgreSQL
    participant SCH as SlotsScheduler
    participant WORKER as Notification Worker
    participant TG as Telegram

    Note over SCH: Запуск планировщика
    SCH->>API: getAcceptanceCoefficients()
    API->>API: getCurrentApiKey() - ротация ключей

    API->>WB: HTTP Request /api/v1/acceptance/coefficients
    WB-->>API: Response with coefficients array

    API->>API: getChangedRecords() - сравнение с кешем
    API->>Cache: updateCache() - обновление памяти

    API->>DB: saveCoefficients() - пакетная вставка
    DB-->>API: Подтверждение сохранения

    API-->>SCH: Return coefficients with stats

    Note over WORKER: Параллельный процесс уведомлений
    WORKER->>DB: checkNewSlotsForUsers()
    DB-->>WORKER: Map<telegramId, newSlots[]>

    loop Для каждого пользователя
        WORKER->>TG: sendUserWebhook(telegramId, slots)
        TG-->>WORKER: Success/Failure
        WORKER->>DB: deactivateMonitoringForUserBySlots()
    end
```

## 2. Процесс обработки коэффициентов

```mermaid
flowchart TD
    A["Получение массива коэффициентов"] --> B["Инициализация кеша"]
    B --> C{"Кеш инициализирован?"}

    C -->|Нет| D["Загрузка последних записей из БД"]
    D --> E["Заполнение Map<hashId, record>"]
    E --> F["Установка флага initialized"]

    C -->|Да| G["Начало обработки"]

    G --> H["Генерация hashId для каждого коэффициента"]
    H --> I["Проверка в кеше"]
    I --> J{"Запись изменилась?"}

    J -->|Да| K["Добавление в массив changed[]"]
    J -->|Нет| L["Пропуск записи"]

    K --> M{"Все записи обработаны?"}
    L --> M

    M -->|Нет| H
    M -->|Да| N["Сохранение changed[] в БД"]
    N --> O["Обновление кеша новыми данными"]
    O --> P["Возврат результатов"]
```

## 3. Процесс автобронирования

```mermaid
stateDiagram-v2
    [*] --> ProfileCreation: Создание профиля

    ProfileCreation --> HashGeneration: Генерация хешей слотов
    HashGeneration --> DatabaseStorage: Сохранение в user_slot_hashes

    DatabaseStorage --> Monitoring: Активный мониторинг

    Monitoring --> SlotCheck: Проверка новых слотов
    SlotCheck --> NotificationSent: Отправка уведомления
    SlotCheck --> ContinueMonitoring: Продолжение мониторинга

    NotificationSent --> ProfileDeactivation: Деактивация профиля
    ProfileDeactivation --> [*]

    ContinueMonitoring --> Monitoring

    note right of Monitoring: Проверка происходит при каждом обновлении коэффициентов
    note right of SlotCheck: Сравнение хешей слотов с отслеживаемыми пользователем
```

## 4. REST API поток

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant Server as Elysia Server
    participant Auth as Authentication
    participant Ctrl as Controller
    participant Service as Database Service
    participant DB as PostgreSQL

    Client->>Server: HTTP Request (GET/POST/PUT/DELETE)
    Server->>Server: Route matching & validation

    alt Protected route
        Server->>Auth: validateTelegramId()
        Auth->>DB: Check user exists
        DB-->>Auth: User data
        Auth-->>Server: Authentication result
    end

    Server->>Ctrl: Call controller method
    Ctrl->>Service: Business logic
    Service->>DB: Database query/operation
    DB-->>Service: Result data
    Service-->>Ctrl: Processed data
    Ctrl-->>Server: Response data
    Server->>Client: JSON Response

    note over Server: Error handling & logging
```

## 5. Worker процесс уведомлений

```mermaid
flowchart TD
    A["Запуск воркера"] --> B["Загрузка конфигурации"]
    B --> C["Получение API ключей"]
    C --> D["Инициализация WildberriesApi"]

    D --> E["Основной цикл"]
    E --> F["Запрос свежих коэффициентов"]
    F --> G["Проверка новых слотов для пользователей"]

    G --> H{"Найдены новые слоты?"}
    H -->|Нет| I["Ожидание интервала"]
    H -->|Да| J["Группировка по пользователям"]

    J --> K["Отправка webhook уведомлений"]
    K --> L["Обработка ответов"]
    L --> M["Деактивация мониторинга"]
    M --> I

    I --> N{"Условие остановки?"}
    N -->|Нет| E
    N -->|Да| O["Завершение работы"]

    %% Заметки как отдельные ноды для совместимости рендеров
    K --> NOTE_K["Отправка в Telegram Bot API с информацией о доступных слотах"]
    M --> NOTE_M["Отключение отслеживания для найденных слотов"]
```

## 6. Процесс генерации хешей

```mermaid
flowchart TD
    A["Настройки пользователя"] --> B["preferredBoxTypes[]"]
    A --> C["preferredWarehouses[]"]
    A --> D["dateRangeStart/End"]
    A --> E["maxCoefficient"]

    B --> F["Для каждого boxType"]
    C --> G["Для каждого warehouse"]
    D --> H["Для каждой даты в диапазоне"]
    E --> I["Для каждого coefficient 0..max"]

    F --> J["Генерация baseHashId"]
    G --> J
    H --> J
    I --> K["Генерация coefficientHashId"]

    J --> K
    K --> L["Сохранение в user_slot_hashes"]

    %% Заметки
    %% Подписи к шагам как отдельные ноды для совместимости с рендерами
    J --> J_NOTE["generateHashId(date, warehouseID, boxTypeName)"]
    K --> K_NOTE["generateCoefficientHashId(baseHashId, coefficient)"]
```
