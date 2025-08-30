# Диаграммы производительности и оптимизаций

## 1. Оптимизации базы данных

### Индексы и их использование

```mermaid
flowchart TD
    subgraph "Основные индексы"
        WI["warehouse_id_idx on acceptance_coefficients(warehouse_id)"]
        DI["date_idx on acceptance_coefficients(date)"]
        BI["box_type_idx on acceptance_coefficients(box_type_name)"]
        CI["coefficient_idx on acceptance_coefficients(coefficient)"]
        AI["available_idx on acceptance_coefficients(allow_unload)"]
        HI["hash_id_idx on acceptance_coefficients(hash_id)"]
        ASI["available_slots_idx on acceptance_coefficients(allow_unload, coefficient, date)"]
    end

    subgraph "Пользовательские индексы"
        UI["user_id_idx on user_slot_hashes(user_id)"]
        PI["profile_id_idx on user_slot_hashes(profile_id)"]
        CHI["coefficient_hash_id_idx on user_slot_hashes(coefficient_hash_id)"]
        MI["monitored_idx on user_slot_hashes(is_monitored)"]
        UMI["user_monitored_idx on user_slot_hashes(user_id, is_monitored)"]
        PM["profile_monitored_idx on user_slot_hashes(user_id, profile_id, is_monitored)"]
    end

    subgraph "Запросы использующие индексы"
        Q1["Получение коэффициентов по складу"] --> WI
        Q2["Получение коэффициентов по дате"] --> DI
        Q3["Получение доступных слотов"] --> ASI
        Q4["Поиск по хешу"] --> HI
        Q5["Отслеживаемые хеши пользователя"] --> UMI
        Q6["Активные профили"] --> MI
    end
```

### Композитные индексы для сложных запросов

```sql
-- Для быстрого поиска доступных слотов
CREATE INDEX available_slots_idx ON acceptance_coefficients (allow_unload, coefficient, date);

-- Для поиска отслеживаемых хешей пользователя
CREATE INDEX user_monitored_idx ON user_slot_hashes (user_id, is_monitored);

-- Для профилей пользователя
CREATE INDEX profile_user_name_idx ON user_auto_booking_profiles (user_id, name);
```

## 2. Кеширование и оптимизация памяти

### Структура кеша в памяти

```mermaid
graph TD
    subgraph "Memory Cache Structure"
        MC[Map<string, AcceptanceCoefficient><br/>lastRecordsCache]

        MC --> H1[hashId_1: AcceptanceCoefficient]
        MC --> H2[hashId_2: AcceptanceCoefficient]
        MC --> HN[hashId_N: AcceptanceCoefficient]
    end

    subgraph "Cache Key Generation"
        D[Date] --> HG[generateHashId]
        W[Warehouse ID] --> HG
        BT[Box Type Name] --> HG
        HG --> HK[hashId Key]
    end

    subgraph "Cache Operations"
        CO[Cache Operations]
        CO --> CI[getChangedRecords]
        CO --> CU[updateCache]
        CO --> CC[clearCache]
        CO --> CS[getCacheStats]
    end

    HK --> MC
    CI --> MC
    CU --> MC
```

### Процесс сравнения с кешем

```mermaid
flowchart TD
    A["Новые коэффициенты из API"] --> B["Для каждой записи"]
    B --> C["Генерация hashId"]
    C --> D["Проверка в кеше"]
    D --> E{"Запись существует в кеше?"}

    E -->|Нет| F["Новая запись"]
    E -->|Да| G["Сравнение коэффициентов"]

    F --> H["Добавить в массив changed"]
    G --> I{"Коэффициент изменился?"}

    I -->|Да| H
    I -->|Нет| J["Пропустить запись"]

    H --> K["Обновить кеш"]
    J --> L{"Все записи обработаны?"}

    K --> L
    L -->|Нет| B
    L -->|Да| M["Сохранить changed в БД"]
    M --> N["Вернуть результаты"]
```

## 3. Rate Limiting и ротация API ключей

### Алгоритм ротации ключей

```mermaid
stateDiagram-v2
    [*] --> Init: Инициализация
    Init --> Ready: Готов к работе

    Ready --> Check: Проверка времени
    Check --> Rotate
    state Rotate <<choice>>

    Rotate --> Next: Да
    Rotate --> Current: Нет

    Next --> Update: Обновление индекса
    Update --> Log: Логирование
    Log --> Ready

    Current --> Ready

    %% Заметки
    note right of Check
        rotationInterval 6.5s; delta is now minus lastRequestTime
    end note
    note right of Next
        currentKeyIndex increments modulo total keys
    end note
```

### Управление запросами

```mermaid
flowchart TD
    A["Новый запрос"] --> B["Проверка времени последнего запроса"]
    B --> C{"Прошло достаточно времени?"}

    C -->|Да| D["Выполнить запрос немедленно"]
    C -->|Нет| E["Рассчитать время ожидания"]
    E --> F["Ожидание waitTime = rotationInterval - (now - lastRequestTime)"]

    F --> D
    D --> G["Обновить lastRequestTime = Date.now()"]
    G --> H["Выполнить HTTP запрос"]
    H --> I["Вернуть результат"]
```

## 4. Оптимизация пакетных операций

### Пакетная вставка хешей

