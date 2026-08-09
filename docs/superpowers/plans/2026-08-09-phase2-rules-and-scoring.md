# Phase 2 — Remaining Rules and Risk Scoring: Implementation Plan

> **Mode C — the user writes every line of implementation.** REQUIRED: follow
> `AGENT-WORKFLOW.md`. Each task runs the six-step loop with its approval gates; the
> agent proposes a design sketch, then a test plan, then the failing test, and stops at
> each for approval. Do **not** use `superpowers:subagent-driven-development` here — it
> auto-writes code.

**Goal:** Finish the scoring logic for Phase 2 — a `VelocityRule`, and a `FraudScorer`
that combines every rule into a risk score and a NORMAL/SUSPICIOUS decision.

**Architecture:** Every rule stays a dependency-free POJO that receives its configuration
through the constructor and its data through method parameters — no Spring, no database,
no clock. `FraudScorer` is the one place that knows the whole rule set: it runs each
rule, adds the points of those that fired, and compares the total against a threshold.
Rule parameters and scoring weights live in `rule_config` per ADR 0004; this plan seeds
the row, and the repository that reads it comes later.

**Tech stack:** Java 21, JUnit 5, AssertJ, Lombok, Flyway/PostgreSQL (seed only).

**Spec:** `docs/superpowers/specs/2026-08-09-phase2-fraud-scoring-design.md`

## Global Constraints

- Package root `com.fraudshield.scoring`; rules in `…scoring.rules`, each exposing
  `public static final String RULE_CODE`
- Rules are POJOs — no Spring annotations, no repository, no `Instant.now()` inside.
  Time and history arrive as parameters.
- Configuration reaches a rule through its constructor, never a static constant
- `Objects.requireNonNull(x, "x must not be null")` on every public parameter. Bad input
  throws; it never returns `false` — fail-loud, not fail-open.
- Money comparisons use `BigDecimal.compareTo`, never `equals` or `==`
- Test methods are camelCase and name the behaviour, not the method under test
- Assertions check the exception *type* only, never message text
- Comments: at most one line, plain language, only where the code cannot say it itself
- Run tests from the service folder: `.\mvnw.cmd test` (JDK setup: `CLAUDE.md`)

---

## File Structure

| File | Responsibility |
|---|---|
| `rules/CountryMismatchRule.java` + test | *(exist, verified in Task 1)* Payment country ≠ home country |
| `rules/VelocityRule.java` | *(exists — Task 2 deletes and rebuilds it test-first)* |
| `rules/VelocityRuleTest.java` | **create** |
| `scoring/FraudDecision.java` | **create** — `NORMAL` / `SUSPICIOUS` |
| `scoring/RuleWeights.java` | **create** — points per rule + the suspicious threshold |
| `scoring/ScoringResult.java` | **create** — score + decision + triggered rule codes |
| `scoring/FraudScorer.java` | **create** — runs the rules, sums, decides |
| `scoring/FraudScorerTest.java` | **create** |
| `db/migration/V2__seed_scoring_weights.sql` | **create** — the SCORING row in `rule_config` |

`scoring` is a separate package from `rules` on purpose: a rule answers one yes/no
question, the scorer knows the whole rule set. They change for different reasons.

---

### Task 1: Verify the CountryMismatchRule baseline — Mode B

`CountryMismatchRule` and its test were written by the agent before this plan. This task
confirms they pass and are honest, so later tasks build on a green baseline. No approval
gates — nothing new is designed here.

**Files:** `rules/CountryMismatchRuleTest.java` *(exists)*

**Interfaces produced:** `CountryMismatchRule.RULE_CODE` = `"COUNTRY_MISMATCH"` ·
`boolean isSuspicious(String paymentCountry, String homeCountry)`

- [ ] **Step 1: Run the existing tests.** `.\mvnw.cmd test -Dtest=CountryMismatchRuleTest`
      → expect PASS, 4 tests.
- [ ] **Step 2: Prove the case-insensitivity test is not vacuous.** Temporarily change
      `equalsIgnoreCase` to `equals` in `CountryMismatchRule`, re-run → expect
      `countryCodesCompareIgnoringCase` to FAIL. Revert.
- [ ] **Step 3: Commit.** `test(scoring): cover COUNTRY_MISMATCH rule`

---

### Task 2: VelocityRule — Mode C

`VelocityRule.java` exists from an earlier agent pass and has no tests. Delete it and
rebuild test-first, so the tests genuinely drive the code and the user writes it.

**Files:** delete then recreate `rules/VelocityRule.java` · create `rules/VelocityRuleTest.java`

**Interfaces produced:** `VelocityRule.RULE_CODE` = `"VELOCITY"` ·
`VelocityRule(int maxCount, Duration window)` ·
`boolean isSuspicious(Instant occurredAt, Collection<Instant> recentOccurrences)`

- [ ] **Step 1: Delete the existing `VelocityRule.java`.** It is agent-written Mode-C
      code. Delete means delete — do not keep it open in a tab to consult.
- [ ] **Step 2: AGENT — design sketch → USER APPROVES.** Constructor parameters and
      where the window lives; whether `occurredAt` counts toward the limit; what a
      `null` collection versus a `null` entry does. Options and trade-offs, no bodies.
- [ ] **Step 3: AGENT — test plan → USER APPROVES.** The behaviours to pin, one line
      each. The five boundaries from spec §5 are the starting list; the user adds any
      that are missing before code is written.
