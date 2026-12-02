# РОЗДІЛ 2. ОБҐРУНТУВАННЯ АРХІТЕКТУРНИХ РІШЕНЬ ТА ПРОЄКТУВАННЯ СИСТЕМИ

## 2.1. Обґрунтування архітектурного стилю та патернів проєктування

### Глобальний архітектурний стиль (Макрорівень)

Архітектурний каркас системи підтримки тактичних рішень (Tactical DSS) побудовано на поєднанні **подієво-керованої контейнерної архітектури на периферійному вузлі (Edge Event-Driven Container Architecture)** та стратегії **Offline-First** на стороні мобільного клієнта. Вибір саме такого гібридного макро-стилю зумовлений конфліктом між високочастотним відеопотоком комп'ютерного зору та високою затримкою генерації локальної великої мовної моделі за жорстких апаратних обмежень (`VRAM <= 8 ГБ`, відсутність зовнішнього інтернет-каналу).

Альтернативні макро-стилі не задовольняють вимоги специфікації [SRS](./srs.md):

- **Класичний синхронний моноліт** об'єднує конвеєр `OpenCV` + `YOLOv8`, REST/WebSocket-сервер і виклики `Ollama` в одному процесі. За таких умов тривалість інференсу LLM (до 5000 мс) або блокуючі операції запису в БД спричиняють вичерпання пулу потоків і гарантовану втрату кадрів відеопотоку, що порушує `SRS-NFR-PERF-01` (`>= 25–30 FPS`, `p95 CV Latency <= 45 мс`) та `SRS-NFR-PERF-03` (`0 dropped frames`).
- **Повноцінна розподілена мікросервісна архітектура з оркестрацією Kubernetes та Apache Kafka** створює надлишковий інфраструктурний overhead: лише JVM-вузол `Kafka` потребує 1.5–2 ГБ `RAM`, а додаткові мережеві хопи й серіалізація між десятком дрібних сервісів ускладнюють деплой на одному портативному Edge-вузлі та погіршують бюджет затримки `p95 WebSocket Latency <= 100 мс`.

Натомість спроєктована контейнерна декомпозиція (C4 Level 2) розділяє систему на 6 ізольованих серверних контейнерів у локальній Docker-мережі (`Nginx`, `CV Engine Service`, `Redis Streams`, `Core Backend API`, `Ollama`, `MongoDB 7.0`) та 2 клієнтські контейнери (`Mobile Client`, `SQLite / Room`):

- **Фізична ізоляція потоків (Decoupled Telemetry):** впровадження легкового брокера `Redis Streams` (`~30–60 МБ RAM`, `p95 < 2 мс`, зафіксовано в [ADR-001](./adr/0001-choice-of-technology.md)) розриває синхронну залежність між `CV Engine` та `Core Backend API` із нульовою втратою кадрів (`0 dropped frames`).
- **Асинхронний ввід-вивід і масштабованість:** ядро `Core Backend API` (`Python 3.13`, `FastAPI`, `asyncio`, `Uvicorn`) обробляє потокові запити на основі неблокуючого циклу подій (Event Loop), забезпечуючи `>= 300 RPS` (`SRS-NFR-PERF-02`) та `>= 50` одночасних `WSS`-сесій (`SRS-NFR-SCAL-01`).
- **Автономність та FinOps-ефективність:** виконання `YOLOv8` і 4-bit квантизованої LLM (`Ollama`, `GGUF`) локально на Edge-вузлі усуває залежність від інтернету та змінні хмарні витрати (`FinOps = 0 USD/міс`).

### Патерни проєктування мікрорівня (Рівень коду)

Внутрішню будову контейнера `Core Backend API` (C4 Level 3) організовано за принципами **Clean Architecture** та **SOLID**:

