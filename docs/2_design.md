# Розділ 2. Проєктування архітектури системи

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

### <a id="diagram-level1"></a>Діаграма системного контексту (C4 Level 1 — System Context)

```mermaid
C4Context
    title System Context Diagram (C4 Level 1) - Tactical Decision Support System

    Person(operator, "Оператор-аналітик", "Виконує калібрування гомографії поля та фіксує ігрові тригери")
    Person(coach, "Тренерський штаб", "Отримує 2D-радар позицій гравців і тактичні рекомендації в реальному часі")

    System(tactical_sys, "Tactical DSS (Edge Platform)", "Автономна система відеоаналітики, збору телеметрії та локального синтезу тактичних рішень")

    System_Ext(camera, "Оптичний сенсор", "IP-камера або локальний відеофайл (1080p, 30 FPS)")
    System_Ext(monitoring, "Observability Stack", "Prometheus та Grafana для збору й візуалізації системних метрик")

    Rel(camera, tactical_sys, "Подає сирий відеопотік", "RTSP / H.264 або File I/O")
    Rel(operator, tactical_sys, "Керує калібруванням і ручними тригерами", "HTTPS / REST API (JWT)")
    Rel(coach, tactical_sys, "Отримує 2D-телеметрію та тактичні поради", "WSS / WebSockets + HTTPS")
    Rel(tactical_sys, monitoring, "Експортує метрики Latency, FPS та VRAM", "HTTP / OpenMetrics (5s)")
```

