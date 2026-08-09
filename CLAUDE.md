# FraudShield — Claude Code Project Context

## What this is
FraudShield is a **learning pet project**: a near-real-time, post-authorization fraud monitoring system built with event-driven microservices.

## Commands
- `docker-compose up -d` — start infra
- `.\mvnw.cmd spring-boot:run` — run a service, from its folder
- `.\mvnw.cmd test` — run tests

Maven runs **per service via the wrapper** — there is no repo-root build. The global
`JAVA_HOME` points at an older JDK: set Java 21 for the shell only, per session, and
**never change the global value** — another project depends on it.

## Key decisions — don't change without a reason (see docs/adr/)
- **Database-per-service.** No shared DB, no shared model classes.
- **Outbox pattern** for publishing — not a direct produce after commit.
- **Idempotency lives in the database**, not Redis. Redis is only a future scaling option.
- **CQRS:** write = PostgreSQL, read = MongoDB. Eventual consistency is accepted.
- **Post-authorization monitoring** — scoring is async and never blocks a payment.

## Conventions
- Prefer the simplest thing that works; don't add production complexity unless asked.
- Keep fraud rules trivial. The architecture is the point, not the detection algorithm.
- Make the smallest coherent change. Never refactor unrelated code unless asked.
- Write/extend tests as part of each change.

## Reference docs (read for detail; do not duplicate here)

**Required — `AGENT-WORKFLOW.md`. Read it before writing or proposing any code in this
repo.** Not optional, and the line above is not a summary of it: it carries the two iron
laws, the per-task loop, and an approval gate at every step. This file only points at it.

Read when relevant:
- `WORKSPACE-SETUP.md` — the five layers, which skill when

What is being built — event-driven microservices around a Kafka event log:
- `docs/business-overview.md` — domain, rules, false-positive vs. false-negative trade-off
- `docs/architecture.md` — services, ports, Kafka topics, event schemas, data models, endpoints, tech stack
- `docs/adr/` — the decisions themselves, with context and consequences
- `docs/superpowers/specs/` + `plans/` — the current phase's spec and task breakdown

## Current status
**Phase 1 — DONE.** Transaction Service on `main`: `POST /transactions` persists to PostgreSQL and publishes a `TransactionEvent` keyed by `accountId`. docker-compose (Postgres + Kafka KRaft). ADRs 0001 + 0002 — the latter accepts a dual-write gap that Phase 3 closes.

**Phase 2 (Kafka backbone):** Fraud Scoring — consume `transactions`, apply three rules, emit `fraud-decisions`; account data from Transaction Service via Feign.

**Phase 3 (reliability):** the patterns that make it trustworthy — **outbox + relay** (closes the Phase 1 dual-write gap), **idempotent consumer** (`processed_events`, upsert by `eventId` — not Redis), **dead-letter topic** (`transactions.DLT`) + retries for poison messages.

**Phase 4 (observability):** OpenTelemetry tracing — a `traceId` from the Gateway, propagated across HTTP **and** through Kafka headers, so a request is traceable end to end; Prometheus + Grafana for metrics.

**Phase 5 (CQRS read side):** Fraud Report (MongoDB read model) + Notification, both consuming `fraud-decisions`; case lifecycle `OPEN → UNDER_REVIEW → CONFIRMED_FRAUD | CLEARED` (`PATCH /cases/{id}`). The `CONFIRMED_FRAUD` transition is the trigger point for the Phase 8 saga.

**Phase 6 (gateway + resilience):** API Gateway (JWT + rate limit, routing) and the Feign call from Fraud Scoring → Transaction wrapped in a **Resilience4j circuit breaker** + timeout + fallback.

**Phase 7 (tests + polish):** Testcontainers integration tests, contract test, docs/README polish.

**Phase 8 (saga orchestration):** a self-implemented saga in a new `remediation-service`, triggered by `CONFIRMED_FRAUD`, with compensation on failure. Two stages: **8a** synchronous REST, then **8b** refactored to Kafka command/reply. See ADR 0003.
