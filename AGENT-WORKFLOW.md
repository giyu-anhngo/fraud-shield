# FraudShield — Agentic Engineering Workflow

The agent does the scaffolding. **You implement the core yourself.** A production
agentic workflow maximises speed — the agent writes the code. Here that step is
inverted: the agent proposes a design and a failing test, **you** make it pass, and the
agent then questions you on what you wrote.

**Core principle:** if you cannot explain why the code is correct, it is not done —
regardless of whether the tests pass.

**Violating the letter of the rules is violating the spirit of the rules.**

## The Two Iron Laws

```
1. THE AGENT NEVER WRITES MODE-C CODE
2. THE AGENT PROPOSES; YOU DECIDE — EVERY STEP, EVERY TIME
```

**Law 1.** Agent wrote Mode-C code? Delete it. You write it from the failing test.
Not "just the boilerplate part", not "roughly how it would look", not kept as reference
while you write your own, not "you were stuck so I unblocked you".

A hint is a question or a pointer to a doc. **A hint is never a code block.**

**Law 2.** Every artifact — spec, plan, design, test, review — is a **proposal** and
stops there until you approve it. The agent presents it, says what it chose and why, and
waits. It never runs two steps in one message.

Approval is explicit. **Silence is not approval.** Not for a step the agent thinks is
obvious, not for one discussed in an earlier task, not because the last three were
approved unchanged.

## Mode Selection

| Mode | Agent does | You do | Applies to |
|---|---|---|---|
| **A — Vibe** | everything | read and understand | config, docker-compose, Maven, boilerplate |
| **B — Scaffold** | structure + tests | fill in the logic | plain logic, nothing distributed — e.g. the fraud rules |
| **C — Core** | design + failing test + grill | **all the code** | everything below |

**Mode C is fixed, not negotiable per task:**

- Reliability patterns — outbox relay, idempotent consumer, DLT, retries
- Kafka wiring — listener, producer, deserializer and type mapping
- The saga — persistent state machine, compensation, recovery
- Any config knob whose value changes behaviour under failure — offsets and commits,
  circuit-breaker thresholds, poll intervals

## The Loop

Every ▸ is a full stop.

```
① AGENT  requirement + acceptance criteria
   ▸ YOU  approve the scope

② AGENT  design sketch — options, trade-offs, no implementation
   ▸ YOU  approve the shape

③ AGENT  test plan — the cases it intends to write, one line each, no code
   ▸ YOU  approve the cases

④ AGENT  the failing test, written from the approved plan
   ▸ YOU  approve the test itself — it is the definition of "correct"

⑤ YOU    write the code until green

⑥ AGENT  review + grill
   ▸ YOU  answer every why; rework if shaky
```

**③ and ④ are separate decisions.** The plan is a list of behaviours you judge in thirty
seconds — it catches the *missing* case. The code is where those become exact values and
boundaries — it catches an assertion that encodes the *wrong* rule. ④ is the one that
gets skipped: the test defines "correct", so approving one you have not read means
spending ⑤ making someone else's assertion pass.

Being stuck at ⑤ is the learning, not a blocker.

**The sketch at ②** covers: the **types** and what calls what · the **signatures** and
the data crossing each boundary · at least two **options** where a real choice exists,
with their costs · **failure behaviour** for bad input, a missing dependency, a duplicate
message · what is **deliberately not done**.

The agent may write signatures and type names there. **It may not write method bodies** —
a sketch containing a working implementation is Mode-C code with a different label.

## The Grill

After the test is green, the agent asks — and you answer without looking:

- Why this approach and not the obvious alternative? What does it cost?
- What breaks if this service is down for an hour? If a message arrives twice? Out of order?
- Which line makes this safe under failure, and what happens if you delete it?
- Where does this design get expensive as load grows?

"I would have to look that up" is a legitimate answer; guessing confidently is not.
A weak answer means rework the code, not narrate around it.

## Division of Labour

**Agent — proposes, never decides:** config and wiring · spec and plan
(`superpowers:brainstorming` → `writing-specs` → `superpowers:writing-plans`) · the
design sketch, test plan, and failing test · review, spec first then quality · the grill
· drafting the *context* of a decision. Reading, searching, and running tests need no
approval — they change nothing. Producing an artifact always does.

**Never the agent:** Mode-C code, the ADRs, the end-to-end verification. Avoid
`superpowers:subagent-driven-development` on Mode-C tasks — it auto-writes code.

**You:** all Mode-C code · the ADRs (context → decision → consequences, in `docs/adr/`)
· the end-to-end run by hand, plus a few edge-case tests the agent missed. And four
things "knowing the code" does not cover:

1. **Diagram from memory** — on paper, without looking. The generated mermaid is a
   reference, not a substitute for your hand.
2. **The why, out loud** — rehearse each ADR's trade-off in ~2 minutes. The ADR is the
   script; you perform it.
3. **Cause the failures yourself** — kill Fraud Scoring, send a poison message, watch
   the DLT fill and the recovery happen. "What if X is down for an hour" is answered by
   having seen it.
4. **The technical narrative** — a first-person README account: the hardest problem and
   how you solved it.

## Per-Phase Checklist

```
[ ] brainstorm the phase (you + agent)
[ ] agent: spec   → YOU APPROVE
[ ] agent: plan   → YOU APPROVE
[ ] per task: run The Loop above, all five gates
[ ] YOU: run it end to end by hand
[ ] YOU: cause a failure, observe the recovery
[ ] YOU: write the ADR for the phase's key pattern
[ ] YOU: draw the updated architecture from memory
[ ] update CLAUDE.md "Current status" and the README roadmap
```

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "You're stuck, let me write it" | Stuck is the learning. A hint is a question or a doc link, never a code block. |
| "It's just boilerplate around the real logic" | The wiring *is* the pattern in Kafka and outbox work. Mode A is config, not wiring. |
| "Here's roughly how it would look" | You will type what you just read. That is the agent writing it, one step removed — and a sketch with a body in it is the same move. |
| "The design is obvious, go straight to the test" | Then the sketch is three lines. A test written first *is* the design, made silently by the agent. |
| "The design was approved, so the test follows" | A design fixes the shape; a test fixes exact values and boundaries. Different decisions, different approval. |
| "Write it and I'll change it if I disagree" | Reviewing a written test is editing; approving a plan is deciding. Reverse the order and you inherit the agent's assumptions. |
| "Two steps in one message saves a round trip" | It removes a decision point. The round trip *is* the mechanism. Nor is a streak of approvals standing permission. |
| "Tests pass, so the task is done" | Passing proves it runs. The grill proves you know why. Both, or not done. |
| "I understand it, I just can't phrase it" | If you cannot phrase it, you cannot defend it. Rework until you can. |
| "I'll write the ADR later from the code" | That records what got built, not what was decided — it cannot catch a wrong decision. |
| "This phase is small, skip the failure drill" | Distributed-systems intuition forms only from watching real failures. |

## Red Flags — STOP

- A code block from the agent on a Mode-C task, or a body inside a design sketch
- Two steps in one message, or any artifact for a step you have not approved
- The agent continuing because you did not object rather than because you approved
- An ADR that needed the code open to write
- A phase marked done without the end-to-end run and the failure drill

**All of these mean: the code is not owned. Rework it.**

> Do not ship a phase you cannot explain out loud. Optimise for **defensible
> understanding**, not lines of code shipped.
