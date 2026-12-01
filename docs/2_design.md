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