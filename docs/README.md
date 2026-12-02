# Документація кваліфікаційної роботи (Docs-as-Code)

**Тема:** Розробка системи підтримки тактичних рішень у реальному часі на базі комп'ютерного зору та великих мовних моделей.

## Навігація по документації

**Консолідований моноліт пояснювальної записки (Google Docs):**

- [Моноліт Розділів 1 та 2 у Google Docs (Can comment)](https://docs.google.com/document/d/1-hs_uEem4PsOJacrZq9BUz2T9xOYIHvqMELZ6Zl6Eq8/edit?usp=sharing)

**Розділ 1 (Аналіз предметної області та вимоги):**

- [Вступ та науковий апарат](./0_intro.md)
- [Конкурентний аналіз, модель To-Be та вимоги](./1_analysis.md)

**Розділ 2 (Контракт вимог, архітектура C4, AppSec, API, Use Cases, БД та алгоритми):**

- [Специфікація вимог до ПЗ — SRS (ISO/IEC/IEEE 29148)](./srs.md)
- [Проєктування архітектури, AppSec, топологія API, Use Cases, БД та алгоритми](./2_design.md)
- [Реєстр архітектурних рішень (ADR) — ADR-001](./adr/0001-choice-of-technology.md)
- [Міжсервісні контракти API — OpenAPI 3.0.3 (openapi.yaml)](./api/openapi.yaml)

**Автоматизація контролю якості документації (CI/CD Quality Gate):**

- [Конфігурація лінтера markdownlint](../.markdownlint.json)
- [Пайплайн GitHub Actions (Docs Quality Gate)](../.github/workflows/docs-linter.yml)

## Календарний план виконання (Актуальний статус)

| № | Етап проєкту | Період | Статус |
| :--- | :--- | :--- | :--- |
| 1 | Аналіз предметної області, аналогів та формування Розділу 1 | Жовтень – Листопад | Done |
| 2 | Проєктування архітектури, AppSec, Use Cases, БД, API та алгоритмів (Розділ 2) | Грудень | Done |
| 3 | Розробка модуля комп'ютерного зору (OpenCV, YOLOv8, гомографія) | Грудень – Січень | To Do |
| 4 | Реалізація Core Backend API (FastAPI, Redis Streams, MongoDB, Ollama) | Січень – Лютий | To Do |
| 5 | Розробка Android-клієнта (Kotlin, Jetpack Compose, SQLite Offline-First) | Лютий – Березень | To Do |
| 6 | Контейнеризація (Docker), CI/CD та Observability (Prometheus, Grafana) | Березень – Квітень | To Do |
| 7 | Навантажувальне тестування (Locust), аудит безпеки та оформлення записки | Квітень | To Do |

## Зведена матриця нефункціональних вимог (NFRs Matrix)

| ID | Категорія | Цільова метрика (2026) | Технологічний механізм |
| :--- | :--- | :--- | :--- |
| `SRS-NFR-PERF-01` | Продуктивність (CV) | >= 25-30 FPS (1080p); p95 CV Latency <= 45 мс | `YOLOv8` (GPU), `OpenCV` |
| `SRS-NFR-PERF-02` | Продуктивність (API) | >= 300 RPS; p95 WS Latency <= 100 мс | `FastAPI` (`asyncio`), `CQRS`, `WebSockets` |
| `SRS-NFR-PERF-03` | Продуктивність (LLM) | TTFT <= 800 мс; відповідь <= 5000 мс; 0 dropped frames | `Decoupled Telemetry`, `Redis Streams`, `Ollama` |
| `SRS-NFR-SCAL-01` | Масштабованість | >= 50 активних WebSocket-сесій | `Uvicorn` / `FastAPI` Event Loop |
| `SRS-NFR-SEC-01` | Безпека | `Argon2id`; `JWT RS256` (TTL 15 хв); `TLS 1.3`; `<= 60 req/min` | `Nginx`, `JWT Guard`, `OWASP API Top 10` |
| `SRS-NFR-SEC-02` | Комплаєнс (GDPR) | Знеособлені `Track ID`, без збереження біометрії | Анонімізація в `CV Engine` |
| `SRS-NFR-REL-01` | Відмовостійкість | Доступність >= 99.5%; ресинхронізація <= 3 с | `Offline-First` (`SQLite`), Docker `restart policy` |
| `SRS-NFR-INFRA-01` | Інфраструктура | VRAM <= 8 ГБ; RPO <= 15 хв; метрики кожні 5 с | `Docker Compose`, `Prometheus` + `Grafana` |
