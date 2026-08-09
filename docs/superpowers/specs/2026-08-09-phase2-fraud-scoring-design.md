# Phase 2 — Fraud Scoring Service

*Date: 2026-08-09 · Status: draft for approval*

## 1. Goal

Build the Fraud Scoring Service: consume `TransactionEvent` from the `transactions`
topic, score each payment against three rules, and publish a `FraudDecisionEvent` to
`fraud-decisions`.

This is where FraudShield stops being one service and becomes an event-driven system —
the first consumer, the first service-to-service call, and the first place where
at-least-once delivery is a real concern rather than a diagram.

## 2. Scope

- Three rule classes, each a POJO: `LargeAmountRule`, `CountryMismatchRule`,
  `VelocityRule`
- A scorer that runs all three, sums weights, and produces a verdict
- A `@KafkaListener` consumer on `transactions`, including the deserializer
  configuration that survives the producer's `__TypeId__` header
- A producer that publishes `FraudDecisionEvent` to `fraud-decisions`, keyed by
  `transactionId`
- A Feign client for account data, and the `GET /accounts/{id}` endpoint it needs —
  specified in `architecture.md §7` but never built in Phase 1
- Flyway migrations: `rule_config` in the scoring database, `tier` on the transaction
  service's `account` table

## 3. Non-goals

- **Outbox + relay, idempotent consumer, dead-letter topic** — Phase 3. This phase
  knowingly processes an event twice if it is delivered twice.
- **OpenTelemetry tracing, Prometheus metrics** — Phase 4.
- **Fraud Report (MongoDB), Notification** — Phase 5. Nothing consumes
  `fraud-decisions` yet; verification is by console consumer.
- **API Gateway, JWT, rate limiting** — Phase 6.
- **Resilience4j circuit breaker** on the Feign call — Phase 6. This phase makes the
  call; Phase 6 makes it resilient.
- **Testcontainers integration tests** — Phase 7. Tests here are unit tests plus one
  `@EmbeddedKafka` slice.
- **`IMPOSSIBLE_TRAVEL` and `BLACKLIST`** from `architecture.md §6` — three rules are
  enough to prove the shape.
- **Reading `rule_config` from the database.** The table and its seed data are created
  here; the repository and cache that read it come with the consumer work in a later
  slice. Until then rule parameters are constructor-injected by whatever wires the beans.

## 4. Architecture

| Decision | Choice | Why |
|---|---|---|
| Rule shape | POJO: config via constructor, data via method parameters | Testable with no Spring context, no clock, no repository, no `Instant.now()` inside. Proven by `LargeAmountRule`. |
| Rule vs scorer | `rules` answers one yes/no question each; `scoring` knows the whole rule set | They change for different reasons — a new rule touches `rules`, a weighting change touches `scoring`. |
| Scoring model | Each rule that fires contributes points; the total decides the verdict | `architecture.md §6`: *"SUSPICIOUS if its combined riskScore crosses a configurable threshold."* |
| Weights | `LARGE_AMOUNT` 50, `VELOCITY` 30, `COUNTRY_MISMATCH` 20; suspicious above **50** | One rule alone never flags; it takes a second signal. Biased toward fewer false positives, per `business-overview.md §2`. |
| Where weights live | `rule_config` (`rule_code = 'SCORING'`, `tier = NULL`) | ADR 0004: rule parameters are business rules, not infrastructure config. |
| Velocity history | The caller passes the account's recent payment times in | Keeps the rule a POJO. Where that history comes from is deliberately undecided — §9. |
| Account data | One Feign call returning `avgAmount` + `tier` | Not copied into `TransactionEvent`: that bloats the event and goes stale when a customer is re-tiered. |
| Consumer offset | `auto-offset-reset: earliest`, auto-commit left at the Spring default | Phase 3 replaces this with manual commit + idempotency. Naming the default now makes that change visible. |
| Deserialization | `JsonDeserializer` + `spring.json.trusted.packages` + explicit type mapping | The producer stamps a `__TypeId__` header naming a class this service does not have — §7. |

> **Accepted risk:** this phase has no idempotency. Kafka delivers at least once, so a
> redelivered event produces a second `FraudDecisionEvent`. Phase 3 closes this with
> `processed_events`. Named here so Phase 3 has a stated problem to solve.

## 5. Components

**`rules` package** — three POJOs, each with a `public static final String RULE_CODE`.

| Rule | Signature | Fires when |
|---|---|---|
| `LargeAmountRule` *(done)* | `isSuspicious(BigDecimal amount, BigDecimal avgAmount, AccountTier tier)` | Amount exceeds the tier's absolute threshold, **or** exceeds `baselineMultiplier × avgAmount`. A zero baseline skips only the second check. 10 tests. |
| `CountryMismatchRule` | `isSuspicious(String paymentCountry, String homeCountry)` | The two differ, compared case-insensitively — the values arrive from different sources and casing must not decide a verdict. |
| `VelocityRule` | `isSuspicious(Instant occurredAt, Collection<Instant> recentOccurrences)` | The payment plus earlier payments still inside the `Duration window` exceeds `maxCount`. |

`VelocityRule` boundaries the tests pin: the payment being scored counts as one · a
payment exactly `window` old is *outside* · timestamps after `occurredAt` are ignored ·
`null` entries are skipped, a `null` collection throws.

**`scoring` package**

