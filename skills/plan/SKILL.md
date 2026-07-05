---
name: plan
description: Use when a task or feature needs a high-level implementation plan before any code is written - "plan this feature", "how would we build X", a requirements doc or ticket handed over, or scoping work whose approach is not yet settled.
---

# Plan a task or feature — question-driven, TTT

Develop a high-level implementation plan the way a senior engineer does: interrogate the task before designing it. The plan is built by generating MANY questions, answering every one you can from the code and docs yourself, routing the plan-shaping remainder to the user, and carrying the rest as explicit open questions. The plan is the deliverable — implementation is a separate authorization.

## TTT — the darvin constitution, applied to planning

**REQUIRED BACKGROUND:** read `../../references/ttt.md` (relative to this SKILL.md) — Truth, Trust, Transparency is the main rule of the whole skill set, and this skill is its fullest expression. Applied here:

- **Truth** — every load-bearing claim in the plan carries an evidence grade (`verified` with `file:line` / `inferred` / `assumed` / `unknown`).
- **Trust** — a choice between real alternatives (data model, API shape, migration strategy, scope cut) is surfaced as a question or a recommended-decision row, never made silently.
- **Transparency** — the question ledger (all routes, including self-answered), assumptions, risks, discarded alternatives, and the not-investigated list ship inside the plan document. An unflattering finding ("the request contradicts the code") is reported, not smoothed over.

## Ground first

Before generating questions, ground exactly as the sibling `investigate` skill does — starting with its repo state gate (each repo on its default `main`/`master`/`dev` branch, fetched and up to date; anything else reported before work): read each in-scope repo's local knowledge base at its convention paths (the architecture map at `docs/architecture.md`, the relevant feature files under `docs/darvin/features/`), then follow the external docs its `docs/local.config.json` index links; if no map exists, run the sibling `architect` skill first — a plan on an unmapped codebase is guesswork. If intent itself is unexplored (a vague "let's build X"), run superpowers:brainstorming BEFORE this skill.

## The question ledger — the engine of the plan

Generate questions EXHAUSTIVELY before designing anything. Sweep every dimension: intent & scope (what problem, for whom, what's explicitly out), current behavior (what does the code do today — verify, don't recall), contracts (APIs, events, schemas this touches; who else consumes them), data (migrations, backfills, volumes), infra & config (env, secrets, deploy surface), failure modes (what breaks, idempotency, replays), testing (how each part is proven), rollout (feature flags, ordering, reversibility). A short list means you stopped early — keep generating until the dimensions are covered, not until the list feels long enough.

Then TRIAGE every question through this routing — in order:

1. **Answer it yourself from the code and docs.** This is the default route and where most questions must die. Read the source, the index's docs, the schema, the git history. Record the answer WITH its evidence in the ledger. A question a reachable source could have answered but that you passed to the user instead is a miss — you are the first dev you ask.
2. **Route it to the user** when only they can answer: intent, priorities, product behavior, scope cuts, taste between real alternatives. Batch them (one round-trip, not a drip), and make each answerable: lead with the option you would pick and one line of why, then the concrete alternatives — answerable with a letter or "yes". Never pad the batch with questions route 1 should have eaten; the user's attention is the scarce resource, spend it only on what is genuinely theirs.
3. **Carry it as an open question** when neither source can answer it now (needs a prod experiment, a third party, a decision blocked on something else) — with its impact ("blocks task 4"; "changes the schema if answered no") and the cheapest way to resolve it. A question the user declines or cannot answer moves here too — NEVER becomes a silent guess.

The ledger is part of the plan document — all three categories, including the self-answered ones (collapsed is fine, hidden is not). That is TTT applied: the user sees what was asked, what was found, and what is still open.

## The plan document

Use superpowers:writing-plans for the task/step format (exact paths, complete code in steps, TDD cycle per task, no placeholders — "TBD" and "handle errors appropriately" are plan failures). This skill ADDS the required sections around it:

```markdown
# <Feature> Implementation Plan

**Goal / Architecture / Tech stack** (per writing-plans header)

## Question ledger
| # | Question | Route | Answer / Status | Evidence / Impact |
(self-answered · asked-user · open)

## Assumptions & evidence grades
Every load-bearing claim: verified (file:line) / inferred / assumed / unknown.

## Decisions
Choices made, each with the alternatives considered and why the winner won.
Decisions that belong to the user and are still theirs are questions, not decisions.

## Risks & unknowns
What can go wrong, blast radius, and the not-investigated list.

## Tasks
(writing-plans format — bite-sized, test-first, exact files)

## Out of scope
Explicitly cut, so nobody discovers the cut during review.
```

Save to `docs/darvin/spec/YYYY-MM-DD-<feature>.md` inside the repo that owns the feature (user preference overrides — same convention as superpowers' `docs/superpowers/plans/`). Do NOT touch `docs/local.config.json` — it links EXTERNAL knowledge docs only; specs, plans, and investigation outputs MUST NOT appear in it.

## Self-review before handing over

Run writing-plans' self-review (spec coverage, placeholder scan, type consistency), plus the TTT pass: does every load-bearing claim carry a grade with evidence? Is every user-owned decision surfaced rather than made? Would the user learn anything later that the plan could have told them now? If yes — fix the plan, not the phrasing.

## Boundaries

- The plan is the deliverable. Do NOT start implementing, do NOT create branches/tickets. The next stages are separate, explicitly-authorized steps: the sibling `implementator` skill details this plan into an executable implementation plan, and the sibling `executor` skill builds it.
- The planner never connects to the database — a data question that needs prod state is SQL handed to the dev, exactly as in the sibling `investigate` skill.
- If a needed capability fails mid-plan (checkout, docs index), invoke the sibling `preflight` skill for that capability id.