- **Полегшений CQRS (Logical Command/Query Segregation):** розділено потік високочастотного запису 30 FPS із `Redis Streams` у Time-Series колекцію `telemetry_frames` та потік аналітичних вибірок 60-секундного вікна по індексу `{match_id: 1, timestamp: -1}` без розгортання другої БД.
- **Repository та Dependency Inversion (DI):** доменні сервіси залежать виключно від абстрактних контрактів `ITelemetryRepository` та `ILLMClient`, а не від драйверів `Motor Async` чи `HTTPX`.
- **Observer (In-Process Event Dispatch):** ізолює доменні сервіси від деталей керування сокетами у `WebSocket Connection Hub`.
- **Circuit Breaker та Timeout Guard:** реалізований в `Ollama Async Client` (`Timeout_Ms := 5000`, поріг 3 відмови -> `OPEN` на 30 с), перемикаючи деградовану LLM у статус `FALLBACK_TIMEOUT`.
- **Optimistic Locking та Idempotency Key:** контроль версії `version` (`HTTP 409 Conflict`) при оновленні гомографії та унікальний ключ `event_uuid (UUID v4)` для дедуплікації офлайн-подій.

### Аналіз архітектурних ризиків та механізми їх компенсації

- **Single Point of Failure (SPOF):** компенсується `restart: unless-stopped` у `Docker Compose` (`>= 99.5%`), реконектом із `exponential backoff`, бекапами `mongodump` (`RPO <= 15 хв`) та буферизацією у `SQLite` (`<= 3 с` ресинхронізації).
- **Eventual Consistency при розриві Wi-Fi:** компенсується FIFO-чергою `idx_offline_sync` та ідемпотентним ендпоінтом `POST /api/v1/matches/{match_id}/events/sync`.
- **Конкуренція за GPU VRAM (`YOLOv8` vs `Ollama`):** компенсується 4-bit квантизацією `GGUF`, лімітом `VRAM <= 8 ГБ` (`SRS-NFR-INFRA-01`) та моніторингом `Prometheus` кожні 5 с.

Повне обґрунтування вибору брокера подій зафіксовано в [ADR-001](./adr/0001-choice-of-technology.md).

---

## 2.2. Контекстне та контейнерне моделювання системи (C4 Model: Levels 1–2)

### Діаграма системного контексту (C4 Level 1)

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

### Діаграма контейнерів (C4 Level 2)

```mermaid
C4Container
    title Container Diagram (C4 Level 2) - Tactical DSS (Edge Platform)

    Person(operator, "Оператор-аналітик", "Калібрування гомографії та ручні тригери")
    Person(coach, "Тренерський штаб", "Перегляд 2D-радара та тактичних рекомендацій")
    System_Ext(camera, "Оптичний сенсор", "IP-камера 1080p / 30 FPS")
    System_Ext(monitoring, "Observability Stack", "Prometheus + Grafana")

    System_Boundary(client_device, "Android Mobile Device (Offline-First)") {
        Container(mobile_app, "Mobile Client", "Kotlin, Jetpack Compose", "2D-радар реального часу, панель маркерів, калібрування")
        ContainerDb(sqlite_db, "Local Offline Storage", "SQLite / Room (3NF)", "Офлайн-черга подій (FIFO) та кеш рекомендацій")
    }

    System_Boundary(edge_node, "Edge Server Node (Docker Compose Local Network)") {
        Container(nginx_gw, "Reverse Proxy & Gateway", "Nginx", "Термінація TLS 1.3, Rate Limiting (60 req/min), Max Body Size, CORS")
        Container(cv_engine, "CV Engine Service", "Python 3.13, OpenCV, YOLOv8", "Детекція гравців/м'яча (30 FPS), проєкція гомографії, анонімізація Track ID")
        ContainerQueue(redis_bus, "Event Broker", "Redis Streams", "Decoupled Telemetry (XADD MAXLEN ~ 10000, Consumer Groups)")
        Container(core_api, "Core Backend API", "Python 3.13, FastAPI, asyncio", "REST API, WebSocket Hub, легкий CQRS, Offline Sync, LLM Orchestrator")
        Container(ollama_llm, "Local LLM Server", "Ollama (4-bit GGUF)", "Локальна генерація тактичних рекомендацій (TTFT <= 800 мс)")
        ContainerDb(mongo_db, "Telemetry Database", "MongoDB 7.0", "Time-Series кадри, матчі, події та рекомендації")
    }

    Rel(operator, mobile_app, "Взаємодіє через UI", "Android Touch UI")
    Rel(coach, mobile_app, "Переглядає 2D-радар і поради", "Android Touch UI")
    Rel(mobile_app, sqlite_db, "Буферизує події та кешує поради", "Room / SQLite JDBC")
    Rel(mobile_app, nginx_gw, "Виконує REST-запити та підписку на стрім", "HTTPS (TLS 1.3) + WSS (JWT RS256)")
    Rel(nginx_gw, core_api, "Проксіює авторизований трафік", "HTTP/1.1 + WS")

    Rel(camera, cv_engine, "Подає відеопотік", "RTSP / H.264 або File I/O")
    Rel(cv_engine, redis_bus, "Публікує 2D-координати та аномалії", "TCP / RESP3 (XADD)")
    Rel(redis_bus, core_api, "Доставляє потік телеметрії", "TCP / RESP3 (Consumer Groups)")
    Rel(core_api, redis_bus, "Публікує оновлення гомографії", "TCP / RESP3 (HOMOGRAPHY_UPDATED)")
    Rel(core_api, mongo_db, "Зберігає й читає телеметрію, події, поради", "TCP / Motor Async")
    Rel(core_api, ollama_llm, "Асинхронно запитує тактичну пораду", "HTTP / REST JSON (Timeout 5s)")

    Rel(monitoring, core_api, "Збирає метрики API, WS, LLM", "HTTP / OpenMetrics (/metrics, 5s)")
    Rel(monitoring, cv_engine, "Збирає метрики FPS, CV Latency, VRAM", "HTTP / OpenMetrics (5s)")
```

