# Genius2029

**Python Backend Engineer** focused on async architectures, transactional consistency, and resilient systems under partial failures.

[![Order Pipeline](https://img.shields.io/badge/Repo-order--pipeline-181717?style=flat-square&logo=github)](https://github.com/Genius2029/order-pipeline)
[![Support CRM](https://img.shields.io/badge/Repo-support--crm-181717?style=flat-square&logo=github)](https://github.com/Genius2029/support-crm)
[![Finance Tracker](https://img.shields.io/badge/Repo-finance--tracker-181717?style=flat-square&logo=github)](https://github.com/Genius2029/finance-tracker)

---

## Core Engineering Approach

* **Failure-first design:** Transactional Outbox, delayed retries, dead-letter queues, and idempotent consumers instead of blind fire-and-forget.
* **Database-enforced invariants:** Atomic conditional `UPDATE` queries, deterministic lock ordering to avoid deadlocks, and versioned migrations.
* **Short transactions:** External I/O (payment providers, Telegram API, brokers) is kept outside active database transactions.
* **Operability:** Containerized services, health endpoints, structured logging with correlation IDs, and CI checks.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & API** | Python, FastAPI, SQLAlchemy (Async), SQLModel, Alembic |
| **Messaging & Cache** | RabbitMQ, Redis |
| **Database & Infra** | PostgreSQL, Docker, Linux, Git |
| **Bots & Frontend** | aiogram 3, WebSockets, Chart.js |

---

## Featured Projects

### 01. Order Pipeline — Event-Driven Order Processing
Async order engine built with **FastAPI**, **PostgreSQL**, **RabbitMQ**, and **Redis** designed to accept orders even when downstream brokers degrade.
* **Transactional Outbox:** Persists orders and domain events atomically; a relay worker publishes events asynchronously.
* **Concurrency & Idempotency:** Conditional atomic updates, ordered row locking against deadlocks, and `message_id` deduplication.
* **Resilience:** TTL delay queues with DLQ, unpaid-order expiration worker, fail-open Redis caching, and rate limiting.

`order-pipeline` — [View Repository](https://github.com/Genius2029/order-pipeline)

### 02. Support CRM — Real-Time Support Platform
Bridges an **aiogram 3** Telegram bot with a **FastAPI + WebSockets** operator workspace.
* **Delivery-first flow:** Outbound replies are sent via Telegram before committing state to PostgreSQL so operators never see phantom deliveries.
* **WebSocket discipline:** Authentication happens on the first frame (avoiding token leaks in URLs/logs); sockets carry lightweight state updates without holding DB connections.
* **Input safety:** Untrusted Telegram payloads are sanitized on the frontend to prevent XSS.

`support-crm` — [View Repository](https://github.com/Genius2029/support-crm)

### 03. Finance Tracker — Personal Finance Analytics
Full-stack finance app built with **FastAPI**, **SQLModel**, **PostgreSQL**, and **Chart.js**.
* Async REST API with JWT auth (`bcrypt` password hashing), custom categories, date-range filtering, and interactive spending charts.

`finance-tracker` — [View
