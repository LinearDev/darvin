---
name: architect
description: Use when a project's architecture knowledge base needs to be initialized or refreshed - "init the architecture", "map this project", "build the knowledge base", a codebase with no docs/darvin knowledge base yet, or when preflight / investigate / plan report the architecture map missing, incomplete, or stale.
---

# Architect — initialize the project knowledge base

Read the WHOLE project — every repo in the checkout — and write the knowledge base other skills read instead of re-discovering the codebase each session: the system architecture map, a knowledge file per feature, and each repo's documentation index. This skill is the WRITER of the ground truth that `plan`, `implementator`, `executor`, `investigate`, and `preflight` consume; nothing here is for a human reader first — it is for the next LLM session.

**REQUIRED BACKGROUND:** `../../references/ttt.md` (relative to this SKILL.md) — TTT applied to knowledge-base writing: every fact in these docs is `verified` against the code with a concrete path (these files are read as truth later — an unverified claim here poisons every future session); a gap is written as `UNKNOWN: <what> — <cheapest way to resolve>`, never filled with a plausible guess; every document is date-stamped.

## Discover, then sweep — the whole project, not the interesting parts

1. **Repo state gate first**: each repo must sit on its default branch (`main` / `master` / `dev`, per `origin/HEAD`) and be up to date (`git fetch`; fast-forward only if clean and behind; anything else — other branch, dirty, diverged — is reported before sweeping; a fetch that cannot reach the git host leaves freshness unverified — the sweep proceeds and the map header says so). If the dev explicitly chooses to sweep the current branch, proceed — and the map/feature headers then record the branch and commit they were verified against, since a knowledge base silently built from a feature branch poisons every future session.
2. Enumerate the repos in the target checkout (every sibling project dir — frontend, backend services, workers, contracts, infra).
3. Sweep EACH repo systematically — structure and entry points (`main`/routes/consumers/crons), dependency manifests, config and env surface, data layer (ORM schema + migrations), integrations (HTTP clients, brokers, caches, third-party APIs, chains), inter-repo contracts, tests, build/deploy files. Parallel Explore/read-only subagents per repo are the right tool for coverage — but the architect VERIFIES every load-bearing claim a subagent returns (open the cited file) before writing it into the knowledge base; a subagent's summary is a lead, not evidence.
4. Coverage is explicit: the map lists every repo swept AND anything skipped or truncated, with why (Transparency — silent partial coverage reads as full coverage).

## Outputs — three layers, all registered

**1. The system architecture map** — `<owning repo>/docs/architecture.md` (the repo that owns the system view; siblings link to it). For a multi-repo product with a dedicated docs repo (see `../../references/project-config.md`), the owner IS that docs repo and the map is `<docs-repo>/architecture.md` at its root — the SAME document the sibling `design` skill initializes forward; here `architect` refreshes and verifies it against the code, it does not create a competing map. Content contract: `../../references/architecture-map.md`, sections 1–7 (service inventory, topology, schema source of truth, event contracts, errors/logging + correlation keys, key flows with silent-drop tables, ops gotchas). Header: `Verified against the repos on YYYY-MM-DD. When code and this doc disagree, the code wins.`

**2. Feature knowledge files** — `<repo>/docs/darvin/features/<feature>.md`, one per major feature/flow, in the repo that owns the feature. These are the per-feature knowledge base the other skills read first when a request names a feature. Contract per file:

```markdown
# <Feature>
Verified against the code on YYYY-MM-DD.

## What it does            — 2-3 sentences, user-visible behavior
## Entry points            — routes / consumers / crons / UI screens, each with file:line
## Flow                    — numbered end-to-end path across files/services
## Data                    — tables/columns touched, status enums, correlation keys
## Contracts & integrations — events published/consumed, external APIs, sibling-repo seams
## Failure points          — silent drops, validation rejects, known gotchas
## Tests                   — where the feature's tests live; what is NOT covered
## Unknowns                — UNKNOWN: <what> — <cheapest way to resolve>
```

**3. The external-docs indexes** — create or update EACH repo's `docs/local.config.json` (per-project, at that repo's root). The index links knowledge docs that live OUTSIDE the repo into its local knowledge base — e.g. the frontend repo links the backend-owned architecture map. It NEVER registers the repo's own docs: local knowledge files are discovered by convention (`docs/architecture.md`, `docs/darvin/features/`), and working documents (plans, specs, investigation outputs) never appear in any index. A repo with nothing external to link gets `{"docs": []}`. The schema is the one `preflight`'s `docs-config` probe validates (see `../../references/capabilities.md`) — do not invent another:

```json
{
  "docs": [
    { "name": "backend-architecture", "path": "../backend-proj/docs/architecture.md", "description": "system map owned by the backend: topology, schema source of truth, contracts, key flows" },
    { "name": "backend-feature-<slug>", "path": "../backend-proj/docs/darvin/features/<feature>.md", "description": "the BE half of <feature>" }
  ]
}
```

`name`/`path`/`description` are required per entry (`path` relative to that repo's root, typically reaching outside it); additional fields are allowed but never replace these.

## Refresh mode — never a blind rewrite

When a knowledge base already exists: verify each section/file against the current code, update only what drifted, PRESERVE human edits, keep stable names/paths (other skills and older sessions reference them), and re-date what was re-verified. A feature that disappeared from the code gets its file marked `REMOVED from code on <date>` — history explained beats history erased. Report what changed vs. what was already accurate.

**Change-scoped refresh** — the after-change entry point the sibling skills use (executor after a run, investigate after a fix, or the dev after any bug fix / update): given a diff or a described change, update ONLY the feature files and map sections that change touches — re-verify them against the new code, adjust failure points (a fixed bug leaves the failure-points list; a new behavior enters the flow), and re-date just those files. No full re-sweep unless the change redraws topology (new service, new broker, new shared table).

## Boundaries

- Writes documentation files ONLY — no code changes; and per the no-auto-commit rule (`ttt.md`), the written files are listed for the dev, never committed by this skill.
- Static reading only: never connects to the database or the runtime (env files are read for wiring facts, never used to connect) — runtime truth is the `investigate` skill's territory, and runtime-only facts are recorded as `UNKNOWN`.
- Capability failures (checkout) route to the sibling `preflight` skill.
