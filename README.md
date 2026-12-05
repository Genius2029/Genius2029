<div align="center">

<img src="https://demolab.com." alt="Typing SVG" />

<p align="center">
  Python Backend Engineer focused on distributed architectures, data consistency, and systems that survive partial outages.
</p>

<!-- Замени ссылки на свои или удали ненужное -->
<p align="center">
  <a href="https://t.me">
    <img src="https://shields.io" />
  </a>
  <a href="mailto:your@email.com">
    <img src="https://shields.io" />
  </a>
</p>

</div>

---

### Engineering Principles

Happy-path code is easy. Real engineering starts when brokers go down, networks drop packets, and concurrent requests fight for the same row.

* **Assume failure by default:** Transactional Outbox, delayed retries, dead-letter queues, and idempotent consumers over blind fire-and-forget.
* **Enforce consistency at the DB level:** Atomic `UPDATE` statements, deterministic lock ordering to prevent deadlocks, and strict Alembic migrations.
* **Keep transactions short:** External I/O (payment gateways, Telegram API) never holds a database connection open.
* **Production mindset:** Containerized services, health checks, structured JSON logs with correlation IDs, and automated CI pipelines.

---

### Tech Stack

<div align="left">
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
  <img src="https://shields.io" />
</div>

---

### Featured Systems

#### 01. [Order Pipeline](https://github.com) — Event-Driven Order Processing
> Asynchronous backend built with **FastAPI, RabbitMQ, PostgreSQL, and Redis** that continues accepting orders even when the message broker is down.
* **Guaranteed delivery:** Transactional Outbox writes orders and events in a single DB transaction; a dedicated relay publishes events asynchronously.
* **Zero overselling & duplicate safety:** Atomic conditional `UPDATE` with ID-ordered locking prevents race conditions and deadlocks; consumers deduplicate via `message_id`.
* **Resilience:** TTL-based delay queues with DLQ, background reaper for expired unpaid orders, and fail-open Redis caching + fixed-window rate limiting.

#### 02. [Support CRM](https://github.com) — Real-Time Customer Support Platform
> Connects an **aiogram 3** Telegram client bot with a **FastAPI + WebSockets** manager panel.
* **Delivery-first persistence:** Replies are dispatched to Telegram before being committed to PostgreSQL — the UI never displays an undelivered message.
* **Hardened WebSockets:** Auth token is passed via the first frame (never leaked in URL logs); sockets act strictly as lightweight state-change signals without holding DB connections.
* **Security:** Untrusted Telegram inputs are sanitized on the frontend to eliminate XSS vectors.

#### 03. [Finance Tracker](https://github.com) — Personal Finance Analytics
> Full-stack web application powered by **FastAPI, SQLModel, PostgreSQL, and Chart.js**.
* **Core architecture:** Async REST API, JWT authentication with bcrypt hashing, custom categorization, date-range filtering, and interactive spending visualizations.

---

### GitHub Metrics

<div align="center">
  <img height="165em" src="https://vercel.app" />
  <img height="165em" src="https://vercel.app" />
</div>

