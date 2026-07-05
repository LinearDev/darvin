---
name: implementator
description: Use when a high-level plan (from the sibling plan skill), an approved spec, or settled requirements need to be turned into a detailed, executable implementation plan before any code is written. NOT for exploring intent (that is the plan skill) and NOT for executing (that is the executor skill).
---

# Implementator — write the actual implementation plan

Turn a settled high-level plan into an implementation plan an executor can build from without asking anything. The consumer of this document is the sibling `executor` skill, which dispatches each task to the CHEAPEST model available with zero session context — so every task must stand entirely on its own text. If a task needs judgment, taste, or repo knowledge that isn't written in the task, the task is not done.

**REQUIRED BACKGROUND:** `../../references/ttt.md` (relative to this SKILL.md) — TTT governs this skill: the implementation plan inherits and re-surfaces the high-level plan's open questions and assumptions; detailing that quietly resolves an open question by picking an answer is a Trust violation.

## Input gate — plan first, details second

The input is the high-level plan produced by the sibling `plan` skill (or an equivalently settled spec). Before detailing:

- **Check its question ledger.** Every plan-shaping question must be answered or explicitly accepted as open by the user. An open question that changes a task's shape BLOCKS that task — mark the task `blocked-on: Q<n>` rather than guessing an answer.
- If there is no high-level plan and the request is still vague, route to the `plan` skill first — detailing an uninterrogated idea produces confident nonsense.
- Ground exactly as the sibling skills do — starting with the investigate skill's repo state gate (default branch, fetched, up to date; anything else reported first): each in-scope repo's local knowledge base at its convention paths (the architecture map at `docs/architecture.md`, feature files under `docs/darvin/features/`), then the external docs its `docs/local.config.json` index links; if the map is missing, run the sibling `architect` skill first.

## Write for the cheapest executor

**REQUIRED SUB-SKILL:** superpowers:writing-plans — it is the format authority (its `docs/superpowers/plans/` save path is overridden by the darvin path below): bite-sized steps (one action, 2–5 minutes), TDD cycle per task (failing test → verify fail → minimal code → verify pass → commit), exact file paths, complete code in every code step, exact commands with expected output, Interfaces blocks (Consumes/Produces with exact signatures — a task's implementer sees ONLY their task), and the No Placeholders rule ("TBD", "handle edge cases", "similar to Task N" are plan failures).

This skill tightens it further, because the executor's implementers are minimal-context cheap models:

- **Zero-inference rule**: every value an implementer needs is IN the task — table/column names resolved from the canonical schema (never "check the schema"), the repo's exact gate commands with expected output (from the architecture map's Makefile/CI targets), error codes from the project taxonomy, naming copied from the surrounding code.
- **Contract mirroring is spelled out**: when a contract (schema, event payload, error enum) is duplicated across repos, the plan contains one task per consumer repo — never a note saying "remember to mirror".
- **Per-task verification is executable**: each task ends with the exact command(s) proving it done and the expected output — the executor's controller re-runs these, it does not trust the implementer's word (Truth).
- **Commit steps are drafts, never actions**: keep writing-plans' per-task Commit steps with fully drafted messages, and note in the plan header that the executor never runs them — each becomes a drafted commit the dev reviews and applies (the darvin no-auto-commit rule in `ttt.md`).
- **Keep writing-plans' Global Constraints header section** (even if it's short): the executor sends it to every implementer alongside the task text — a constraint that lives only in prose elsewhere never reaches them.
- **The LAST task is always the knowledge-base update** (REQUIRED — a plan without it is incomplete): update the affected `docs/darvin/features/<feature>.md` files (create one for a new feature) and the architecture map sections the change invalidates. Never touch `docs/local.config.json` — local docs are discovered by convention, and plans/specs never appear in it. Spell out WHICH files and WHICH sections, like any other task — "update the docs" with no targets is a placeholder.

## Carry the ledger forward

The implementation plan document starts with a **Carried context** section: the high-level plan's decisions (linked, not re-argued), its surviving open questions (each mapped to the tasks it blocks or the ones it can't affect), and its `assumed`-graded claims that tasks now depend on. New questions discovered while detailing are routed exactly as in the `plan` skill: self-answer from code/docs with evidence, batch the user-owned ones, carry the rest as open — never a silent guess buried in a task.

## Save and register

Save to `docs/darvin/plans/YYYY-MM-DD-<feature>.md` inside the repo that owns the feature — same repo as the high-level spec, which lives in `docs/darvin/spec/` (user preference overrides). The spec stays — the two documents cross-link. Do NOT touch `docs/local.config.json` — it links EXTERNAL knowledge docs only; plans and specs MUST NOT appear in it.

## Self-review before handing over

Run writing-plans' self-review (spec coverage, placeholder scan, type consistency across tasks), then two more passes:

- **Cheap-executor test**: for each task, ask "could a competent developer with ZERO knowledge of this repo — and no ability to ask questions — complete this from the task text alone?" A "they'd probably figure it out" is a fail; write the missing detail in.
- **TTT pass**: every carried open question still visible and mapped to its blocked tasks? Every assumption a task depends on still graded and stated? Nothing resolved by silent fiat?

## Boundaries

- This skill writes the plan document ONLY — no code, no branches, no commits. Execution is a separate explicit authorization via the sibling `executor` skill.
- Never connects to the database; a data question found while detailing becomes handed-over SQL, exactly as in the sibling skills.
- Capability failures (checkout, docs index) route to the sibling `preflight` skill.
