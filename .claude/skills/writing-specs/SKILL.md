---
name: writing-specs
description: Use when starting a new phase or feature, when asked to implement or plan something that has no written spec yet, or when reviewing a spec before planning begins
---

# Writing Specs

A spec answers **what** and **why** before anyone decides **how**. It is the artifact the user approves; the plan and the code are downstream of it.

## The Iron Law

```
NO PLAN AND NO CODE WITHOUT AN APPROVED SPEC
```

**Violating the letter of this rule is violating the spirit of it.**

```
brainstorm → SPEC → user approves → plan → user approves → code
```

Each arrow is a stop. If the user says "implement X" and no spec exists, the correct first response is a spec — not code, and not a plan.

Wrote code first? The code is a draft, not a decision. Write the spec, then check the code against it.

**Skip the spec only for:** a typo, a rename, a one-line fix, or a change fully determined by an already-approved spec.

## Rationalizations — all of these mean STOP and write the spec

| Excuse | Reality |
|---|---|
| "The requirements already exist, just scattered" | A spec is one document approvable in one read. If you assemble it mentally, so must everyone else. |
| "We decided all this in conversation" | Chat is not reviewable and does not survive the session. |
| "There's an ADR / architecture doc covering it" | Those record *past* decisions. A spec states what *this change* does. |
| "The user asked for code, not a spec" | They asked for working software. The spec is how you build the right thing. |
| "It's a small change" | Then the spec is short. Short spec, not no spec. |
| "I'll write the spec after, from the code" | That documents what you built, not what was intended — it cannot catch a wrong decision. |
| "The plan covers the design anyway" | A plan buries decisions inside task steps, where nobody reviews them as decisions. |

## Required Structure

Save to `docs/superpowers/specs/YYYY-MM-DD-<feature>-design.md`. All nine sections, in order:

| # | Section | Contains |
|---|---|---|
| 1 | **Goal** | 1–2 sentences. The business or technical objective. |
| 2 | **Scope** | Bullets: what is in. |
| 3 | **Non-goals** | Bullets: what is explicitly out, and which phase owns it. |
| 4 | **Architecture** | Main technical choices, each **justified**. |
| 5 | **Components** | Breakdown into modules / services / agents. |
| 6 | **Data flow** | Key sequences — text or ASCII diagram. |
| 7 | **Error handling** | Expected error cases and how each is handled. |
| 8 | **Testing** | Strategy: unit, integration, e2e. |
| 9 | **Open questions** | What is still to decide, with the options. |

**An empty section is justifiable; a missing one is not.** Write `N/A — reason` rather than deleting the heading. Deleting hides a decision; `N/A — no external calls in this phase` states one.

**Non-goals is what makes a spec reviewable.** Anyone can list what a feature does; stating what it deliberately does *not* do is the part a reviewer can push back on. An empty Non-goals is a red flag.

## Tone

- **Factual.** No "revolutionary", "next-gen", "seamless".
- **Present or imperative.** "The consumer commits the offset", not "we could have the consumer commit".
- **Short beats long.** One or two pages. Longer usually means two specs wearing a trenchcoat.

## Quality Bar

A spec passes review when every non-trivial choice has an explicit **why**, **trade-offs** are stated (why this over another reasonable option), **Non-goals** is filled in, **Open questions** are owned rather than hidden, and a reader with no context understands the **Goal** in 30 seconds.

## Anti-patterns

- Describing the *how* before the *why*
- Pseudo-code or function signatures — those belong in the plan
- Implicit decisions: "we'll use X" with no justification
- Several unrelated features in one spec
- Writing it and not showing it — an unapproved spec is a draft

## Minimal Template

```markdown
# <Feature title>

## Goal
<1-2 sentences>

## Scope
- ...

## Non-goals
- ...

## Architecture
<main choices + why>

## Components
- **<name>**: <role>

## Data flow
<sequence or diagram>

## Error handling
- <case>: <handling>

## Testing
- Unit: ...
- Integration: ...
- E2E: ...

## Open questions
- ...
```

## Linking to Other Skills

- **Before writing the spec** — **REQUIRED SUB-SKILL:** `superpowers:brainstorming` to frame the need. A spec written before the need is framed documents the first idea, not the right one.
- **After the spec is approved** — **REQUIRED SUB-SKILL:** `superpowers:writing-plans` to decompose it into TDD-shaped tasks. The spec says what and why; the plan says in what order.
- **Throughout** — `superpowers:verification-before-completion` governs any later "done" claim, including "the spec is complete".
