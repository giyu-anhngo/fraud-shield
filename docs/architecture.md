# FraudShield — Technical Architecture (Detailed Design)

*The implementable design: services, data models, events, endpoints, ports, and repo layout. Pairs with `business-overview.md` (what & why) and the phased build plan (when).*

---

## 1. System overview

FraudShield is an **event-driven microservices** system. Payments enter through a gateway, are recorded by the Transaction Service, and flow through **Apache Kafka** to a Fraud Scoring service that decides whether each one is suspicious. Decisions fan out over Kafka to a Fraud Report read model (for analysts) and a Notification service (for alerts).

The pipeline described above only **observes**. When an analyst confirms fraud on a case (`CONFIRMED_FRAUD`), a separate **Remediation Service** **acts** on the system: it runs a self-implemented **saga** — `freeze account → reverse settlement → notify customer`, with compensation on failure — coordinated by a persistent state machine.

Communication is **synchronous** (REST/Feign) where a caller needs an immediate answer, and **asynchronous** (Kafka events) for everything that should be decoupled and resilient.

---

## 2. Services

| Service | Responsibility | Stack | Port | Database |
|---------|----------------|-------|------|----------|
| **API Gateway** | Single entry point: routing, JWT auth, rate limiting | Spring Cloud Gateway | 8080 | — |
| **Transaction Service** | Records payments (source of truth), owns account data, publishes events via outbox | Spring Boot, JPA | 8081 | PostgreSQL |
| **Fraud Scoring** | Consumes transactions, applies rules, idempotent, emits decisions | Spring Boot, Spring Kafka | 8082 | PostgreSQL |
| **Fraud Report** | Consumes decisions, builds the read model, serves analyst queries (CQRS read side) | Spring Boot, Spring Data Mongo | 8083 | MongoDB |
| **Notification** | Consumes decisions, sends/logs alerts | Spring Boot, Spring Kafka | 8084 | — |
| **Remediation** | Self-implemented saga orchestrator: on `CONFIRMED_FRAUD`, drives `freeze → reverse → notify` with compensation; owns the persistent saga state machine | Spring Boot, Spring Kafka | 8085 | PostgreSQL |

> Account data is **owned by the Transaction Service** (no separate account service): it is the source of truth for both payments and accounts. Fraud Scoring reads it via a synchronous Feign call — that call is where the circuit breaker goes. The Remediation saga's `freeze`/`unfreeze` steps also act on accounts, and therefore also call the Transaction Service.

> The Remediation Service is a **dedicated orchestrator**, deliberately kept separate from Fraud Report — Fraud Report is the CQRS **read** side, and hosting a write/orchestration component there would blur the CQRS boundary. See ADR 0003.

---

## 3. Communication map

**Synchronous (REST / Feign — caller waits):**
- Client → Gateway → Transaction Service (`POST /transactions`)
- Client (analyst) → Gateway → Fraud Report (`GET /cases`, `PATCH /cases/{id}`)
- Fraud Scoring → Transaction Service (`GET /accounts/{id}`) via **Feign + Resilience4j circuit breaker**
- Remediation → Transaction Service (`POST /accounts/{id}/freeze` · `/unfreeze`) — the saga's freeze step and its compensation (synchronous in stage 7a)

**Asynchronous (Kafka events — fire and forget):**
- Transaction Service → `transactions` topic
- Fraud Scoring consumes `transactions`, produces `fraud-decisions`
- Fraud Report consumes `fraud-decisions`
- Notification consumes `fraud-decisions`
- Failed messages → `transactions.DLT`

**Remediation saga:** triggered when a case becomes `CONFIRMED_FRAUD`.
- **7a (sync):** the orchestrator calls each step via **synchronous REST** (`freeze`/`unfreeze` on Transaction Service, reverse, notify), blocking and catching failures in place.
- **7b (async):** the orchestrator emits **command** events and waits for **reply** events over Kafka (`saga-commands` / `saga-replies`), correlated by `sagaId`; commands go out via the outbox and every step is idempotent.

