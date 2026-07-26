# ADR 0003 — Self-implemented saga orchestration (not a managed workflow engine)

Status: Accepted (planned, Phase 7) · Date: 2026-07-25

## Context
FraudShield's core is a monitoring pipeline (record → score → report/notify): a
one-way event-driven fan-out where consumers are independent and only need
eventual consistency. There is nothing to roll back, so the core correctly uses
**idempotency + DLT**, not a saga (see ADR on Kafka/idempotency).

A saga only becomes necessary when the system moves from *observing* to *acting*.
We add exactly such a flow: when an analyst marks a case `CONFIRMED_FRAUD`, a
**remediation** process must run across several services —
`FREEZE_ACCOUNT → REVERSE_SETTLEMENT → NOTIFY_CUSTOMER` — where each step writes
to a different service/DB and a later failure must undo earlier steps
(compensation). This is a genuine multi-step, multi-service business transaction
that cannot use a single ACID transaction (database-per-service), i.e. a real
saga.

In production, such sagas are commonly implemented with a **managed workflow
engine** (orchestration) plus outbox and OpenTelemetry tracing. The goal here is
to be able to explain and defend these patterns from hands-on experience by
rebuilding them.

## Decision
Implement an **orchestration-style saga** in a **dedicated `remediation-service`**
(own DB), and **build the state machine ourselves** rather than delegating to a
managed workflow engine.

Persist saga state in Postgres (`saga_instance` with `current_step` + `status`,
and `saga_step_log` for per-step audit) so the orchestrator is crash-recoverable:
on restart it re-reads `RUNNING`/`COMPENSATING` sagas and continues.

Deliver in **two stages**:
- **7a — synchronous first:** orchestrator calls each step via blocking REST,
  catching failures in place. Purpose: master the state-machine + compensation +
  recovery essence without messaging complexity.
- **7b — refactor to asynchronous:** replace REST with **Kafka command/reply**
  (emit a command, wait for a reply event, then advance). Adds `sagaId`
  correlation, duplicate/out-of-order reply handling, and a **timeout job** for
  stuck sagas; the command is written in the same DB transaction as the state
  change (**outbox**), and every step is **idempotent** (reused from Phase 3).

We place the orchestrator in its own service rather than inside Fraud Report,
because Fraud Report is the CQRS **read** side; hosting a write/orchestration
component there would blur the CQRS boundary the architecture deliberately keeps.

## Why self-implement (not a managed engine)
- **Ownership / learning:** rebuilding the mechanism is the point — it forces us
  to understand the four things a managed engine hides: **persistent state,
  crash recovery, per-step retry/timeout, and compensation.**
- **No new heavy infrastructure** in a local pet project (no cloud engine or
  workflow server to run).
- We can still reference a managed workflow engine as the production-grade
  alternative, and articulate the trade-off honestly.

## Consequences
- We own the hard parts a managed engine gives for free: retry/backoff, timeouts,
  stuck-saga detection, and recovery correctness — more code, but full insight.
- **7a accepts sync coupling** (an "island of sync" in an otherwise async system):
  a slow/down step blocks the saga and holds a thread. This is intentional and
  temporary — it makes the value of 7b tangible.
- **7b restores failure isolation** at the cost of real complexity (correlation,
  duplicate/out-of-order replies, timeouts) — the same big trade-off the whole
  system makes (simplicity ↔ resilience/decoupling).
- Ties three patterns together: **saga needs outbox** (so commands aren't lost)
  and **idempotency** (so recovery/replay is safe). Good material for explaining
  how the patterns compose.
- Enables a flagship observability demo: a single `traceId` (OpenTelemetry,
  Phase 3.5) following one saga across services and Kafka.
- This ADR is planning-level; details (retry/timeout policy, exact command/reply
  topics, sync vs. callback semantics) will be confirmed against common
  production practice and refined before Phase 7 implementation.