**Технічний опис та трасування рівня System Context:**
- **Оптичний сенсор (`System_Ext`)** передає відеопотік 1080p/30 FPS через `RTSP / H.264` або `File I/O` на вхід системи, реалізуючи вимогу захоплення відео [SRS-FUN-01](./srs.md#srs-fun-01).
- **Оператор-аналітик (`Person`)** виконує калібрування гомографії та ручну фіксацію ігрових подій через захищений канал `HTTPS / REST API` (`JWT`) відповідно до [SRS-FUN-04](./srs.md#srs-fun-04) та [SRS-FUN-08](./srs.md#srs-fun-08).
- **Тренерський штаб (`Person`)** отримує оновлення 2D-радара та тактичні поради через `WSS / WebSockets` відповідно до [SRS-FUN-06](./srs.md#srs-fun-06) та [SRS-FUN-09](./srs.md#srs-fun-09).
- **Observability Stack (`System_Ext`)** збирає метрики продуктивності й ресурсів через `HTTP / OpenMetrics` кожні 5 секунд відповідно до [SRS-NFR-INFRA-01](./srs.md#srs-nfr-infra-01).

---

### <a id="diagram-level2"></a>Контейнерна діаграма (C4 Level 2 — Container Diagram)

```mermaid
C4Container
    title Container Diagram (C4 Level 2) - Tactical Decision Support System

    Person(operator, "Оператор-аналітик", "Калібрування поля та ручні маркери")
    Person(coach, "Тренерський штаб", "Моніторинг 2D-радара та рекомендацій")

    System_Ext(camera, "Оптичний сенсор", "IP-камера 1080p 30 FPS")
    System_Ext(monitoring, "Prometheus & Grafana", "Збір і візуалізація метрик")

    System_Boundary(edge_node, "Tactical DSS (Edge Computing Node / Docker + Android)") {
        Container(android_app, "Mobile Client", "Kotlin, Jetpack Compose", "2D-радар поля, стрічка порад та Offline-First інтерфейс")
        ContainerDb(sqlite_db, "Local Buffer DB", "SQLite / Room", "Локальне буферизування подій при розриві Wi-Fi")
        Container(gateway, "Reverse Proxy & Gateway", "Nginx", "Термінація TLS 1.3, проксіювання HTTPS/WSS, Rate Limiting")
        Container(cv_engine, "CV Engine Service", "Python 3.13, OpenCV, YOLOv8", "Захоплення кадрів, детекція об'єктів, Track ID, гомографія")
        ContainerQueue(event_bus, "Event Broker", "Redis Streams", "Асинхронна буферизація телеметрії та черг тригерів (Decoupled Telemetry)")
        Container(backend_api, "Core Backend API", "Python 3.13, FastAPI, asyncio", "Автентифікація JWT/RBAC, CQRS, WebSocket Hub, оркестрація LLM")
        Container(ollama_llm, "Local LLM Server", "Ollama (4-bit GGUF)", "Локальний фоновий інференс тактичних рекомендацій")
        ContainerDb(mongo_db, "Telemetry Database", "MongoDB", "Асинхронне зберігання часових рядів координат і тактичних подій")
    }

    Rel(operator, android_app, "Керує калібруванням і фіксує події", "Android UI")
    Rel(coach, android_app, "Переглядає 2D-радар та рекомендації", "Android UI")
    Rel(android_app, sqlite_db, "Зберігає офлайн-події локально", "SQL / Room API")
    Rel(android_app, gateway, "Отримує телеметрію та надсилає команди", "HTTPS / REST + WSS (TLS 1.3, JWT)")
    Rel(gateway, backend_api, "Маршрутизує валідований трафік", "HTTP/1.1 + WS (Docker Internal Network)")
    Rel(camera, cv_engine, "Передає відеопотік", "RTSP / H.264 або File I/O")
    Rel(cv_engine, event_bus, "Публікує 2D-координати та аномалії", "TCP / RESP3 (Redis Streams)")
    Rel(backend_api, event_bus, "Споживає потоки телеметрії та тригерів", "TCP / RESP3 (Async)")
    Rel(backend_api, mongo_db, "Записує телеметрію та читає історію", "TCP / MongoDB Wire Protocol (Motor)")
    Rel(backend_api, ollama_llm, "Надсилає JSON-контекст у фоновому режимі", "HTTP / REST JSON (Docker Internal Network)")
    Rel(monitoring, backend_api, "Опитує системні метрики", "HTTP / OpenMetrics (/metrics)")
```

**Технічний опис контейнерів та наскрізне трасування вимог:**
- **Mobile Client (`Kotlin`, `Jetpack Compose`) та Local Buffer DB (`SQLite / Room`):** реалізують 2D-радар тренера [SRS-FUN-09](./srs.md#srs-fun-09) і стратегію `Offline-First` [SRS-FUN-10](./srs.md#srs-fun-10) із ресинхронізацією до 3 с [SRS-NFR-REL-01](./srs.md#srs-nfr-rel-01).
- **Reverse Proxy & Gateway (`Nginx`):** забезпечує термінацію `TLS 1.3` та `Rate Limiting` (до 60 req/min) для виконання вимог безпеки [SRS-NFR-SEC-01](./srs.md#srs-nfr-sec-01).
- **CV Engine Service (`Python 3.13`, `OpenCV`, `YOLOv8`):** виконує локальне захоплення, детекцію, знеособлений трекінг і гомографію відповідно до [SRS-FUN-01](./srs.md#srs-fun-01), [SRS-FUN-02](./srs.md#srs-fun-02), [SRS-FUN-03](./srs.md#srs-fun-03), [SRS-FUN-04](./srs.md#srs-fun-04), [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01) та комплаєнсу GDPR [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec-02).
- **Event Broker (`Redis Streams`):** фізично реалізує ізоляцію потоків `Decoupled Telemetry` (`0 dropped frames`) за вимогою [SRS-NFR-PERF-03](./srs.md#srs-nfr-perf-03) та обґрунтований у рішенні [ADR-001](./adr/0001-choice-of-technology.md).
- **Core Backend API (`FastAPI`, `asyncio`):** забезпечує асинхронний запис телеметрії [SRS-FUN-05](./srs.md#srs-fun-05), трансляцію `WSS` [SRS-FUN-06](./srs.md#srs-fun-06), оркестрацію LLM [SRS-FUN-07](./srs.md#srs-fun-07), контроль доступу `JWT / RBAC` [SRS-FUN-08](./srs.md#srs-fun-08) та масштабованість від 50 сесій [SRS-NFR-SCAL-01](./srs.md#srs-nfr-scal-01).
- **Local LLM Server (`Ollama`, 4-bit GGUF) та Telemetry Database (`MongoDB`):** забезпечують локальний синтез рекомендацій у межах `VRAM <= 8 ГБ` [SRS-NFR-INFRA-01](./srs.md#srs-nfr-infra-01) та зберігання часових рядів із пропускною здатністю від 300 RPS [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02).

---

## 2.2. Компонентне моделювання критичного сервісу системи

### <a id="diagram-level3"></a>Діаграма компонентів (C4 Level 3 — Component Diagram: `Core Backend API`)

```mermaid
C4Component
    title Component Diagram (C4 Level 3) - Core Backend API (FastAPI)

    Container(gateway, "Reverse Proxy & Gateway", "Nginx", "Термінація TLS 1.3 та маршрутизація HTTPS/WSS")
    ContainerQueue(event_bus, "Event Broker", "Redis Streams", "Черги 2D-телеметрії та аномалій")
    ContainerDb(mongo_db, "Telemetry Database", "MongoDB", "Часові ряди координат і подій")
    Container(ollama_llm, "Local LLM Server", "Ollama", "Локальний інференс тактичних порад")
    System_Ext(prometheus, "Prometheus", "Збір системних метрик")

    Container_Boundary(core_api, "Core Backend API (Python 3.13 / FastAPI / Clean Architecture)") {
        Component(err_mw, "Global Error Handler", "FastAPI Exception Middleware", "Перехоплення винятків і стандартизація RFC 7807")
        Component(auth_guard, "JWT Auth & RBAC Guard", "FastAPI Depends / PyJWT", "Верифікація JWT RS256 та перевірка ролей")
        Component(dto_val, "DTO Validation Layer", "Pydantic v2 Schemas", "Типізована валідація вхідних контрактів")
        Component(rest_ctrl, "REST API Controllers", "FastAPI Routers", "Ендпоінти керування матчем і синхронізації SQLite")
        Component(ws_hub, "WebSocket Connection Hub", "FastAPI WS / Observer", "Управління WSS-сесіями та розсилка подій клієнтам")
        Component(stream_consumer, "Redis Stream Consumer", "Async Background Worker", "Неблокуюче читання векторів 30 FPS із черги")
        Component(metrics_exp, "Observability Exporter", "Prometheus Client", "Експорт гістограм Latency, RPS та LLM TTFT")

        Component(cqrs_service, "Telemetry CQRS Service", "Domain Core Service", "Розділення команд запису телеметрії та запитів історії")
        Component(tactical_orch, "Tactical LLM Orchestrator", "Domain Core Service", "Агрегація JSON-контексту та фоновий запуск LLM")
        Component(sync_service, "Offline Sync Service", "Domain Core Service", "Ідемпотентне злиття офлайн-подій із Android SQLite")

        Component(mongo_repo, "MongoDB Telemetry Repository", "Motor Async / Implements ITelemetryRepository", "Асинхронний запис і читання часових рядів")
        Component(ollama_client, "Ollama Async Client", "HTTPX Async / Implements ILLMClient", "Асинхронний клієнт з таймаутами та Circuit Breaker")
    }

    Rel(gateway, err_mw, "Передає REST та WS запити", "HTTP/1.1 + WS")
    Rel(err_mw, auth_guard, "Пропускає через конвеєр middleware", "ASGI Middleware Chain")
    Rel(auth_guard, dto_val, "Передає авторизований запит", "FastAPI Dependency Injection")
    Rel(dto_val, rest_ctrl, "Передає валідовані DTO", "In-Process Call")
    Rel(auth_guard, ws_hub, "Авторизує WebSocket-сесію", "FastAPI Depends (JWT)")

    Rel(event_bus, stream_consumer, "Доставляє пакети 2D-координат", "TCP / RESP3 (Async)")
    Rel(stream_consumer, dto_val, "Валідує структуру векторів", "Pydantic Schema Validation")
    Rel(stream_consumer, cqrs_service, "Передає команду запису телеметрії", "DI / Command Interface")
    Rel(stream_consumer, tactical_orch, "Ініціює тригер тактичної аномалії", "Asyncio Event / Observer")

    Rel(rest_ctrl, sync_service, "Викликає синхронізацію подій", "DI / Service Interface")
    Rel(rest_ctrl, cqrs_service, "Запитує історичні зрізи (Query)", "DI / Query Interface")

    Rel(cqrs_service, ws_hub, "Публікує оновлення 2D-радара", "Observer Pattern (In-Process)")
    Rel(cqrs_service, mongo_repo, "Викликає абстракцію сховища", "DI (ITelemetryRepository)")
    Rel(sync_service, mongo_repo, "Зберігає синхронізовані події", "DI (ITelemetryRepository)")

    Rel(tactical_orch, mongo_repo, "Читає контекстне вікно 60 с", "DI (ITelemetryRepository)")
    Rel(tactical_orch, ollama_client, "Запитує генерацію поради", "DI (ILLMClient / Async Task)")
    Rel(tactical_orch, ws_hub, "Транслює готову рекомендацію", "Observer Pattern (In-Process)")

    Rel(mongo_repo, mongo_db, "Виконує неблокуючі операції", "TCP / MongoDB Wire Protocol")
    Rel(ollama_client, ollama_llm, "Надсилає промпт у форматі JSON", "HTTP / REST JSON")
    Rel(prometheus, metrics_exp, "Збирає телеметрію сервісу", "HTTP / OpenMetrics (/metrics)")
```

**Технічний опис компонентів та трасування в архітектуру коду (`Clean Architecture`):**
- **Global Error Handler (`FastAPI Exception Middleware`), JWT Auth & RBAC Guard (`PyJWT`) та DTO Validation Layer (`Pydantic v2`):** формують захисний вхідний шар сервісу, що реалізує автентифікацію та RBAC за [SRS-FUN-08](./srs.md#srs-fun-08) і комплаєнс безпеки [SRS-NFR-SEC-01](./srs.md#srs-nfr-sec-01).
- **Redis Stream Consumer (`Async Background Worker`):** неблокуюче споживає потік координат із `Redis Streams`, що базується на рішенні [ADR-001](./adr/0001-choice-of-technology.md) та забезпечує ізоляцію відеоконвеєра [SRS-NFR-PERF-03](./srs.md#srs-nfr-perf-03).
- **Telemetry CQRS Service та WebSocket Connection Hub (`Observer`):** реалізують розділення потоків запису й читання телеметрії [SRS-FUN-05](./srs.md#srs-fun-05) та дуплексну розсилку 2D-координат [SRS-FUN-06](./srs.md#srs-fun-06) із дотриманням лімітів [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02) та [SRS-NFR-SCAL-01](./srs.md#srs-nfr-scal-01).
- **Tactical LLM Orchestrator та Ollama Async Client (`ILLMClient`, `Circuit Breaker`):** через інверсію залежностей (DI) запускають асинхронний фоновий інференс локальної LLM відповідно до [SRS-FUN-07](./srs.md#srs-fun-07) і часових лімітів [SRS-NFR-PERF-03](./srs.md#srs-nfr-perf-03).
- **Offline Sync Service та MongoDB Telemetry Repository (`ITelemetryRepository`, `Motor Async`):** забезпечують ідемпотентне злиття офлайн-подій із Android `SQLite` за [SRS-FUN-10](./srs.md#srs-fun-10) та [SRS-NFR-REL-01](./srs.md#srs-nfr-rel-01) без прямого доступу контролерів до БД.
- **Observability Exporter (`Prometheus Client`):** експортує внутрішні метрики сервісу на `/metrics` для реалізації моніторингу за [SRS-NFR-INFRA-01](./srs.md#srs-nfr-infra-01).

## 2.3. Затверджені архітектурні рішення (ADR)

- [ADR-001: Вибір брокера повідомлень для реалізації патерну Decoupled Telemetry на Edge-вузлі](./adr/0001-choice-of-technology.md) (Статус: `Approved`)

---

## 2.4. Проєктування та моделювання баз даних

Шар збереження даних (Data Layer) деталізує сховища `MongoDB 7.0` та `SQLite / Room` із контейнерної діаграми [C4 Level 2](#diagram-level2) відповідно до вимог [SRS-FUN-05](./srs.md#srs-fun-05), [SRS-FUN-10](./srs.md#srs-fun-10), [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02) та комплаєнсу GDPR [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec-02).

### Документна модель даних MongoDB 7.0 (NoSQL Document Schema)

```mermaid
classDiagram
    class users {
        +ObjectId _id
        +UUID user_id
        +String username
        +String password_hash
        +UserRole role
        +Boolean is_active
        +ISODate created_at
        +ISODate updated_at
        +ISODate deleted_at
    }

    class matches {
        +ObjectId _id
        +UUID match_id
        +String home_team
        +String away_team
        +MatchStatus status
        +List~Float64~ homography_matrix
        +Float64 field_length_m
        +Float64 field_width_m
        +Int32 version
        +ISODate created_at
        +ISODate updated_at
        +ISODate deleted_at
    }

    class telemetry_frames {
        <<TimeSeries>>
        +ObjectId _id
        +UUID match_id
        +ISODate timestamp
        +Int64 frame_number
        +Point2D ball_position
        +List~PlayerVector~ players
    }

    class Point2D {
        <<Embedded>>
        +Float64 x_m
        +Float64 y_m
        +Float64 confidence
    }

    class PlayerVector {
        <<Embedded>>
        +Int32 track_id
        +TeamSide team_side
        +Float64 x_m
        +Float64 y_m
        +Float64 speed_mps
    }

    class tactical_events {
        +ObjectId _id
        +UUID event_uuid
        +UUID match_id
        +EventType event_type
        +EventSource source
        +EventSeverity severity
        +EventMetrics metrics_snapshot
        +ISODate occurred_at
        +ISODate synced_at
        +ISODate created_at
    }

    class EventMetrics {
        <<Embedded>>
        +Float64 line_gap_m
        +Float64 team_compactness_m
        +String ball_zone
    }

    class tactical_recommendations {
        +ObjectId _id
        +UUID recommendation_id
        +UUID match_id
        +UUID trigger_event_uuid
        +RecommendationStatus status
        +String recommendation_text
        +String model_name
        +Int32 ttft_ms
        +Int32 total_latency_ms
        +ISODate created_at
    }

    matches "1" --> "0..*" telemetry_frames : match_id
    matches "1" --> "0..*" tactical_events : match_id
    matches "1" --> "0..*" tactical_recommendations : match_id
    tactical_events "1" --> "0..1" tactical_recommendations : trigger_event_uuid
    telemetry_frames *-- "1" Point2D : embeds
    telemetry_frames *-- "1..22" PlayerVector : embeds
    tactical_events *-- "1" EventMetrics : embeds
```

### Реляційна схема локального буфера Android SQLite / Room (ERD, 3NF)

```mermaid
erDiagram
    local_matches ||--o{ offline_events_queue : "buffers_events"
    local_matches ||--o{ cached_recommendations : "caches_advice"

    local_matches {
        TEXT match_id PK "UUID v4 матчу"
        TEXT home_team "Назва команди господарів"
        TEXT away_team "Назва команди гостей"
        TEXT status "SCHEDULED / LIVE / FINISHED"
        INTEGER updated_at "Unix epoch ms (UTC)"
    }

    offline_events_queue {
        TEXT event_uuid PK "UUID v4 для ідемпотентності"
        TEXT match_id FK "Посилання на local_matches"
        TEXT event_type "Тип тактичної події"
        TEXT severity "LOW / MEDIUM / HIGH"
        TEXT payload_json "Серіалізований EventMetrics"
        TEXT sync_status "PENDING / SYNCED / FAILED"
        INTEGER retry_count "Лічильник спроб відправки"
        INTEGER occurred_at "Unix epoch ms (UTC)"
        INTEGER created_at "Unix epoch ms (UTC)"
    }

    cached_recommendations {
        TEXT recommendation_id PK "UUID v4 рекомендації"
        TEXT match_id FK "Посилання на local_matches"
        TEXT trigger_event_uuid "UUID події-тригера"
        TEXT status "PENDING / COMPLETED / FALLBACK_TIMEOUT"
        TEXT recommendation_text "Текст тактичної поради"
        INTEGER created_at "Unix epoch ms (UTC)"
    }
```

### Специфікація сутностей та план індексування

| Колекція / Таблиця | Ключові поля та обмеження | План індексування (2026) | Призначення індексу та трасування вимог |
| :--- | :--- | :--- | :--- |
| `users` | `user_id` (UUID), `username` (UNIQUE), `role` (`OPERATOR`/`COACH`), `deleted_at` | B-Tree Unique: `{username: 1}`, `{user_id: 1}` | Перевірка RBAC і `JWT` за O(log N) ([SRS-FUN-08](./srs.md#srs-fun-08), [SRS-NFR-SEC-01](./srs.md#srs-nfr-sec-01)) |
| `matches` | `match_id` (UUID), `homography_matrix` (9x Float64), `version` (Optimistic Lock), `deleted_at` | B-Tree Unique: `{match_id: 1}`; Partial: `{status: 1}` (`deleted_at: null`) | Оновлення гомографії без колізій ([SRS-FUN-04](./srs.md#srs-fun-04)) |
| `telemetry_frames` | Time-Series (`timeField: timestamp`, `metaField: match_id`), `players[1..22]` | Clustered Compound: `{match_id: 1, timestamp: -1}`; TTL 90 діб | Запис >= 300 RPS і вибірка 60 с вікна LLM < 15 мс ([SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02), [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec-02)) |
| `tactical_events` | `event_uuid` (UUID UNIQUE), `match_id` (REF), `event_type`, `severity`, `occurred_at` | B-Tree Unique: `{event_uuid: 1}`; Compound: `{match_id: 1, occurred_at: -1}` | Ідемпотентна дедуплікація офлайн-синхронізації ([SRS-FUN-10](./srs.md#srs-fun-10)) |
| `tactical_recommendations` | `recommendation_id` (UUID), `trigger_event_uuid`, `status`, `ttft_ms`, `total_latency_ms` | B-Tree Unique: `{recommendation_id: 1}`; Compound: `{match_id: 1, created_at: -1}` | Стрічка порад тренера й аудит TTFT ([SRS-FUN-07](./srs.md#srs-fun-07), [SRS-NFR-PERF-03](./srs.md#srs-nfr-perf-03)) |
| `offline_events_queue` (SQLite) | `event_uuid` (PK), `match_id` (FK), `sync_status`, `retry_count`, `occurred_at` | B-Tree: `idx_offline_sync (sync_status, occurred_at ASC)` | FIFO-ресинхронізація за <= 3 с ([SRS-NFR-REL-01](./srs.md#srs-nfr-rel-01)) |

---

## 2.5. Специфікація міжсервісних контрактів (API)

Інтерфейс RESTful-взаємодії між контейнерами `Mobile Client` (`Kotlin`, `Jetpack Compose`) та `Core Backend API` (`FastAPI`) через `Nginx Reverse Proxy` (`TLS 1.3`) специфіковано за підходом API-First у стандарті **OpenAPI 3.0.3 (YAML)**.

Деталізовану специфікацію ендпоінтів, схем валідації, `JWT Bearer` (`RS256`) та стандартизованої обробки помилок `RFC 7807` (`400`, `401`, `403`, `404`, `409`, `429`, `500`) зафіксовано у файлі [openapi.yaml](./api/openapi.yaml):
- `PUT /api/v1/matches/{match_id}/homography` — оновлення матриці гомографії 3x3 (рівно 9 коефіцієнтів) з оптимістичним блокуванням за полем `version` ([SRS-FUN-04](./srs.md#srs-fun-04), [SRS-FUN-08](./srs.md#srs-fun-08)).
- `POST /api/v1/matches/{match_id}/events/sync` — пакетна ідемпотентна синхронізація від 1 до 500 офлайн-подій із Android `SQLite` за ключем `event_uuid` ([SRS-FUN-10](./srs.md#srs-fun-10), [SRS-NFR-REL-01](./srs.md#srs-nfr-rel-01)).
- `GET /api/v1/matches/{match_id}/recommendations` — отримання хронологічної стрічки рекомендацій локальної LLM із фільтрацією за `status` ([SRS-FUN-07](./srs.md#srs-fun-07), [SRS-FUN-09](./srs.md#srs-fun-09)).

---

## 2.6. Моделювання логіки критичних вузлів

Блок-схеми алгоритмів оформлено відповідно до вимог академічного нормоконтролю ДСТУ: оператор присвоювання `:=`, булеві оператори `AND`, `OR`, `NOT` великими літерами та математичні індекси колекцій (`Detections[i]`, `Players[k]`, `Frames[0..M-1]`, `Events[i]`).

### Алгоритм 1: Обробка відеокадру, проєкція гомографії та детекція аномалії (`CV Engine Service`)

Реалізує вимоги [SRS-FUN-01](./srs.md#srs-fun-01)–[SRS-FUN-04](./srs.md#srs-fun-04), [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01), [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec-02) та публікацію в `Redis Streams` за [ADR-001](./adr/0001-choice-of-technology.md):
1. `[Термінатор/Початок]` -> `[Дані: Ввід]` `Raw_Frame`, `H[0..8]`, `Match_ID`, `Frame_Num`.
2. `[Рішення]` `Raw_Frame = NULL OR det(H) = 0`: за істинності `Dropped_Count := Dropped_Count + 1`, `Status := FRAME_SKIPPED`.
3. `[Процес]` `Detections := YOLOv8_Detect(Raw_Frame)`, `N := Length(Detections)`, `i := 0`, `k := 0`, `Players := []`.
4. `[Рішення]` цикл `i < N` з фільтром `Detections[i].conf >= 0.50 AND Detections[i].cls != UNKNOWN`, проєкцією гомографії та знеособленим `Track_ID`.
5. `[Процес + Рішення]` обчислення `Line_Gap_M`, `Compactness_M`, `Ball_Zone`; перевірка `Line_Gap_M > 18.0 OR Compactness_M > 38.0`; публікація в `Redis Streams` у межах `NOT Published AND Attempt < 3`.

```mermaid
graph TD
    A1_START(["Початок"]) --> A1_IN[/"Ввід: Raw_Frame, H[0..8], Match_ID, Frame_Num"/]
    A1_IN --> A1_CHK1{"Raw_Frame = NULL OR det(H) = 0?"}
    A1_CHK1 -- "Так" --> A1_SKIP["Dropped_Count := Dropped_Count + 1<br/>Status := FRAME_SKIPPED"]
    A1_SKIP --> A1_OUT[/"Вивід: Status, Frame_Num"/]
    A1_CHK1 -- "Ні" --> A1_DET["Detections := YOLOv8_Detect(Raw_Frame)<br/>N := Length(Detections)<br/>i := 0; k := 0; Players := []"]
    A1_DET --> A1_LOOP{"i < N?"}
    A1_LOOP -- "Так" --> A1_CONF{"Detections[i].conf >= 0.50 AND Detections[i].cls != UNKNOWN?"}
    A1_CONF -- "Так" --> A1_PROJ["Coord_2D := Project_Homography(Detections[i].bbox, H)<br/>Track_ID := Assign_Anon_TrackID(Detections[i])<br/>Players[k] := Build_Vector(Track_ID, Coord_2D)<br/>k := k + 1"]
    A1_PROJ --> A1_INC["i := i + 1"]
    A1_CONF -- "Ні" --> A1_INC
    A1_INC --> A1_LOOP
    A1_LOOP -- "Ні" --> A1_MET["Line_Gap_M := Calc_Line_Gap(Players)<br/>Compactness_M := Calc_Compactness(Players)<br/>Ball_Zone := Calc_Zone(Ball_Pos)"]
    A1_MET --> A1_ANOM{"Line_Gap_M > 18.0 OR Compactness_M > 38.0?"}
    A1_ANOM -- "Так" --> A1_EVT["Event_Type := Resolve_Anomaly(Line_Gap_M, Compactness_M)<br/>Severity := HIGH; Anomaly_Flag := TRUE"]
    A1_ANOM -- "Ні" --> A1_NOEVT["Anomaly_Flag := FALSE"]
    A1_EVT --> A1_PUB_INIT["Attempt := 0; Published := FALSE"]
    A1_NOEVT --> A1_PUB_INIT
    A1_PUB_INIT --> A1_PUB_LOOP{"NOT Published AND Attempt < 3?"}
    A1_PUB_LOOP -- "Так" --> A1_PUB_TRY["Published := Redis_XADD(Match_ID, Frame_Num, Players, Anomaly_Flag)<br/>Attempt := Attempt + 1"]
    A1_PUB_TRY --> A1_PUB_LOOP
    A1_PUB_LOOP -- "Ні" --> A1_PUB_RES{"Published = TRUE?"}
    A1_PUB_RES -- "Так" --> A1_OK["Status := FRAME_PROCESSED"]
    A1_PUB_RES -- "Ні" --> A1_ERR["Log_Metric(redis_publish_errors)<br/>Status := BROKER_UNAVAILABLE"]
    A1_OK --> A1_OUT
    A1_ERR --> A1_OUT
    A1_OUT --> A1_END(["Кінець"])
```

### Алгоритм 2: Асинхронна оркестрація локального інференсу LLM із `Circuit Breaker` (`Tactical LLM Orchestrator`)

Реалізує вимоги [SRS-FUN-07](./srs.md#srs-fun-07) та [SRS-NFR-PERF-03](./srs.md#srs-nfr-perf-03) із захистом від перевантаження GPU та таймаутом `Timeout_Ms := 5000`:
1. `[Термінатор/Початок]` -> `[Дані: Ввід]` `Match_ID`, `Trigger_Event_UUID`, `CB_State`, `CB_Failures`, `CB_Opened_At`.
2. `[Рішення]` перевірка `Circuit Breaker`: `CB_State = OPEN AND (Now_Ms - CB_Opened_At) < 30000` (миттєвий `FALLBACK_TIMEOUT`).
3. `[Процес + Рішення]` вибірка 60-секундного вікна `Frames := Mongo_Query_Window(Match_ID, 60)` і перевірка `M = 0 OR Frames = NULL`.
4. `[Процес + Рішення]` виклик `Ollama_Generate_Async(Prompt_JSON, Timeout_Ms)`, перевірка `Resp.error = NULL AND Resp.text != EMPTY AND Total_Ms <= Timeout_Ms`, оновлення лічильника `CB_Failures` (`CB_Failures >= 3` -> `CB_State := OPEN`), запис у `MongoDB` і розсилка у `WebSocket Connection Hub`.

```mermaid
graph TD
    A2_START(["Початок"]) --> A2_IN[/"Ввід: Match_ID, Trigger_Event_UUID, CB_State, CB_Failures, CB_Opened_At"/]
    A2_IN --> A2_INIT["Rec_ID := Generate_UUIDv4()<br/>Status := PENDING; Timeout_Ms := 5000<br/>TTFT_Ms := 0; Total_Ms := 0"]
    A2_INIT --> A2_CB{"CB_State = OPEN AND (Now_Ms - CB_Opened_At) < 30000?"}
    A2_CB -- "Так" --> A2_FB_CB["Status := FALLBACK_TIMEOUT<br/>Rec_Text := Fallback_Rule_Advice(Trigger_Event_UUID)"]
    A2_CB -- "Ні" --> A2_CTX["Frames := Mongo_Query_Window(Match_ID, 60)<br/>M := Length(Frames)"]
    A2_CTX --> A2_EMPTY{"M = 0 OR Frames = NULL?"}
    A2_EMPTY -- "Так" --> A2_FB_EMPTY["Status := FALLBACK_TIMEOUT<br/>Rec_Text := INSUFFICIENT_TELEMETRY"]
    A2_EMPTY -- "Ні" --> A2_CALL["Prompt_JSON := Aggregate_Context(Frames[0..M-1], Trigger_Event_UUID)<br/>Start_Ms := Now_Ms<br/>Resp := Ollama_Generate_Async(Prompt_JSON, Timeout_Ms)<br/>Total_Ms := Now_Ms - Start_Ms; TTFT_Ms := Resp.ttft_ms"]
    A2_CALL --> A2_OK{"Resp.error = NULL AND Resp.text != EMPTY AND Total_Ms <= Timeout_Ms?"}
    A2_OK -- "Так" --> A2_SUCC["Status := COMPLETED<br/>Rec_Text := Sanitize(Resp.text)<br/>CB_Failures := 0; CB_State := CLOSED"]
    A2_OK -- "Ні" --> A2_FAIL["CB_Failures:= CB_Failures + 1<br/>Status := FALLBACK_TIMEOUT<br/>Rec_Text := Fallback_Rule_Advice(Trigger_Event_UUID)"]
    A2_FAIL --> A2_TRIP{"CB_Failures >= 3?"}
    A2_TRIP -- "Так" --> A2_OPEN["CB_State := OPEN<br/>CB_Opened_At := Now_Ms"]
    A2_TRIP -- "Ні" --> A2_SAVE["Mongo_Insert_Recommendation(Rec_ID, Match_ID, Trigger_Event_UUID, Status, Rec_Text, TTFT_Ms, Total_Ms)"]
    A2_OPEN --> A2_SAVE
    A2_SUCC --> A2_SAVE
    A2_FB_CB --> A2_SAVE
    A2_FB_EMPTY --> A2_SAVE
    A2_SAVE --> A2_WS["WS_Hub_Broadcast(Match_ID, Rec_ID, Status, Rec_Text)"]
    A2_WS --> A2_OUT[/"Вивід: Rec_ID, Status, TTFT_Ms, Total_Ms"/]
    A2_OUT --> A2_END(["Кінець"])
```

### Алгоритм 3: Ідемпотентна пакетна синхронізація офлайн-подій із Android `SQLite` (`Offline Sync Service`)

Реалізує ендпоінт `POST /api/v1/matches/{match_id}/events/sync` ([openapi.yaml](./api/openapi.yaml)) та вимоги [SRS-FUN-10](./srs.md#srs-fun-10) і [SRS-NFR-REL-01](./srs.md#srs-nfr-rel-01):
1. `[Термінатор/Початок]` -> `[Дані: Ввід]` `Match_ID`, `Events[0..N-1]`, `N`.
2. `[Рішення]` перевірка меж контракту `N < 1 OR N > 500 OR NOT Match_Exists(Match_ID)` із формуванням `RFC 7807` (`400`/`404`).
3. `[Рішення]` цикл `i < N`: перевірка дубліката `Mongo_Exists_Event(Events[i].event_uuid) = TRUE`; для нових подій запис у межах `NOT Written AND Attempt < 3` із захистом від зациклення.

```mermaid
graph TD
    A3_START(["Початок"]) --> A3_IN[/"Ввід: Match_ID, Events[0..N-1], N"/]
    A3_IN --> A3_VAL{"N < 1 OR N > 500 OR NOT Match_Exists(Match_ID)?"}
    A3_VAL -- "Так" --> A3_ERR4XX["HTTP_Status := Resolve_400_Or_404(N, Match_ID)<br/>Payload := Build_RFC7807(HTTP_Status)"]
    A3_ERR4XX --> A3_OUT_ERR[/"Вивід: HTTP_Status, Payload"/]
    A3_OUT_ERR --> A3_END(["Кінець"])
    A3_VAL -- "Ні" --> A3_INIT["Synced_UUIDs := []; Duplicate_UUIDs := []<br/>i := 0; s := 0; d := 0"]
    A3_INIT --> A3_LOOP{"i < N?"}
    A3_LOOP -- "Так" --> A3_DUP{"Mongo_Exists_Event(Events[i].event_uuid) = TRUE?"}
    A3_DUP -- "Так" --> A3_ADD_DUP["Duplicate_UUIDs[d] := Events[i].event_uuid<br/>d := d + 1"]
    A3_ADD_DUP --> A3_INC["i := i + 1"]
    A3_DUP -- "Ні" --> A3_INS_INIT["Attempt := 0; Written := FALSE"]
    A3_INS_INIT --> A3_RETRY{"NOT Written AND Attempt < 3?"}
    A3_RETRY -- "Так" --> A3_INS["Written := Mongo_Insert_Event(Match_ID, Events[i])<br/>Attempt := Attempt + 1"]
    A3_INS --> A3_RETRY
    A3_RETRY -- "Ні" --> A3_WR_CHK{"Written = TRUE?"}
    A3_WR_CHK -- "Так" --> A3_ADD_SYNC["Synced_UUIDs[s] := Events[i].event_uuid<br/>s := s + 1"]
    A3_ADD_SYNC --> A3_INC
    A3_WR_CHK -- "Ні" --> A3_ERR500["HTTP_Status := 500<br/>Payload := Build_RFC7807(500, Events[i].event_uuid)"]
    A3_ERR500 --> A3_OUT_ERR
    A3_INC --> A3_LOOP
    A3_LOOP -- "Ні" --> A3_DONE["HTTP_Status := 200<br/>Synced_At := Now_UTC()"]
    A3_DONE --> A3_OUT_OK[/"Вивід: HTTP_Status, Synced_UUIDs, Duplicate_UUIDs, Synced_At"/]
    A3_OUT_OK --> A3_END
```

---

## 2.7. Інтеграційний аудит та верифікація цілісності доменів

### Production Readiness Report

**Статус аудиту:** `APPROVED — READY FOR IMPLEMENTATION`  
**Критичні блокери (Showstoppers):** `0`  
**Консистентність типів та інваріантів:** `100%`

| Перевірений контур | Перехресна верифікація типів та інваріантів | Статус |
| :--- | :--- | :--- |
| **API <-> MongoDB (`matches`)** | `PUT /matches/{match_id}/homography`: `match_id (UUID)`, `homography_matrix (9x Float64)`, `field_length_m (90..120)`, `field_width_m (45..90)`, `version (Int32 Optimistic Lock, HTTP 409)` повністю збігаються | OK |
| **API <-> MongoDB / SQLite (`events`)** | `POST /matches/{match_id}/events/sync`: `event_uuid (UUID UNIQUE / TEXT PK)`, ENUM `EventType`/`EventSource`/`EventSeverity` ідентичні; детермінований мапінг `SQLite (Unix ms + payload_json)` -> `OpenAPI (ISO 8601 + EventMetrics)` | OK |
| **API <-> MongoDB / SQLite (`recommendations`)** | `GET /matches/{match_id}/recommendations`: `recommendation_id`, `trigger_event_uuid`, ENUM `RecommendationStatus (PENDING / COMPLETED / FALLBACK_TIMEOUT)`, `ttft_ms`, `total_latency_ms` повністю узгоджені | OK |
| **Logic <-> API / Data (Алгоритми 1–3)** | `H[0..8]` відповідає `homography_matrix`; `Frames[0..M-1]` використовує Time-Series індекс `{match_id: 1, timestamp: -1}`; межа пакету `N < 1 OR N > 500` узгоджена з `minItems: 1 / maxItems: 500`; статуси `FALLBACK_TIMEOUT` і `RFC 7807` уніфіковані | OK |

**Висновок:** архітектурні специфікації Розділу 2 (C4, ADR-001, моделі даних, OpenAPI 3.0.3 та критичні алгоритми) не містять інтеграційних конфліктів і готові до етапу програмної реалізації (Розділ 3).