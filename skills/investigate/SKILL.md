---
name: investigate
description: Use when investigating a production question, error, or suspected bug in a backend service project - "why did X fail", a stuck payment / job / flow, data not credited or not updated, missing or stale records, a queue or consumer backlog, an alert, a customer report, a stats or triage question - or when asked to review a proposed change or diff for such a project.
---

# Investigate a production question or defect

Answer a production question — or root-cause a defect — the way a senior engineer does: know the topology before touching it, consult only the layers the signal points to, prove the claim before stating it. The default output is a read-only findings digest; a fix happens only under a separate human gate.

**REQUIRED BACKGROUND:** `../../references/ttt.md` (relative to this SKILL.md) — **TTT (Truth, Trust, Transparency)** is the constitution of this skill set and governs every mode here: evidence-graded claims and honest verdicts (Truth), gated escalations and no claimed-but-only-prepared actions (Trust), and findings digests that carry the unknowns, the degraded layers, and the unflattering results (Transparency). When any shortcut conflicts with TTT, TTT wins.

## Three modes — detect from the request, never silently fix

- **investigate-only (DEFAULT)** — a question with no code change: "why did X fail", a stuck flow, a stats question, triage. Read-only. Output = a findings digest. NO branch, NO edit, NO restart of anything.
- **fix-mode (investigate → root-cause → fix)** — a defect that warrants a code change. Run the investigate phase first; only with a `valid-defect` verdict AND a confirmed root cause, PROPOSE the fix and STOP. Enter fix-mode ONLY after the human OKs it — never silently start editing. `works-as-intended` / `invalid-or-duplicate` verdicts STOP with the reason; there is nothing to fix.
- **review-mode** — a diff / PR / MR handed over for review. Ground on a local checkout of the author's branch (`git fetch` + `git diff <base>...<head>`, read changed files fully at the head commit). Before flagging a pattern, grep the codebase for existing usage — an established convention is noted, not flagged. Draft findings as **Summary / Critical / Suggestions / Questions**; never edit the author's branch.

## Ground on an architecture map first (read-gate)

Investigating "from memory" is the known failure mode. Before working any layer:

