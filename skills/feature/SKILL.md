---
name: feature
description: Use when one feature from the product architecture needs a detailed, reviewable feature spec before it is broken into tickets - "spec out feature X", "write the feature doc for wallet-linking", turning one item of the design skill's feature inventory into an implementable specification. NOT high-level product architecture (that is the design skill) and NOT the per-ticket implementation plan a dev writes after picking up a ticket (that is the plan skill).
---

# Feature — one feature from the architecture, specified to the ticket boundary

Take ONE feature from the product architecture's feature inventory and specify it the way a senior engineer writes it up for the team: what the feature does, how it behaves, what it touches, and what "done" means — at product/team altitude, reviewable before anyone breaks it into work. The output (a feature spec) is consumed by the sibling `ticketize` skill (which splits it into tracker tickets) and, later, by each dev's `plan` skill when they pick a ticket up. A feature spec describes WHAT the whole feature is; a `plan` describes HOW one picked-up ticket gets built — different altitude, author, and lifecycle.

**REQUIRED BACKGROUND:**
- `../../references/ttt.md` (relative to this SKILL.md) — Truth, Trust, Transparency. Applied here: every claim about existing behavior/contracts is evidence-graded (`verified` with `file:line` / `inferred` / `assumed` / `unknown`); a product-behavior choice the user owns is surfaced, never decided silently; the open questions, assumptions, and out-of-scope cuts ship inside the spec.
- `../../references/project-config.md` — the docs repo the feature spec is written to, and the dual-resolution `local.config.json` it is registered in.

## Input gate — architecture first, feature second

The input is ONE feature from the `design` skill's feature inventory in the product design doc. Before specifying:

- If there is no architecture / feature inventory, run the sibling `design` skill first — a feature spec with no architecture above it invents boundaries that the architecture should own.
- Read `project.config.json` to resolve the docs repo; if missing, run `preflight`'s setup mode.
- **Repo state gate + grounding**, exactly as the sibling `investigate` skill: each in-scope repo on its default branch, fetched and up to date (anything else reported first); then read the product design doc, the relevant `docs/darvin/features/<feature>.md` knowledge files for the repos this feature touches, and the external docs each repo's `docs/local.config.json` links. The feature spec is written against verified current behavior, not memory.

## The question ledger — the engine, same as plan

Generate the feature's questions EXHAUSTIVELY, then TRIAGE each in order — self-answer from the architecture/code/docs (with evidence), route the genuinely user-owned ones to the user (batched, recommended-option-first), carry the rest as explicit open questions with their impact. Sweep: exact scope and the explicit out-of-scope, user-facing behavior and states, the flows end to end, the data and contracts touched (verified against the canonical schema and the code, never recalled), acceptance criteria (what proves each behavior), dependencies on other features and their sequencing, failure modes and edge cases, rollout/reversibility. A user-owned product decision resolved silently is a Trust violation — mark it a question or a decision row, never a buried assumption.

## Output — the feature spec

Write `<docs-repo>/features/<slug>.md` (the slug from the architecture's feature inventory; Markdown, flow diagrams in fenced ```mermaid blocks). Content contract:

```markdown
# <Feature>
Written on YYYY-MM-DD. Architecture: <link to the product design doc, feature-inventory row>.

## Summary & goal          — 2-3 sentences: what this feature is and the outcome it delivers
## User-facing behavior     — states, screens/endpoints, what the user sees and can do
## Scope / out of scope     — explicitly in, and explicitly cut (so nobody discovers the cut in review)
## Flows                    — end-to-end paths across services (```mermaid sequence where it clarifies)
## Data & contracts         — tables/columns, enums, events, APIs this touches; verified (file:line) in brownfield
## Acceptance criteria      — testable, numbered; each ticket's Definition of Done draws from these
## Dependencies             — other features, sequencing, contracts that must land first
## Question ledger          — self-answered · asked-user · open (collapsed is fine, hidden is not)
## Assumptions & evidence grades — every load-bearing claim graded
## Risks & open questions   — what can go wrong, blast radius, the not-specified list
```

The **acceptance criteria** are load-bearing: `ticketize` draws each ticket's Definition of Done from them, so they must be testable and complete — "works correctly" is a placeholder, "a linked wallet address is rejected if already linked to another user, returning error `WALLET_TAKEN`" is a criterion.

## Register and cross-link

- The feature spec lives in the docs repo; register it into each in-scope code repo's `docs/local.config.json` as a dual-resolution entry (`path` + `remote`) so a session in that repo reaches it — following the `architect` index rules (external docs only, required fields, no self-registration).
- Cross-link the feature spec to its architecture feature-inventory row and update the docs repo `README.md` navigation.

## Self-review before handing over

- **Ticket-ready test**: could `ticketize` split this into work units — each with a clear change and a testable DoD — from the feature spec's text alone? A section that would force ticketize to guess scope is underspecified; fill it in.
- **TTT pass**: every load-bearing claim graded with evidence? Every user-owned behavior decision surfaced rather than made? Every cut listed in out-of-scope?

## Boundaries

- **Feature spec document only** — no code, no tickets (that is `ticketize`), no branches. Per the no-auto-commit rule (`ttt.md`), the written spec and the `local.config.json` edits are DRAFTED commits listed for the dev; pushing the docs repo is a separate explicit instruction.
- **Docs repo is a project folder** — write into the cloned sibling; never worktrees, copies, or temp clones.
- Never connects to the database — a data question needing prod state is SQL handed to the dev, exactly as in the sibling skills.
- Capability failures (docs repo binding, checkout, docs index) route to the sibling `preflight` skill.
