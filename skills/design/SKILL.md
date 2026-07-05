---
name: design
description: Use when a product's high-level architecture needs to be designed before feature specs exist - "design the architecture", "how should we structure this product/service", a greenfield product from requirements, or a new epic/capability layered on an existing codebase. NOT reverse-mapping existing code into a knowledge base (that is the architect skill) and NOT per-ticket implementation planning (that is the plan skill).
---

# Design — the product architecture, forward

Design the high-level architecture of a product the way a staff engineer does: settle the systems, boundaries, data, and contracts BEFORE any feature is specced or any code is written. This is the forward-design mirror of the sibling `architect` skill — `architect` READS existing code into a knowledge base; `design` WRITES the architecture the product should have. The output is the product's system map plus the **feature inventory** that the sibling `feature` skill turns into feature specs, one at a time.

**REQUIRED BACKGROUND:**
- `../../references/ttt.md` (relative to this SKILL.md) — Truth, Trust, Transparency, the constitution of the whole skill set. Applied here: every claim about EXISTING code carries an evidence grade (`verified` with `file:line` / `inferred` / `assumed` / `unknown`); a genuine design DECISION between real alternatives is surfaced to the user, never made silently; the discarded alternatives, assumptions, and risks ship inside the architecture document.
- `../../references/project-config.md` — where the architecture lives (the docs repo), how `project.config.json` binds it, and the dual-resolution `local.config.json` the output is registered in.

## Two modes — detect from the request

- **greenfield** — a new product with no code yet. If intent itself is unexplored (a vague "let's build X"), run superpowers:brainstorming BEFORE this skill — design is not the place to discover what the product IS. Most claims here are DECISIONS, not verified facts: grade them honestly (`assumed` / decided-with-rationale), never dress a fresh choice as an established truth.
- **brownfield** — a new epic or capability layered on an existing codebase (or a first architecture for a product whose code already exists). Ground on the sibling `architect` skill's knowledge base and design the new capability ON TOP of what runs — every statement about current behavior is `verified` against the code, and a design that contradicts the existing system is flagged, not quietly assumed away.

## Ground first

1. **Read `project.config.json`** (per `project-config.md`) to resolve the docs repo (the knowledge home) and, in brownfield, the code repos in scope. If it is missing, run the sibling `preflight` skill's setup mode to establish the binding first — designing to an unknown docs home means the output lands nowhere the next session can find it.
2. **Repo state gate** (brownfield) — exactly as the sibling `investigate` skill: each in-scope repo on its default branch (`main` / `master` / `dev` per `origin/HEAD`), fetched and up to date; anything else (other branch, dirty, diverged) reported before work, never silently switched; a fetch that cannot reach the host leaves freshness unverified and the document header says so.
3. **Read the existing knowledge base** (brownfield) — the `architect` map (`docs/architecture.md` in the system-view owner) and the feature files (`docs/darvin/features/`), then the external docs each repo's `docs/local.config.json` links. If no map exists and there IS code, run `architect` first — designing on an unmapped codebase is guesswork.

## The question ledger — same engine as the plan skill

Generate the architecture-shaping questions EXHAUSTIVELY before drawing anything: product scope and boundaries (what is in, what is explicitly out), the systems/services and why they are split that way, data ownership (who is the source of truth for each entity), synchronous vs asynchronous seams, external integrations and third-party dependencies, cross-cutting concerns (auth, config, observability, error taxonomy), scale/volume assumptions, and sequencing (what must exist before what). Then TRIAGE each — in order:

1. **Answer it yourself** from requirements, the existing code (brownfield), and the docs. Record the answer with its evidence grade.
2. **Route it to the user** when it is genuinely theirs — a product boundary, a build-vs-buy call, taste between real architectural alternatives. Batch them (one round-trip), lead with the option you would pick and one line of why, then the concrete alternatives.
3. **Carry it as an open question** when neither source can answer it now — with its impact ("changes the service split if answered no") and the cheapest way to resolve it. A question the user declines NEVER becomes a silent guess.

## Output — the architecture document

Write `<docs-repo>/architecture.md` (Markdown, diagrams in fenced ```mermaid blocks so the docs host renders them). Content contract:

```markdown
# <Product> Architecture
Designed on YYYY-MM-DD. Mode: greenfield | brownfield (verified against the repos on YYYY-MM-DD).

## Context & goals        — what the product is, the problem, non-goals
## System topology        — services/components and their seams (```mermaid graph)
## Component boundaries    — each unit: responsibility, what it owns, what it depends on
## Data model & ownership  — entities, source of truth per entity, stores
## Contracts & integrations — sync APIs, async events, external systems (```mermaid where it clarifies)
## Cross-cutting concerns  — auth, config/secrets surface, observability, error taxonomy
## Feature inventory       — the features this architecture decomposes into (the feature skill's input; see below)
## Sequencing & dependencies — what must be built before what
## Decisions               — each real choice, the alternatives, why the winner won
## Assumptions & evidence grades — every load-bearing claim: verified (file:line) / inferred / assumed / unknown
## Risks & open questions  — what can go wrong, blast radius, the not-designed-yet list
```

The **feature inventory** is the load-bearing hand-off to the `feature` skill: a table of features, each with a one-line scope, the repos/components it touches, its dependencies on other features, and a stable slug (`feature`'s `features/<slug>.md` filename). A feature the architecture implies but the inventory omits is a gap — the inventory is the complete decomposition, not a highlights list.

## Register the knowledge, so the next session finds it

- The architecture lives in the docs repo; register it into EACH in-scope code repo's `docs/local.config.json` as a dual-resolution entry (`path` + `remote`, per `project-config.md`) so a session working in any code repo reaches it. Follow the `architect` skill's index rules — external docs only, `name`/`path`/`description` required, never register a repo's own convention docs.
- Cross-link: the docs repo `README.md` indexes the architecture and the specs dir for human navigation.
- Refresh, never blind-rewrite (brownfield re-design): update only what the change touches, PRESERVE human edits, keep stable slugs and paths (the `feature` skill and older sessions reference them), and re-date what was re-verified — the `architect` refresh discipline applies here too.

## Boundaries

- **Documentation only** — no code, no scaffolding. Per the no-auto-commit rule (`ttt.md`), the written files (in the docs repo, and the `local.config.json` edits in code repos) are DRAFTED commits listed for the dev, never committed by this skill.
- **The docs repo is a project folder like any other** — write into the cloned sibling; never create worktrees, repo copies, or temp clones. Pushing the docs repo to its remote (so the rendered diagrams are visible to the team) is a SEPARATE explicit instruction, never implied by "design it".
- Never connects to the database or the runtime — runtime truth is the `investigate` skill's territory; a runtime-only fact is recorded `UNKNOWN`.
- The architecture is the deliverable. The next stages are separate, explicitly-invoked steps: the sibling `feature` skill details one feature from the inventory; `ticketize` splits a feature spec into tracker tickets.
- Capability failures (docs repo binding, checkout) route to the sibling `preflight` skill.