> **Open question (decide in Phase 7):** how does the `CONFIRMED_FRAUD` transition in Fraud Report *start* the saga in the Remediation Service? Options: Fraud Report emits a `case-events` event that Remediation consumes (event-driven, decoupled) vs. a direct REST call (simpler, coupled). Not yet decided.

---

## 4. Kafka topics & event schemas

| Topic | Key | Produced by | Consumed by |
|-------|-----|-------------|-------------|
| `transactions` | `accountId` | Transaction Service | Fraud Scoring |
| `fraud-decisions` | `transactionId` | Fraud Scoring | Fraud Report, Notification |
| `transactions.DLT` | `accountId` | Fraud Scoring (on repeated failure) | (manual inspection) |
| `saga-commands` | `sagaId` | Remediation (orchestrator) | step services (Transaction, …) |
| `saga-replies` | `sagaId` | step services | Remediation (orchestrator) |

> Keying `transactions` by `accountId` keeps all of one account's events in the same partition, so they stay **ordered** — important for velocity and impossible-travel rules. The saga topics are keyed by `sagaId` so each saga's commands/replies stay correlated and ordered.

**TransactionEvent** (value on `transactions`):
```json
{
  "eventId": "uuid",
  "transactionId": "uuid",
  "accountId": "uuid",
  "amount": 1299.00,
  "currency": "USD",
  "country": "FR",
  "merchantId": "m_123",
  "merchantCategory": "ELECTRONICS",
  "channel": "ONLINE",
  "occurredAt": "2026-06-22T10:15:30Z"
}
```

**FraudDecisionEvent** (value on `fraud-decisions`):
```json
{
  "eventId": "uuid",
  "transactionId": "uuid",
  "accountId": "uuid",
  "riskScore": 82,
  "decision": "SUSPICIOUS",
  "triggeredRules": ["LARGE_AMOUNT", "COUNTRY_MISMATCH"],
  "decidedAt": "2026-06-22T10:15:31Z"
}
```

`decision` is `NORMAL` or `SUSPICIOUS`. `eventId` exists so consumers can deduplicate.

---

## 5. Data models

### Transaction Service (PostgreSQL)
- **accounts**: `id`, `customer_id`, `home_country`, `status`, `avg_amount` (spending baseline), `created_at`
- **transactions**: `id`, `account_id`, `amount`, `currency`, `country`, `merchant_id`, `merchant_category`, `channel`, `device_id`, `ip`, `occurred_at`, `created_at`
- **outbox**: `id`, `aggregate_id`, `event_type`, `payload` (JSON), `created_at`, `published` (boolean) — the outbox row is written in the **same transaction** as the payment

### Fraud Scoring (PostgreSQL)
- **processed_events**: `event_id` (unique), `transaction_id`, `processed_at` — the idempotency / dedup table
- **fraud_decisions** (optional local copy): `transaction_id` (unique), `risk_score`, `decision`, `triggered_rules`, `decided_at`

### Fraud Report (MongoDB)
- collection **fraud_cases**: `caseId`, `transactionId`, `accountId`, `amount`, `country`, `riskScore`, `triggeredRules[]`, `status`, `createdAt`, `updatedAt`
- `status`: `OPEN → UNDER_REVIEW → CONFIRMED_FRAUD | CLEARED`

### Notification
- No database for the MVP (log alerts; optionally add a `sent_alerts` table later)

### Remediation (PostgreSQL)
- **saga_instance**: `saga_id`, `saga_type` (`FRAUD_REMEDIATION`), `correlation_id` (caseId), `current_step` (`FREEZE_ACCOUNT | REVERSE_SETTLEMENT | NOTIFY_CUSTOMER | COMPLETED`), `status` (`RUNNING | COMPENSATING | COMPLETED | FAILED`), `payload` (JSON), `created_at`, `updated_at`
- **saga_step_log**: `id`, `saga_id`, `step`, `state` (`STARTED | DONE | COMPENSATED`), `at` — per-step audit; lets recovery know which steps to compensate
- The state is **persistent** so the orchestrator survives crashes: on restart it re-reads `RUNNING`/`COMPENSATING` sagas and continues.

---

## 6. Fraud rules (Fraud Scoring)

Keep these simple. Each reads fields already on the event or the account.