| Type | Responsibility |
|---|---|
| `FraudDecision` | `NORMAL` / `SUSPICIOUS`. Matches the event's `decision` field. |
| `RuleWeights` | Points per rule code + the threshold. An unconfigured rule scores zero rather than throwing — a missing weight must not block scoring. |
| `ScoringResult` | `riskScore`, `decision`, `triggeredRules` — exactly what the outgoing event needs. |
| `FraudScorer` | Runs every rule, sums the points of those that fired, compares to the threshold. |

`FraudScorer.score(ScoringInput)` takes a record bundling the transaction fields and the
account fields, rather than seven loose parameters.

**Consumer** — `TransactionEventConsumer`, a `@KafkaListener` on
`${fraudshield.topics.transactions}`, group `fraud-scoring`. It defines its **own**
`TransactionEvent` record with the fields from `architecture.md §4`; services do not
share model classes.

**Feign client** — `@FeignClient(name = "transaction-service", url = "…")` with
`AccountResponse getAccount(UUID id)`. Requires `GET /accounts/{id}` in the Transaction
Service, returning `id`, `homeCountry`, `avgAmount`, `tier`, and 404 when absent.
`AccountResponse` is defined here, not shared.

**Producer** — publishes `FraudDecisionEvent` to `fraud-decisions`, keyed by
`transactionId`. `eventId` is a fresh UUID per decision so Phase 5 consumers can
deduplicate. **Every** decision is published, `NORMAL` included: downstream services
decide what to do with a verdict; scoring does not filter on their behalf.

**Migrations** — `fraud_db`: `V1__init.sql` creates `rule_config` (temporal, JSONB
params) and seeds the `LARGE_AMOUNT` thresholds; `V2__seed_scoring_weights.sql` seeds
the `SCORING` weights and the `VELOCITY` window. `transaction_db`:
`V2__add_account_tier.sql` adds `tier` with a `CHECK` constraint.

## 6. Data flow

```
Transaction Service ──[transactions, key=accountId]──▶ TransactionEventConsumer
                                                              │
                          ┌───────────────────────────────────┤
                          ▼                                   │
              GET /accounts/{id} (Feign)                       │
              → avgAmount, tier, homeCountry                   │
                          │                                   │
                          └──────────────▶ ScoringInput ──▶ FraudScorer
                                                              │
                                                       ScoringResult
                                                              │
                              [fraud-decisions, key=transactionId]
                                                              ▼
                                            (nothing consumes it yet — Phase 5)
```

Per message: receive `TransactionEvent` → fetch the account → build `ScoringInput` and
call `FraudScorer` → publish `FraudDecisionEvent`.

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

## 7. Error handling

| Case | Behaviour |
|---|---|
| **Bad input to a rule** — null argument, unconfigured tier | Throw (`NullPointerException`, `RuleConfigurationException`). Never return `false`: that is fail-open, silently waving a transaction through. Fail loud; let the caller decide. |
| **Unknown rule code in `RuleWeights`** | Scores zero, does not throw. A missing weight must not stop the whole scoring run. |
| **`__TypeId__` names a missing class** | The producer stamps `com.fraudshield.transaction.messaging.TransactionEvent`, absent from this service; a default `JsonDeserializer` then fails on **every** message. Fixed with `spring.json.trusted.packages` plus a type mapping (or `spring.json.value.default.type` + `use.type.headers: false`). |
| **Account not found (Feign 404)** | Log with the transaction and account ids, rethrow. The offset is not committed and the message is redelivered. |
| **Any other consumer exception** | Same: log with both ids and rethrow. Retry and dead-lettering are Phase 3. |

## 8. Testing

**Unit — rules.** Each rule tested as a POJO with no Spring context. `LargeAmountRule`
has 10 tests including the zero-and-negative baseline cases. `VelocityRule`'s boundary
list in §5 is the test list.

**Unit — scorer.** Nothing fires (0, NORMAL) · one rule fires (50, still NORMAL — the
threshold is *above* 50) · two fire (70, SUSPICIOUS) · all three fire (100, SUSPICIOUS).

**Slice — consumer.** One `@EmbeddedKafka` test proving a message carrying the real
producer's `__TypeId__` header deserializes into this service's own record.

**Manual, end to end.** Start infra, run both services, `POST /transactions`, watch the
scoring log, then watch the decision arrive on a console consumer:

```powershell
docker-compose up -d
# create fraud_db by hand if the volume predates it

cd transaction-service ; .\mvnw.cmd spring-boot:run
cd fraud-scoring-service ; .\mvnw.cmd spring-boot:run

docker exec fraudshield-kafka /opt/kafka/bin/kafka-console-consumer.sh `
  --topic fraud-decisions --bootstrap-server localhost:9092 --from-beginning --property print.key=true
```

**Failure drill** (required by `AGENT-WORKFLOW.md`): stop the scoring service, post
several transactions, restart it, and watch it catch up from the retained offsets.

## 9. Open questions

**Where does `recentOccurrences` come from?** `VelocityRule` needs the account's recent
payment times and this phase does not decide the source.

| Option | Cost |
|---|---|
| Query Transaction Service for recent transactions | Another synchronous call on the hot path |
| A local table in the scoring database, written as events arrive | Own storage and cleanup, but no extra call |
| Kafka state store / windowed aggregate | Fits the streaming model; more machinery |

Until this is settled the consumer passes an empty collection and `VelocityRule` never
fires. Deliberate: the rule and its tests are complete, only its data source is pending.
**This must be resolved before the phase is called done.**

**Which ADRs come out of this phase?** ADR 0004 (rule parameters in the database) is
already stubbed. Two candidates: the consumer type mapping — why the event class is
duplicated rather than shared; and the scoring model — additive weights vs "any rule
fires".
