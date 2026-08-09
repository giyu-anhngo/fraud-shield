# Workspace setup — 5 layers

How this repo is set up for Claude Code — five layers, sized for *this* project.

## The five layers

| Layer | What it answers | What carries it here |
|---|---|---|
| 1 PROCESS | *How do we work?* | superpowers + mattpocock-skills + `.claude/skills/` |
| 2 DOMAIN | *What does the business mean?* | `docs/business-overview.md`, `docs/architecture.md`, `docs/adr/` |
| 3 CODE INTELLIGENCE | *How does the code connect?* | code-review-graph — an experiment, see below |
| 4 GROUND TRUTH | *What is true about this repo?* | `CLAUDE.md`, `README.md`, `AGENT-WORKFLOW.md` |
| 5 EXECUTION | *Can the agent actually run it?* | `.claude/settings.local.json`, pre-commit, gitleaks |

## Layer 1 — PROCESS: superpowers + mattpocock-skills + local skills

Three skill sets: **`superpowers`** (workflow discipline), **`mattpocock-skills`** (engineering
skills — **grilling** serves this project's learning mode), and **`.claude/skills/`** (written
for this repo, versioned with it).

| Situation | Skill |
|---|---|
| New feature, unclear shape | `superpowers:brainstorming` |
| Need is framed, nothing written | `writing-specs` (local) |
| Spec approved, need steps | `superpowers:writing-plans` |
| Writing the code | `superpowers:test-driven-development` |
| Something is broken | `superpowers:systematic-debugging` |
| About to say "done" | `superpowers:verification-before-completion` |
| Before merging | `superpowers:requesting-code-review` |
| Need isolation | `superpowers:using-git-worktrees` |

The first three rows are a gate, not a menu: **no plan and no code without an approved spec**.

Specs land in `docs/superpowers/specs/`, plans in `docs/superpowers/plans/`.

## Layer 2 — DOMAIN

Already present, no action needed:

- `docs/business-overview.md` — what fraud detection means here
- `docs/architecture.md` — how the pieces fit
- `docs/adr/` — decision records (context → decision → consequences)

`CLAUDE.md` already instructs: write an ADR for each major pattern. Keep doing that; the ADRs
*are* this layer.

## Layer 3 — CODE INTELLIGENCE: code-review-graph

`code-review-graph` (`crg`) builds a persistent graph of how the code connects, and is used for:

- **Spring DI resolution** — `@Bean`, `@Autowired`, constructor injection edges.
- **Lombok constructor edges** — `@RequiredArgsConstructor` / `@AllArgsConstructor`.
- **HTTP endpoint indexing** — `@GetMapping` and friends.
- **Blast-radius / risk scoring** — what a change touches, weighted by git churn.

Deliberately an experiment at this size — Grep/Read is adequate for a small repo, so if the
graph does not help, delete `.code-review-graph/` and lose nothing.

## Layer 4 — GROUND TRUTH

`CLAUDE.md` holds the durable facts; `README.md` is the human entry point; `AGENT-WORKFLOW.md`
splits the work between agent and user in learning mode.

The toolchain constraints an agent gets wrong by default — the JDK and the per-service
wrapper — live in `CLAUDE.md`, which is the file that always gets loaded.

A **fact** is durable and belongs here. A **state** ("the build passed") expires — re-test it.

## Layer 5 — EXECUTION

Already in place:

- `.claude/settings.local.json` — permissions, plus two `PreToolUse` hooks on every
  `git commit` / `git push`: one pauses for the commit message and file changes to be
  reviewed, the other **blocks outright** if the staged diff contains a machine-specific
  path or a private project name.
- `.pre-commit-config.yaml` + `.gitleaks.toml` — secret scanning before commit
- `.env` is gitignored; `.env.example` is the committed template
- `docker-compose.yml` + `infra/` — local runtime

Principle for permissions: widen **read/analyse** commands freely, keep **write/delete** off
the allowlist; prune it early.