0. **Repo state gate** — confirm each in-scope repo sits on its DEFAULT branch (`main` / `master` / `dev` — resolve from `origin/HEAD`, falling back to that list) and is up to date: `git fetch`, then check `git status -sb` for behind/ahead. A repo that is behind with a CLEAN tree may be fast-forwarded (`git pull --ff-only`); a repo on another branch, with uncommitted changes, or diverged from the remote is REPORTED to the dev before any work — never silently switch branches, stash, or reset. A fetch that cannot reach the git host leaves freshness UNVERIFIED — the read-only path proceeds and the deliverable says so (the fix routes to the `git-remote-auth` capability). The gate is a check, not a rule about where work must happen: when the dev EXPLICITLY chooses the current branch (named it in the request — "on branch X", "stay here" — or confirms it in response to the report), work proceeds on that branch, and the deliverable states the non-default base it was grounded on (TTT — the conclusions are about THAT branch's code).
1. Read EACH in-scope repo's local knowledge base at its convention paths: the architecture map (`docs/architecture.md` in the repo owning the system view) and the feature files (`docs/darvin/features/`).
2. Then check each repo's `docs/local.config.json` — the EXTERNAL-docs index (per-project, at that repo's root): it links knowledge docs living OUTSIDE the repo (a sibling repo's map or feature files, shared runbooks). Follow the entries relevant to the question; the index never lists the repo's own docs.
3. When the request names a feature, read its knowledge file first (`<repo>/docs/darvin/features/<feature>.md`) — that is the per-feature knowledge base the `architect` skill maintains.
4. If no map exists, run the sibling `architect` skill BEFORE deep investigation — it sweeps the project and writes the map (per `../../references/architecture-map.md`), the feature files, and the indexes. Don't hand-build a partial map inline.
5. When the knowledge base and the code disagree, the code wins — fix the doc (or re-run `architect` in refresh mode).

Then read `../../references/investigation-playbook.md` for the per-layer recipes.

## Consult proportionally, on signal

Typical order: **health (is it up) → logs (why) → DB (state) → message broker (did the event flow) → external systems (what actually happened outside)**. A trivial question hits ONE layer picked by signal. Never query every layer blanket.

## Hard rules

- **NEVER query a shared or deployed database — hand SQL to the dev.** The investigator never executes a query against a shared/staging/production data store by ANY means — a DB client (psql etc.), an ORM console, an admin/debug HTTP endpoint, or exec into a running container. Layer 3 evidence is gathered by preparing the exact query (schema-verified, copy-paste-ready) and handing it to the dev, who runs it and pastes the result back. Interpreting the pasted result is the investigator's job; touching the database is not. This holds even when a connection string is sitting in an env file — available is not authorized. EXEMPT: a local ephemeral test database the repo's own test suite spins up, containing no production data — running that suite (integration tests included) is fine and is part of the mechanical gate.
- **Schema from the owning service's code only.** Before writing ANY SQL to hand over, resolve every table/column from the canonical ORM schema + migrations identified in the architecture map. Duplicated schema copies in other services drift — never trust them, never write a column from memory.
- **SELECT-before-UPDATE.** Any proposed mutation on prod data is handed over as a pair: first the same `WHERE` as a `SELECT` for the dev to run and confirm it returns only the intended rows, then — only after that confirmation — the mutation itself. Never hand over a mutation without its verification SELECT.
- **Detect errors by code, never by message.** Match stable error codes / types; messages are unstable.
- **Don't attribute behavior to scaffold code.** A service that exists as a WIP skeleton has no runtime behavior; check what actually writes the data before blaming a component by its name.
- **Never assume request IDs exist.** Establish the project's real correlation keys (a signature/idempotency UUID, an external tx hash, a user id) from the map, and follow one key through the services in flow order.

## Cross-cutting discipline

- **Verify before you conclude.** No conclusion until the evidence is in hand; label a hypothesis AS a hypothesis ("possibly X") until proven. For any nontrivial bug, follow superpowers:systematic-debugging — root cause before fix proposals.
- **Do not conflate similar-sounding flows** (deposit vs withdrawal, similarly-named wallets/queues/services, test vs prod environment). Confirm the exact failure mode.
- **Retract on correction** — explicitly and immediately, no rephrasing to seem partially right.
- **Hunt silent drops first** when an event "disappeared" — most lost events die at a logged-and-ack'd no-op branch or a dead consumer task, not in a line you'll find by grepping "error". See the playbook's silent-drop method.

## Investigate-only output

A short findings digest:

- **What was checked** — the layers consulted and the signal that picked them.
- **Evidence** — IDs, counts, log lines, SQL results; log only IDs and key values, never whole entities.
- **Conclusion OR a clearly-flagged hypothesis.**
- **Defect verdict** (when the question is "is X a bug") — exactly one of `valid-defect` / `works-as-intended` / `needs-repro` / `invalid-or-duplicate`, with the evidence. Only `valid-defect` may be proposed for fix-mode.

## Fix-mode — gated, red-before-green

Entered ONLY after the human OKs the escalation. An upfront "fix it" in the original request is NOT that OK — the OK is given in response to the PROPOSED fix, after the `valid-defect` verdict and the confirmed root cause are on the table (see the `ttt.md` rationalization table). Commits are never run by the agent: the fix accumulates in the project folder on the fix branch as drafted commits (message + file list) the dev applies (the no-auto-commit rule, `ttt.md`).

- **REPRODUCE FIRST**: the first drafted commit is a test that reproduces the defect and FAILS on current code; the fix turns it green (superpowers:test-driven-development). If the defect only reproduces in production and no local red test is possible, label the outcome `fix-unverified` — never claim verification off a suite that never went red.
- Work on a `fix/<short-desc>` branch created IN the project folder of the ONE service that owns the defect — never a `.worktrees/` dir, worktree checkout, or repo copy; we work in project folders only. If contracts (schema, event payloads, error codes) are copy-pasted across repos, a contract change must be mirrored in every consumer — list them explicitly.
- Gate every drafted-commit boundary with the repo's own mechanical checks (Makefile / CI targets: format, lint, typecheck/build, tests — respecting the repo's constraints, e.g. sequential test runs). Before claiming done, apply superpowers:verification-before-completion — run the gate and show the output.
- **Update the knowledge base with the fix, on the same fix branch**: amend the owning `docs/darvin/features/<feature>.md` — the failure-points section gains the confirmed root cause and loses (or corrects) the gotcha the fix removed — plus any architecture-map section the fix invalidated. Re-date the touched files (the `architect` refresh rules). A fix that leaves the docs describing the old buggy behavior is not complete.
- **STOP at the push boundary.** Build locally (as drafted commits the dev applies), then stop: push, PR/MR, deploy, and any prod restart/redrive are each a SEPARATE explicit instruction, never implied by "fix it".

## On capability failure

If a capability this skill depends on fails mid-run (container-logs, broker-read, health-endpoints, git-remote-auth, repo-gate), invoke the sibling `preflight` skill for THAT capability id — it probes it for real and prints the manifest's remediation. Apply the fix and retry, or stop and report. The database is never such a capability: SQL always goes through the dev (see Hard rules), so there is nothing to diagnose — do NOT respond to a slow dev round-trip by connecting directly.

## Hand over operational actions — never claim you ran them

For a service restart, a consumer recovery, a redrive, or anything needing prod access you don't have, produce the exact command/parameter set and hand it to the dev. Never claim an operational action was executed when it was only prepared.