```mermaid
flowchart TD
    A["Массив хешей для вставки"] --> B["Разделить на пакеты"]
    B --> C["batchSize = 1000"]

    C --> D{"Есть пакеты для обработки?"}
    D -->|Да| E["Взять следующий пакет"]
    D -->|Нет| F["Завершение"]

    E --> G["Подготовить данные пакета"]
    G --> H["Выполнить INSERT"]
    H --> I{"Успешно?"}

    I -->|Да| J["Увеличить счётчик processedCount"]
    I -->|Нет| K["Логировать ошибку"]

    J --> D
    K --> D

    %% Заметки как отдельные ноды
    C --> NOTE_C["Разделение большого массива на manageable chunks"]
    H --> NOTE_H["onConflictDoNothing() для избежания дубликатов"]
```

### Пакетное сохранение коэффициентов

```mermaid
sequenceDiagram
    participant API as WildberriesApi
    participant DB as Database

    API->>API: saveCoefficients(coefficients[])
    API->>DB: BEGIN TRANSACTION

    loop Для каждой записи
        API->>DB: INSERT INTO acceptance_coefficients
        DB-->>API: Success/Error per record
    end

    API->>DB: COMMIT TRANSACTION
    DB-->>API: Transaction result

    alt Success
        API->>API: Return saved count
    else Error
        API->>API: Log error details
        API->>API: Return 0
    end
```

## 5. Мониторинг производительности

### Статистика API

```mermaid
graph LR
    subgraph "SyncStats"
        TR["totalRequests<br/>Общее количество запросов"]
        SR["successfulRequests<br/>Успешные запросы"]
        FR["failedRequests<br/>Неудачные запросы"]
        LS["lastSyncTime<br/>Время последней синхронизации"]
        CK["currentKeyIndex<br/>Текущий индекс ключа"]
    end

    subgraph "CacheStats"
        CS["cacheSize<br/>Размер кеша"]
        CI["cacheInitialized<br/>Инициализирован ли кеш"]
        MU["memoryUsage<br/>Использование памяти"]
    end

    subgraph "Calculations"
        TR --> SRR[Success Rate = SR/TR * 100]
        TR --> FRR[Failure Rate = FR/TR * 100]
        CS --> CE[Cache Efficiency]
        MU --> MO[Memory Optimization]
    end
```

### Метрики производительности

```typescript
interface PerformanceMetrics {
    // Время выполнения операций
    apiRequestTime: number;           // Время HTTP запроса
    cacheComparisonTime: number;      // Время сравнения с кешем
    databaseSaveTime: number;         // Время сохранения в БД
    hashGenerationTime: number;       // Время генерации хешей

    // Статистика использования
    memoryUsage: NodeJS.MemoryUsage;
    cacheHitRate: number;
    databaseQueryTime: number;

    // Системные метрики
    activeUsers: number;
    monitoredSlots: number;
    averageResponseTime: number;
}
```

## 6. Оптимизации запросов

### Query Optimization Examples

```sql
-- Оптимизированный запрос для получения доступных слотов
SELECT ac.*
FROM acceptance_coefficients ac
WHERE ac.allow_unload = true
  AND ac.coefficient >= 0
  AND ac.coefficient <= $1
  AND ac.date >= $2
  AND ac.warehouse_id = ANY($3)
ORDER BY ac.date, ac.coefficient;

-- Запрос с использованием индекса для поиска по хешу
SELECT ac.*
FROM acceptance_coefficients ac
WHERE ac.hash_id = $1
ORDER BY ac.created_at DESC
LIMIT 1;

-- Агрегирующий запрос для статистики
SELECT
    warehouse_id,
    COUNT(*) as total_slots,
    COUNT(CASE WHEN allow_unload AND coefficient >= 0 THEN 1 END) as available_slots
FROM acceptance_coefficients
WHERE date >= $1
GROUP BY warehouse_id;
```

## 7. Масштабирование

### Горизонтальное масштабирование

```mermaid
graph TD
    subgraph "Load Balancer"
        LB[NGINX / HAProxy]
    end

    subgraph "Application Instances"
        API1[API Instance 1<br/>Port 3000]
        API2[API Instance 2<br/>Port 3001]
        API3[API Instance 3<br/>Port 3002]
    end

    subgraph "Shared Database"
        DB[(PostgreSQL Cluster<br/>Master-Slave)]
    end

    subgraph "Background Workers"
        W1[Notification Worker 1]
        W2[Notification Worker 2]
    end

    subgraph "Cache Layer"
        Redis[(Redis Cluster)]
    end

    LB --> API1
    LB --> API2
    LB --> API3

    API1 --> DB
    API2 --> DB
    API3 --> DB

    W1 --> DB
    W2 --> DB

    API1 --> Redis
    API2 --> Redis
    API3 --> Redis
    W1 --> Redis
    W2 --> Redis
```

### Вертикальное масштабирование

```mermaid
graph LR
    subgraph "Database Optimization"
        IDX[Database Indexes]
        PART[Table Partitioning<br/>By Date]
        REPL[Read Replicas]
        SHARD[Sharding by Warehouse]
    end

    subgraph "Application Optimization"
        POOL[Connection Pooling]
        CACHE[Multi-level Caching]
        ASYNC[Async Operations]
        BATCH[Batch Processing]
    end

    subgraph "Infrastructure"
        CDN[CDN for Static Assets]
        LB[Load Balancing]
        MONITOR[Monitoring & Alerting]
        BACKUP[Automated Backups]
    end
```

Эти оптимизации обеспечивают высокую производительность системы при работе с большим количеством данных и пользователей.
