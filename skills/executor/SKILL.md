---
name: executor
description: Use when an approved implementation plan (from the sibling implementator skill, or an equivalent task-by-task plan document) should actually be built - the user says "execute the plan", "build it", "implement the plan". NOT for writing or revising plans (plan / implementator skills) and NOT before the user explicitly authorizes execution.
---

# Executor — build an implementation plan via cheap subagents, gated by a high-effort review

Execute an approved implementation plan task-by-task with fresh, minimal-context subagents on the cheapest model that can do the work — then gate the whole result behind a `/code-review` pass run at HIGH effort on the normal (session) model. Cheap hands, expensive judgment.

**REQUIRED BACKGROUND:** `../../references/ttt.md` (relative to this SKILL.md) — TTT applied here: per-task outcomes reported faithfully (a failed task is reported failed, an escalated model is reported escalated), review findings never silently dropped, and nothing claimed done that its verification command didn't prove.

## Entry gate

Execution starts ONLY on the user's explicit instruction, against an existing implementation plan document. No plan → route to `plan` / `implementator` first. A plan whose tasks carry `blocked-on: Q<n>` markers executes only the unblocked tasks; blocked ones are reported, never improvised around.

**Commits are the dev's — always (the darvin no-auto-commit rule, `ttt.md`).** Implementer subagents NEVER run the plan's Commit steps; no subagent and no controller ever runs `git commit`. Work accumulates in the project folder on the work branch: at each task boundary the controller records a drafted commit (the plan's drafted message + the file list), and a fix subagent's changes fold into the drafted commit of the task they amend (noted in its message). The run ends by presenting the drafted commit set for the dev to review and apply. This deliberately overrides the commit steps in superpowers:writing-plans/subagent-driven-development output — the steps become drafts, never actions.

## Process — subagent-driven, in the project folder

**Workspace: the project folder itself, ONLY.** Never create `.worktrees/` directories, `git worktree` checkouts, repo copies, or temp clones — this deliberately overrides superpowers:using-git-worktrees and subagent-driven-development's isolation advice. Before the first task, create the work branch (the plan's branch name, or `feat/<slug>`) IN the repo folder, cut from the UP-TO-DATE default branch — unless the dev explicitly names a different base, which is honored and recorded in the run summary. Either way: `git fetch` first and confirm the base is current and not diverged — a stale base builds on old code; a diverged or dirty base is reported to the dev before any task runs.

**REQUIRED SUB-SKILLs:**
- superpowers:subagent-driven-development — the process authority: fresh implementer subagent per task (its `implementer-prompt.md`), a task review (spec compliance + code quality) after each task (its `task-reviewer-prompt.md`), fix subagents for Critical/Important findings, continuous execution without between-task check-ins, and the pre-flight plan scan for internal conflicts before Task 1.

The controller (you) coordinates and verifies; it does not implement. Each implementer gets ONLY its task text plus the plan's Global Constraints — never session history.

## Model policy — cheapest that can do the work (this is the darvin override)

- **Implementer subagents: the cheapest available model** (today: `haiku`) — ALWAYS specified explicitly on dispatch; an omitted model inherits the expensive session model and silently defeats this policy. A well-written implementation plan (zero-inference tasks, complete code in steps) is exactly what makes the cheapest model sufficient — if cheap implementers keep failing, the finding is usually "the plan is under-specified", and that goes back to the implementator, reported.
- **Escalation ladder, reported never silent**: a task failed twice on the cheap model escalates ONE tier (e.g. `sonnet`) for one attempt; a third failure STOPS the run for that task and reports it BLOCKED with the two failure outputs — the executor never quietly burns the top model on a loop, and never marks a blocked task done. Tasks whose Consumes reference a BLOCKED task's Produces are BLOCKED with it — never built against a missing interface; only independent tasks continue.
- **Task reviewers**: scale to the diff — cheap model for a small mechanical diff, normal model for multi-file or risky ones.
- **Controller verification is not delegated**: after each task, the controller re-runs the task's verification command(s) and the repo's mechanical gate (the architecture map's targets — format, lint, build, tests) itself. The implementer's self-report is never the evidence (Truth).

## The final gate — /code-review at high effort on the normal model

After the last task (and subagent-driven-development's own final review step), run the **`/code-review` command (the code-review skill) over the full branch diff at HIGH effort, on the normal session model** — never on the cheap tier. This is the deliberate inversion of the implementation economics: the cheap models wrote it, the capable model judges it.

- Fix Critical/Important findings via fix subagents (cheap first, same escalation ladder), then re-run `/code-review` at high effort until it comes back clean — or until only findings remain that the user has EXPLICITLY accepted. A finding is fixed or user-accepted; it is never silently dropped (Transparency).
- Report the final review's outcome verbatim in the run summary — including accepted-not-fixed findings.

## Knowledge-base update — part of the run, not an afterthought

After the final gate clears, update the project's knowledge base to match what was just built, on the SAME work branch (so the docs land with the code in the drafted commits):

- Update the affected `docs/darvin/features/<feature>.md` files — new behavior, changed entry points/flows/data, failure points added or removed — and create the feature file if the run introduced a new feature. Follow the `architect` skill's refresh rules: update only what the diff changed, preserve human edits, re-date the touched files. The doc changes join the drafted commit set.
- Update the architecture map sections the diff invalidated (new contract, new table/column, new event). Never touch `docs/local.config.json` — local docs are discovered by convention; the index links external docs only.
- The implementation plan normally carries this as its final task (the `implementator` contract); if the plan omitted it, do it anyway and note the plan gap in the run summary.
- A run whose code changed behavior but whose knowledge base was not updated is NOT complete — stale docs poison every future session (TTT: Truth).

## Run summary — the faithful ledger

End with a per-task table: task, model used, attempts/escalations, verification result, review findings (fixed / accepted / none), plus the final `/code-review` verdict and the total cost shape (how many tasks ran cheap vs escalated). BLOCKED tasks and deviations from the plan are listed first, not buried (TTT).

## Boundaries

- **No auto-commit** — the run never applies a commit; it ends with the drafted commit set the dev applies.
- **STOP at the push boundary.** Everything stays in the project folder on the work branch. Present the drafted commits and the integration options (per superpowers:finishing-a-development-branch) and stop: applying commits is the dev's; push, PR/MR, merge, deploy are each a SEPARATE explicit instruction.
- **Project folders only** — no `.worktrees/`, no worktree checkouts, no repo copies, no temp clones, ever.
- Never connects to the database — a migration task WRITES the migration file; running anything against a live DB is handed to the dev, as in every sibling skill.
- Scope is the plan: a gap discovered mid-run is reported (and routed to `implementator` for a plan revision) — never patched in ad hoc by the executor.
- Capability failures (repo-gate toolchain, git auth, checkout) route to the sibling `preflight` skill.