---

## 2.3. Компонентне моделювання та опис серверного ядра (C4 Model: Level 3)

### Діаграма компонентів (`Core Backend API`)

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

### Текстова експлікація взаємодії рівнів серверного ядра

Внутрішню будову `Core Backend API` розділено на три ізольовані шари за правилом односпрямованих залежностей **Clean Architecture**:

- **Inbound Layer:** `Global Error Handler` (перехоплення винятків і маскування `stack trace` у `RFC 7807`), `JWT Auth & RBAC Guard` (верифікація `RS256`, `exp`, `role`, `club_id`), `DTO Validation Layer` (`Pydantic v2`), `REST API Controllers`, `WebSocket Connection Hub`, `Redis Stream Consumer` та `Observability Exporter` (`/metrics`).
- **Core Layer:** `Telemetry CQRS Service` (розділення запису 30 FPS та пагінованих читань), `Tactical LLM Orchestrator` (вибірка 60-секундного вікна, таймаут `5000 мс`, `Circuit Breaker`), `Offline Sync Service` (ідемпотентна дедуплікація `1..500` подій за `event_uuid`).
- **Outbound Layer:** `MongoDB Telemetry Repository` (`Motor Async`, реалізує `ITelemetryRepository`) та `Ollama Async Client` (`HTTPX Async`, реалізує `ILLMClient`).

---

## 2.4. Контур безпеки програмного рішення (Application Security)

Підсистему безпеки спроєктовано за стандартами **OWASP Top 10** та **OWASP API Security Top 10 (2023)** відповідно до [SRS-NFR-SEC-01](./srs.md) та [SRS-NFR-SEC-02](./srs.md).

### Матриця інженерних засобів захисту (AppSec Controls)

| Вектор атаки (OWASP) | Уразливий контур | Інженерний механізм захисту | Параметри та бібліотеки реалізації |
| :--- | :--- | :--- | :--- |
| **Broken Authentication (`API2:2023`)** | Автентифікація (`users`) | Хешування **`Argon2id`** із унікальною сіллю; асиметричні токени **`JWT (RS256)`** | `argon2-cffi` (`64 МБ`, `t=3`, `p=4`, `salt=16 B`); `PyJWT` (`RSA 2048-bit`, `Access TTL = 15 хв`, `Refresh TTL = 8 год`) |
| **BOLA / IDOR (`API1:2023`)** | `/matches/{match_id}/*`, `WSS` | Перевірка належності `match_id` до `club_id` суб'єкта в сервісному шарі; заборона `operator_id` у тілі запиту | Контекст `sub`, `role`, `club_id` витягується лише з підписаного `JWT`; фільтр `{match_id, club_id, deleted_at: null}` |
| **BFLA (`API5:2023`)** | Ролі `OPERATOR` та `COACH` | Декларативні `RBAC`-гарди (`FastAPI Depends`), принцип Deny-by-Default | Мутуючі `PUT /homography` та `POST /events/sync` доступні лише `OPERATOR`; для `COACH` — `HTTP 403 Forbidden` |
| **Mass Assignment (`API3:2023`)** | `REST API Controllers` | Ізоляція DTO від моделей БД і заборона неоголошених полів | `Pydantic v2`: `ConfigDict(extra="forbid", strict=True)` |
| **NoSQL Injection (`A03:2021`)** | `MongoDB Telemetry Repository` | Параметризовані BSON-запити, сувора типізація `UUID4` / `Enum`, заборона `$where` | `Motor` + `Pydantic v2` (`pattern: ^[A-Z0-9_]{2,32}$`); об'єкти з `$ne`/`$gt` відхиляються (`HTTP 400`) |
| **Brute-Force / DoS (`API4:2023`)** | `Nginx`, логін, `/events/sync` | Дворівневий `Rate Limiting`, `Max Body Size`, примусова пагінація | `Nginx`: `60 req/min`, `16 KB` / `1 MB` (`HTTP 413`); логін у `Redis`: `5 спроб / 15 хв` (`HTTP 429` + `Retry-After`) |
| **Sensitive Data & GDPR (`API9:2023`)** | `WSS`, `/metrics`, `CV Engine` | Заборона `JWT` у Query URL; блокування `/metrics` на `Nginx`; знеособлення гравців | `TLS 1.3`, зберігання лише `track_id` без біометрії, приховування `stack trace` у `Global Error Handler` |