- [ ] **Step 4: AGENT — write the failing tests → USER APPROVES the test code.** Run
      them; they must fail because the class is gone, not because of a typo.
- [ ] **Step 5: USER — write `VelocityRule` until green.** `.\mvnw.cmd test -Dtest=VelocityRuleTest`
- [ ] **Step 6: AGENT — review + grill.** Why a `Duration` rather than minutes? What
      happens at exactly the window boundary, and why that choice? What does this rule
      do if the clock on the producer is skewed?
- [ ] **Step 7: Commit.** `feat(scoring): add VELOCITY rule`

---

### Task 3: Scoring value types — Mode B

Three small types with no logic worth grilling: an enum, a record, and a lookup wrapper.
The agent writes these; the user reviews.

**Files:** create `scoring/FraudDecision.java`, `scoring/RuleWeights.java`,
`scoring/ScoringResult.java`

**Interfaces produced:**
- `enum FraudDecision { NORMAL, SUSPICIOUS }`
- `RuleWeights(Map<String,Integer> points, int suspiciousAbove)` with
  `int pointsFor(String ruleCode)` — an unconfigured code returns 0, it does not throw
- `record ScoringResult(int riskScore, FraudDecision decision, List<String> triggeredRules)`

- [ ] **Step 1: AGENT — write the three types and their tests.**
- [ ] **Step 2: USER — review.** In particular: is returning 0 for an unknown rule code
      right, when every other bad input in this codebase throws? (Spec §7 says yes — a
      missing weight must not stop the scoring run. Confirm you agree.)
- [ ] **Step 3: Run the tests.** `.\mvnw.cmd test`
- [ ] **Step 4: Commit.** `feat(scoring): add scoring value types`

---

### Task 4: FraudScorer — Mode C

The one place that knows the whole rule set.

**Files:** create `scoring/FraudScorer.java`, `scoring/FraudScorerTest.java`

**Interfaces consumed:** all three rules · `RuleWeights` · `ScoringResult` · `FraudDecision`

**Interfaces produced:** `ScoringResult score(ScoringInput input)`, where `ScoringInput`
bundles the transaction fields (amount, country, occurredAt) and the account fields
(avgAmount, tier, homeCountry, recentOccurrences)

- [ ] **Step 1: AGENT — design sketch → USER APPROVES.** How rules are held — a
      hard-coded list, a `List<Rule>` with a common interface, or three explicit fields?
      Each rule has a different signature, so a common interface costs an adapter: state
      the trade-off. Also: does `ScoringInput` belong in `scoring` or its own package?
- [ ] **Step 2: AGENT — test plan → USER APPROVES.** Spec §8 gives four cases (0 / 50 /
      70 / 100). Decide whether "exactly at the threshold" needs its own case — `> 50`
      versus `>= 50` is a real boundary and one of the two is wrong.
- [ ] **Step 3: AGENT — write the failing tests → USER APPROVES the test code.**
- [ ] **Step 4: USER — write `FraudScorer` until green.**
- [ ] **Step 5: AGENT — review + grill.** Why does one rule alone never flag? What
      breaks if `RuleWeights` is missing an entry mid-run? If a fourth rule is added
      next month, how many files change — and is that the right number?
- [ ] **Step 6: Commit.** `feat(scoring): combine rules into a risk score and decision`

---

### Task 5: Seed the scoring weights — Mode A

Per ADR 0004 the weights are business rules, so they live in `rule_config` rather than in
code. This task only seeds the row; the repository that reads it comes with the consumer.

**Files:** create `src/main/resources/db/migration/V2__seed_scoring_weights.sql`

**Interfaces consumed:** the `rule_config` table from `V1__init.sql`

- [ ] **Step 1: Write the migration.**

```sql
-- How much each rule contributes and where the suspicious line sits. Business rules, so they live
-- here rather than in code (ADR 0004). tier is NULL: scoring weights are not tier-specific.
INSERT INTO rule_config (id, rule_code, tier, params, changed_by) VALUES
    (gen_random_uuid(), 'SCORING', NULL,
     '{"points": {"LARGE_AMOUNT": 50, "VELOCITY": 30, "COUNTRY_MISMATCH": 20}, "suspiciousAbove": 50}',
     'seed');

-- VELOCITY needs its own window; LARGE_AMOUNT rows were seeded in V1.
INSERT INTO rule_config (id, rule_code, tier, params, changed_by) VALUES
    (gen_random_uuid(), 'VELOCITY', NULL, '{"maxCount": 3, "windowMinutes": 10}', 'seed');
```

- [ ] **Step 2: Verify it parses against the real schema.** `docker-compose up -d`, then
      apply it to `fraud_db` and confirm both rows land. Checking by eye is not
      verification — the `chk_rule_config_tier` constraint either accepts `NULL` or it
      does not.
- [ ] **Step 3: Commit.** `feat(scoring): seed scoring weights and velocity window`

---

## Out of scope

Left for the tasks that follow this plan — all Mode C, all written by the user:

- The `@KafkaListener` consumer, its deserializer configuration, and the `__TypeId__`
  type mapping
- The producer that emits `FraudDecisionEvent` to `fraud-decisions`
- The Feign client for `avgAmount` + `tier`, and `GET /accounts/{id}` in transaction-service
- The repository and cache that read `rule_config` — today the weights are
  constructor-injected by hand
- Where `recentOccurrences` comes from (spec §9 — unresolved, and the phase is not done
  until it is)
- `IMPOSSIBLE_TRAVEL` and `BLACKLIST` from `architecture.md §6`