| Rule code | Logic | Fields used |
|-----------|-------|-------------|
| `LARGE_AMOUNT` | `amount` > threshold OR > k × `avg_amount` | amount, account.avg_amount |
| `VELOCITY` | > N transactions for the account in M minutes | account_id, occurred_at |
| `IMPOSSIBLE_TRAVEL` | two transactions in distant countries within short time | country, occurred_at |
| `COUNTRY_MISMATCH` | `country` ≠ `account.home_country` | country, account.home_country |
| `BLACKLIST` | merchant/device/ip in a known-bad list | merchant_id, device_id, ip |

A transaction is `SUSPICIOUS` if its combined `riskScore` crosses a configurable threshold.

---

## 7. Endpoints

**API Gateway** (routes everything; applies JWT + rate limit)
- `/api/transactions/**` → Transaction Service
- `/api/cases/**` → Fraud Report

**Transaction Service**
- `POST /transactions` — record a payment, save + write outbox
- `GET /transactions/{id}`
- `GET /accounts/{id}` — used by Fraud Scoring via Feign
- `POST /accounts/{id}/freeze` · `POST /accounts/{id}/unfreeze` — called by the Remediation saga (freeze step + its compensation)

**Fraud Report**
- `GET /cases` — list/search (filters: `status`, `accountId`)
- `GET /cases/{id}`
- `PATCH /cases/{id}` — analyst sets status (review/resolve); a `CONFIRMED_FRAUD` transition triggers the Remediation saga

**Remediation** — no public REST; started by the `CONFIRMED_FRAUD` transition, drives the saga, exposes `/actuator/health` only.

**Fraud Scoring / Notification** — no public REST; Kafka consumers + `/actuator/health` only.

---

## 8. Repository structure (mono-repo)

```
fraud-shield/
├── docker-compose.yml
├── README.md
├── docs/
│   ├── business-overview.md
│   ├── architecture.md
│   └── adr/                 # one file per decision (KRaft, outbox, saga, …)
├── api-gateway/
├── transaction-service/
├── fraud-scoring-service/
├── fraud-report-service/
├── notification-service/
├── remediation-service/     # saga orchestrator
└── common-events/           # optional shared event DTOs
```

> **`common-events` trade-off:** a shared module avoids duplicating the event classes, but couples the services to one library. Purists duplicate the DTOs to keep services fully independent. For a learning project a small shared module is fine — just be ready to explain the trade.

---

## 9. Infrastructure (docker-compose containers)

| Container | Port | Purpose |
|-----------|------|---------|
| postgres | 5432 | Transaction + Fraud Scoring databases |
| mongodb | 27017 | Fraud Report read model |
| kafka | 9092 | Event log (run in KRaft mode — no Zookeeper needed) |
| otel-collector | 4317 | OpenTelemetry collector — receives traces (Phase 3.5) |
| prometheus | 9090 | Metrics scraping (Phase 3.5) |
| grafana | 3000 | Metrics dashboards (Phase 3.5) |
| api-gateway | 8080 | |
| transaction-service | 8081 | |
| fraud-scoring-service | 8082 | |
| fraud-report-service | 8083 | |
| notification-service | 8084 | |

---

## 10. Tech stack

- **Java** 21 (LTS) — 17 also fine
- **Spring Boot 3.x** with: Spring Web, Spring Data JPA, Spring Data MongoDB, Spring for Apache Kafka, Validation, Actuator
- **Spring Cloud**: Gateway, OpenFeign (use the Spring Cloud release train that matches your Boot version)
- **Resilience4j** — circuit breaker, retry, timeout
- **Flyway** — database migrations
- **OpenTelemetry** (Micrometer Tracing bridge) — trace/span IDs propagated across HTTP and Kafka headers (Phase 3.5)
- **Prometheus + Grafana** — metrics via Actuator → Micrometer (Phase 3.5)
- **Testcontainers** — integration tests (Phase 6)
- Optional: Lombok, MapStruct
- **Build:** Maven or Gradle

> Check current stable versions at `start.spring.io` when you scaffold each service — it picks compatible Spring Boot + Spring Cloud versions for you automatically.