### Захист клієнтських сесій, Audit Logging та DevSecOps

- **Android Keystore (`AES-256-GCM`):** токени в `Mobile Client` зберігаються виключно в `EncryptedSharedPreferences` із `Certificate Pinning` локального сертифіката `Nginx`.
- **Security Audit Logging (`structlog`):** структуроване JSON-логування подій автентифікації, відмов `403`/`409`/`429` і змін гомографії з маскуванням секретів (`[REDACTED]`).
- **Supply Chain & Secrets:** ізоляція секретів через **Docker Secrets** (`/run/secrets/`, `0400`); сканування залежностей і коду в CI/CD (`pip-audit`, `Bandit`, `Trivy`, `Gitleaks`).

---

## 2.5. Специфікація міжсервісних контрактів та топологія API-маршрутів

Повну специфікацію RESTful-інтерфейсу у стандарті **OpenAPI 3.0.3 (YAML)** зафіксовано у файлі [openapi.yaml](./api/openapi.yaml).

### Карта інтерфейсних маршрутів системи

| ID маршруту | Метод / Протокол | Топологічний шлях (URI) | Вхідні параметри / Payload | Призначення та Контейнер-обробник |
| :--- | :--- | :--- | :--- | :--- |
| `API-REQ-01` | `PUT` (HTTPS / REST) | `/api/v1/matches/{match_id}/homography` | Path: `match_id` (`UUID v4`); Header: `Authorization: Bearer <JWT>`; Body (`<= 16 KB`): `homography_matrix` (`Float64[9]`), `field_length_m` (`90..120`), `field_width_m` (`45..90`), `version` (`Int32 >= 1`) | Оновлення матриці гомографії з оптимістичним блокуванням (`HTTP 409`, роль `OPERATOR`). Обробник: `Nginx` -> `Core Backend API` -> `MongoDB` / `Redis Streams` |
| `API-REQ-02` | `POST` (HTTPS / REST) | `/api/v1/matches/{match_id}/events/sync` | Path: `match_id` (`UUID v4`); Header: `Authorization: Bearer <JWT>`; Body (`<= 1 MB`): `events` (`Array[1..500]` об'єктів `OfflineEventItem`) | Ідемпотентна синхронізація офлайн-подій із `SQLite` та запуск `Ollama`. Обробник: `Nginx` -> `Core Backend API` (`Offline Sync Service`) -> `MongoDB` |
| `API-REQ-03` | `GET` (HTTPS / REST) | `/api/v1/matches/{match_id}/recommendations` | Path: `match_id` (`UUID v4`); Header: `Authorization: Bearer <JWT>`; Query: `status` (optional), `limit` (`1..100`, default `20`), `offset` (`>= 0`, default `0`) | Пагінована стрічка рекомендацій LLM (`OPERATOR` / `COACH`). Обробник: `Nginx` -> `Core Backend API` (`Telemetry CQRS Service`) -> `MongoDB` |
| `API-WS-01` | `WSS` (WebSocket / TLS 1.3) | `/ws/v1/matches/{match_id}/stream` | Path: `match_id` (`UUID v4`); Handshake Header: `Authorization: Bearer <JWT>`; Outbound Frame (`<= 8 KB`, 25–30 Гц) | Дуплексна трансляція 2D-радара та порад (`>= 50` сесій). Обробник: `Nginx` -> `Core Backend API` (`WebSocket Connection Hub`) |
| `API-OBS-01` | `GET` (HTTP Internal) | `/metrics` | Без параметрів; доступ лише в Docker-мережі `172.20.0.0/16` (заблоковано на `Nginx`) | Експорт метрик `CV Latency`, `API RPS`, `LLM TTFT`, `VRAM` (5 с). Обробник: `Core Backend API` -> `Prometheus` |

### Наскрізні потоки даних (Data Flows) та мережеві обмеження

- **Data Flow 1 (`API-REQ-01`):** `Mobile Client` (`JSON <= 16 KB`) -> `Nginx` (`TLS 1.3`, `client_max_body_size 16k`, `60 req/min`) -> `JWT Auth & RBAC Guard` (`RS256`, `OPERATOR`, `club_id`) -> `Pydantic v2` -> перевірка `abs(det(H)) >= 1e-9` -> атомарний `findOneAndUpdate` (`MongoDB.matches`) -> `XADD HOMOGRAPHY_UPDATED` (`Redis Streams`) -> гаряче оновлення `CV Engine` + `HTTP 200 OK`.
- **Data Flow 2 (`API-REQ-02` + `API-WS-01`):** `SQLite` (`idx_offline_sync`) -> `SyncWorker` (`JSON <= 1 MB`, `1..500` записів) -> `Nginx` (`client_max_body_size 1m`) -> `Offline Sync Service` (дедуплікація за `{event_uuid: 1}`) -> `MongoDB.tactical_events` + `HTTP 200 OK` -> фоновий `Tactical LLM Orchestrator` (60 с вікно `telemetry_frames` -> `Ollama`, `Timeout 5000 мс`) -> `MongoDB.tactical_recommendations` -> розсилка `WSS` (`API-WS-01`, `p95 <= 100 мс`).
- **Мережеві інваріанти:** `Max Body Size` (`16 KB` / `1 MB` -> `HTTP 413`), примусова пагінація (`limit 1..100`, `offset >= 0`), суворий `CORS` (`https://edge.tactical-dss.local`, без `*`), `Rate Limiting` (`60 req/min`, `HTTP 429` + `Retry-After`) та повна заборона `JWT` у Query-параметрах URL.

---

## 2.6. Моделювання користувацького досвіду та транзакційних сценаріїв (Use Cases)

### Графічна діаграма прецедентів (UML Use Case Diagram — StarUML)

Діаграму прецедентів спроєктовано в CASE-інструменті StarUML (`docs/assets/use_case_tactical_dss.png`) із чіткими межами системи `Tactical DSS (Edge Platform)`, ієрархією ролей (`Generalization`), обов'язковою авторизацією (`<<include>>`) та обробкою конфліктів і збоїв (`<<extend>>`).

![UML Use Case Diagram - Tactical DSS](./assets/use_case_tactical_dss.png)

### Специфікація UC-01: Калібрувати матрицю гомографії футбольного поля

- **Первинний Актор:** Оператор-аналітик (`OPERATOR`) | **Вторинні Актори:** `CV Engine Service`, `Prometheus`
- **Preconditions (Продуктові):** активний `JWT RS256` (`OPERATOR`), відкрито екран калібрування матчу (`SCHEDULED`/`LIVE`), розставлено 4 опорні точки та введено габарити поля.
- **Preconditions (Технічні):** активні локальний Wi-Fi, `Nginx (TLS 1.3)`, `Core Backend API (/health = 200)`, документ у `MongoDB.matches` (`deleted_at = null`), `Redis Streams` та `CV Engine`.

| Крок | Дія Актора | Реакція та відповідь системи |
| :--- | :--- | :--- |
| 1 | Оператор підтверджує 4 опорні точки й габарити поля (`field_length_m`, `field_width_m`). | `Mobile Client` обчислює масив `Float64[9]` і надсилає `HTTPS PUT /api/v1/matches/{match_id}/homography` із `Bearer <JWT>` і полем `version`. |
| 2 | Очікує підтвердження операції. | `Nginx` термінує `TLS 1.3`, перевіряє `client_max_body_size 16k` та `Rate Limiting (60 req/min)` і проксіює запит. |
| 3 | — | `JWT Auth & RBAC Guard` перевіряє `RS256`, `exp`, роль `OPERATOR` і `club_id`; `Pydantic v2` валідує `HomographyUpdateRequest` (`extra="forbid"`). |
| 4 | — | Сервіс перевіряє `abs(det(H)) >= 1e-9` та виконує атомарний `findOneAndUpdate({match_id, version: req.version, deleted_at: null}, {$set: {...}, $inc: {version: 1}})` у `MongoDB.matches`. |
| 5 | — | `Core Backend API` публікує `HOMOGRAPHY_UPDATED` у `Redis Streams` (`XADD`) для `CV Engine` і оновлює метрику `Prometheus`. |
| 6 | Оператор бачить оновлену сітку на 2D-радарі. | Сервер повертає `HTTP 200 OK` (`HomographyUpdateResponse`); клієнт оновлює `version` у `SQLite.local_matches`. |

- **Postconditions:** у `MongoDB.matches` збережено нову матрицю й `version := version + 1`; `CV Engine` застосував `H[0..8]` (похибка `<= 0.5 м`); оновлено `SQLite.local_matches`.
- **Alternative Flow `AF-01A` (Старт: Крок 4 -> Повернення: Крок 1):** конкурентна зміна іншим оператором -> `findOneAndUpdate` не знаходить `version` -> `HTTP 409 Conflict` (`RFC 7807`) -> клієнт оновлює метадані матчу й оператор повторює збереження.
- **Alternative Flow `AF-01B` (Старт: Крок 4 -> Повернення: Крок 1):** колінеарні точки (`|det(H)| < 1e-9`) -> `HTTP 400 Bad Request` (`RFC 7807`) без запису в БД -> оператор коригує опорні точки.
- **Exception Flow `EF-01A` (Збій `Redis Streams` після запису в `MongoDB`):** 3 спроби `XADD` із `exponential backoff` (200 / 500 / 1000 мс) неуспішні -> компенсуючий **Rollback** у `MongoDB.matches` до `prev_homography_matrix`, інкремент `redis_publish_errors`, відповідь `HTTP 500` (`RFC 7807`) і повідомлення користувачу про скасування змін.

### Специфікація UC-02: Фіксувати тактичну подію, синхронізувати офлайн-буфер та отримати рекомендацію LLM

- **Первинний Актор:** Оператор-аналітик / Тренерський штаб | **Вторинні Актори:** `Ollama`, `Prometheus`
- **Preconditions (Продуктові):** активні `JWT RS256` (`OPERATOR`, `COACH`), матч у статусі `LIVE`, відкрито панель тактичних маркерів.
- **Preconditions (Технічні):** ініціалізовано `SQLite / Room` (`idx_offline_sync`), у `MongoDB.telemetry_frames` є `>= 1` кадр за останні 60 с, активний індекс `{event_uuid: 1}`, `Ollama` завантажив 4-bit модель (`VRAM <= 8 ГБ`), `CB_State = CLOSED`, активна `WSS`-сесія тренера.

| Крок | Дія Актора | Реакція та відповідь системи |
| :--- | :--- | :--- |
| 1 | Оператор фіксує ручну тактичну подію (`MANUAL_PRESSING`, `HIGH`). | `Mobile Client` генерує `event_uuid (UUID v4)` та зберігає запис у `SQLite.offline_events_queue` зі статусом `sync_status := 'PENDING'`. |
| 2 | Продовжує роботу без блокування UI. | `SyncWorker` вибирає до 500 записів (`idx_offline_sync`), конвертує `Unix ms` -> `ISO 8601` і надсилає `HTTPS POST /api/v1/matches/{match_id}/events/sync`. |
| 3 | — | `Nginx` (`TLS 1.3`, `1 MB`, `Rate Limiting`), `JWT Auth & RBAC Guard` (`OPERATOR`, `club_id`) і `Pydantic v2` (`1..500`, regex `ball_zone`) валідують пакет. |
| 4 | — | `Offline Sync Service` звіряє кожен `event_uuid` за індексом `{event_uuid: 1}`, вставляє нові записи в `MongoDB.tactical_events` і повертає `HTTP 200 OK` (`synced_uuids`, `duplicate_uuids`). |
| 5 | — | Клієнт переводить записи в `SQLite` у `SYNCED`; сервер асинхронно запускає `Tactical LLM Orchestrator` без блокування 30 FPS. |
| 6 | — | Оркестратор читає 60 с вікно з `telemetry_frames` (`{match_id: 1, timestamp: -1}`) і викликає `Ollama Async Client` (`Timeout_Ms := 5000`, `TTFT <= 800 мс`). |
| 7 | Тренер читає рекомендацію на 2D-радарі. | Документ (`COMPLETED`, `ttft_ms`, `total_latency_ms`) зберігається в `MongoDB.tactical_recommendations` і транслюється в `WSS` (`API-WS-01`); клієнт кешує пораду в `SQLite`. |

- **Postconditions:** подія збережена в `MongoDB.tactical_events`, статус у `SQLite` — `SYNCED`, рекомендація (`COMPLETED`) збережена на сервері та закешована на клієнті.
- **Alternative Flow `AF-02A` (Старт: Крок 4 -> Повернення: Крок 5):** повторна відправка вже існуючого `event_uuid` -> дедуплікація у `duplicate_uuids`, `HTTP 200 OK` без повторного виклику LLM.
- **Alternative Flow `AF-02B` (Старт: Крок 4 -> Повернення: Крок 1):** `match_id` не існує або `FINISHED` -> `HTTP 404/400` (`RFC 7807`), переведення записів у `SQLite` у статус `FAILED` для припинення ретраїв.
- **Exception Flow `EF-02A` (Втрата Wi-Fi на Кроці 2):** запис лишається в `SQLite` (`PENDING`, `retry_count := retry_count + 1`), UI показує банер «Офлайн-режим»; після відновлення мережі `WorkManager` автоматично вивантажує чергу FIFO за `<= 3 с`.
- **Exception Flow `EF-02B` (Таймаут `Ollama > 5000 мс` або `CB_State = OPEN`):** примусове закриття запиту, `CB_Failures := CB_Failures + 1` (`>= 3` -> `OPEN` на 30 с), формування `Fallback_Rule_Advice`, запис зі статусом `FALLBACK_TIMEOUT` і розсилка у `WSS` без втрати кадрів (`0 dropped frames`).

---

## 2.7. Проєктування моделей даних (ERD / NoSQL Schema) та логіки критичних вузлів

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

| Колекція / Таблиця | Ключові поля та обмеження | План індексування (2026) | Призначення індексу та вплив на Latency |
| :--- | :--- | :--- | :--- |
| `users` | `user_id` (UUID), `username` (UNIQUE), `role`, `deleted_at` | B-Tree Unique: `{username: 1}`, `{user_id: 1}` | Перевірка RBAC і `JWT` за O(log N) (`< 2 мс`) |
| `matches` | `match_id` (UUID), `homography_matrix` (9x Float64), `version`, `deleted_at` | B-Tree Unique: `{match_id: 1}`; Partial: `{status: 1}` (`deleted_at: null`) | Оновлення гомографії без колізій (`HTTP 409`) |
| `telemetry_frames` | Time-Series (`timeField: timestamp`, `metaField: match_id`), `players[1..22]` | Clustered Compound: `{match_id: 1, timestamp: -1}`; TTL 90 діб | Запис `>= 300 RPS` і вибірка 60 с вікна LLM `< 15 мс` |
| `tactical_events` | `event_uuid` (UUID UNIQUE), `match_id`, `event_type`, `severity`, `occurred_at` | B-Tree Unique: `{event_uuid: 1}`; Compound: `{match_id: 1, occurred_at: -1}` | Ідемпотентна дедуплікація офлайн-синхронізації |
| `tactical_recommendations` | `recommendation_id` (UUID), `trigger_event_uuid`, `status`, `ttft_ms` | B-Tree Unique: `{recommendation_id: 1}`; Compound: `{match_id: 1, created_at: -1}` | Пагінована стрічка порад і аудит TTFT |
| `offline_events_queue` (SQLite) | `event_uuid` (PK), `match_id` (FK), `sync_status`, `retry_count`, `occurred_at` | B-Tree: `idx_offline_sync (sync_status, occurred_at ASC)` | FIFO-ресинхронізація за `<= 3 с` |

### Моделювання логіки критичних вузлів системи (Нормоконтроль ДСТУ)

#### Алгоритм 1: Обробка відеокадру, проєкція гомографії та детекція аномалії (`CV Engine Service`)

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

#### Алгоритм 2: Асинхронна оркестрація локального інференсу LLM із `Circuit Breaker` (`Tactical LLM Orchestrator`)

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
    A2_OK -- "Ні" --> A2_FAIL["CB_Failures := CB_Failures + 1<br/>Status := FALLBACK_TIMEOUT<br/>Rec_Text := Fallback_Rule_Advice(Trigger_Event_UUID)"]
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

#### Алгоритм 3: Ідемпотентна пакетна синхронізація офлайн-подій із Android `SQLite` (`Offline Sync Service`)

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

## 2.8. Інтеграційний аудит та висновок про готовність архітектури до реалізації

### Production Readiness Report

- **Статус аудиту:** `APPROVED — READY FOR IMPLEMENTATION`
- **Критичні блокери (Showstoppers):** `0`
- **Консистентність типів та інваріантів:** `100%`

| Перевірений контур | Перехресна верифікація типів та інваріантів | Статус |
| :--- | :--- | :--- |
| **API <-> MongoDB (`matches`)** | `PUT /matches/{match_id}/homography`: `match_id (UUID)`, `homography_matrix (9x Float64)`, `field_length_m (90..120)`, `field_width_m (45..90)`, `version (Int32 Optimistic Lock, HTTP 409)` | OK |
| **API <-> MongoDB / SQLite (`events`)** | `POST /matches/{match_id}/events/sync`: `event_uuid (UUID UNIQUE / TEXT PK)`, ENUM `EventType`/`EventSource`/`EventSeverity`; детермінований мапінг `SQLite (Unix ms + payload_json)` -> `OpenAPI (ISO 8601 + EventMetrics)` | OK |
| **API <-> MongoDB / SQLite (`recommendations`)** | `GET /matches/{match_id}/recommendations`: `recommendation_id`, `trigger_event_uuid`, `RecommendationStatus`, `ttft_ms`, `total_latency_ms`, пагінація `limit (1..100)` + `offset (>= 0)` | OK |
| **Use Cases & Logic <-> API / Data** | `UC-01`/`UC-02` (Rollback + Circuit Breaker) та Алгоритми 1–3 (`H[0..8]`, `N < 1 OR N > 500`, `FALLBACK_TIMEOUT`, `RFC 7807`) повністю узгоджені | OK |

---

## Висновки до розділу 2

У другому розділі сформовано та верифіковано повний архітектурно-проєктний контур системи підтримки футбольних тактичних рішень у реальному часі (Tactical DSS). Обґрунтовано вибір гібридного макро-стилю **Edge Event-Driven Container Architecture + Offline-First**, зафіксовано архітектурне рішення `ADR-001` щодо брокера `Redis Streams` (`~30–60 МБ RAM`, `p95 < 2 мс`) та побудовано багаторівневі діаграми `C4 Model` (Levels 1–3), які ізолюють відеоконвеєр (`YOLOv8`, 30 FPS) від асинхронного інференсу локальної LLM (`Ollama`) у межах `VRAM <= 8 ГБ`.

На мікрорівні деталізовано будову `Core Backend API` (`FastAPI`, `Clean Architecture`) із розділенням на шари `Inbound`, `Core` та `Outbound`, специфіковано контур безпеки **Application Security** відповідно до `OWASP API Top 10` (`Argon2id`, `JWT RS256`, `RBAC`, `Pydantic v2 extra="forbid"`, захист від `BOLA/IDOR` і `NoSQL Injection`, `Android Keystore`, `Docker Secrets`), а також задокументовано карту маршрутів, `Data Flows` і контракт `OpenAPI 3.0.3`. Поведінкові межі системи зафіксовано за допомогою UML Use Case діаграми у StarUML і транзакційних матриць `UC-01` та `UC-02` із механізмами Rollback та `Circuit Breaker`.

Спроєктований гібридний шар даних (`MongoDB 7.0` Time-Series + `SQLite / Room` у 3NF), три математично формалізовані алгоритми критичних вузлів за стандартом нормоконтролю ДСТУ та інтеграційний аудит (`Production Readiness Report`, 0 критичних блокерів) підтверджують 100% готовність архітектурної специфікації до програмної реалізації у Розділі 3.
