---
name: ticketize
description: Use when a settled feature spec should be split into work-unit tickets and filed in the issue tracker - "create the tickets", "break this feature into Jira tasks", "ticketize the wallet-linking feature". Each ticket describes the changes and the Definition of Done a dev picks up. NOT writing the feature spec (that is the feature skill) and NOT the per-ticket implementation plan (that is the plan skill, run after a dev picks a ticket up).
---

# Ticketize — split a feature spec into work-unit tickets

Turn ONE feature spec into the tickets a team works from: each a self-contained unit of work with the changes to make and a Definition of Done. This is the end of the forward-design flow (`design` → `feature` → `ticketize`) and the seam to the build flow — a dev picks up a ticket and runs the sibling `plan` → `implementator` → `executor` skills against it. So a ticket is sized to be PICKED UP: bigger than an `implementator` TDD task, smaller than a whole feature.

**REQUIRED BACKGROUND:**
- `../../references/ttt.md` (relative to this SKILL.md) — Truth, Trust, Transparency. Applied here: **creating tracker tickets is a mutation, and it is GATED** — the drafted ticket set is presented and only written on the user's explicit OK (the no-auto-commit rule's sibling for external systems); a ticket that the tracker rejected is reported, never silently dropped; a ticket created is reported with its real issue key, never claimed created when only drafted.
- `../../references/project-config.md` — the `tracker` binding (which MCP server, project key, type, base URL) and the docs repo the local ticket mirror is written to.

## Input gate — spec first, tickets second

The input is ONE feature spec from `<docs-repo>/features/<slug>.md`. Before ticketizing:

- If there is no feature spec, run the sibling `feature` skill first — tickets split from an unwritten one invent scope and DoD.
- Read `project.config.json` to resolve the `tracker` binding and the docs repo. If the tracker block is missing, run the sibling `preflight` skill's setup mode to bind it; if the bound tracker MCP is not reachable in the session, `preflight`'s `tracker-mcp` probe is the diagnosis — do NOT guess which MCP or project to use.
- **Repo state gate + grounding**, as the sibling skills: in-scope repos on their default branch, fetched, up to date; read the spec, its architecture feature-inventory row, and the `docs/darvin/features/` knowledge for the repos the feature touches — so each ticket's "changes" reference real files, contracts, and gate commands, not guesses.

## Split into tickets

Draw the split from the spec's acceptance criteria, component/boundary seams, and repo boundaries — a contract duplicated across repos means one ticket per consumer repo, never a note saying "remember to mirror". Order the tickets by dependency (a ticket that produces a contract precedes the ones that consume it). Each ticket:

```markdown
### <Ticket title — imperative, scoped>
- **Changes**: what to build and WHERE — the files/modules/contracts touched, referencing the
  spec and the knowledge base (a dev should know where to start without re-deriving it).
- **Definition of Done**: the testable acceptance this ticket satisfies (drawn from the spec's
  acceptance criteria) — the condition a reviewer checks, not "works correctly".
- **Affected repo(s)**: the service repo(s) this ticket's work lands in.
- **Depends on / blocks**: ordering against the other tickets in this feature (by title/key).
- **Spec**: link back to the feature spec (the docs-repo URL / path).
```

## Local mirror first — the reviewable artifact before any tracker write

Write `<docs-repo>/tickets/<slug>.md` with the COMPLETE drafted ticket set — this is the artifact the user reviews, and it exists whether or not the tracker write ever happens. Only after it is written and reviewed does the gated tracker write follow. The mirror never registers into `local.config.json` (it is a working document, like plans and specs — the `docs-config` rules exclude it).

## The gated tracker write

- **Present the drafted tickets and STOP for the explicit OK.** "Ticketize the spec" authorizes DRAFTING the tickets, not filing them — filing is its own gate (TTT: mutations are each their own OK). An upfront "and create them in Jira" is honored as that OK only once the drafted set is on the table for review.
- On OK, create each ticket in the bound tracker via its MCP server (discover the create/search tool names from the connected server; project key and issue type from `project.config.json`). Set the ticket body from the drafted Changes + DoD, and include the spec link.
- **Report every created issue key** back in the run summary AND written into the local mirror next to its ticket (the mirror becomes the map from drafted ticket → tracker key).
- A ticket the tracker rejects (validation, permissions) is reported with the error against that ticket — the run does not silently skip it.

## No duplicate tickets — the re-run rule

A tracker ticket is NEVER duplicated. On a second run over the same feature:

- a ticket whose mirror entry already carries an issue key is NOT re-created — the existing ticket stands;
- a ticket with no key (new since the last run) is created, gated exactly as above;
- if the spec drifted so that a keyed ticket's Changes/DoD no longer match, that DRIFT is REPORTED to the dev (which ticket, what changed) — never silently updated, and never resolved by filing a second ticket. The dev decides whether to edit the existing ticket or leave it.

Cloning or duplicating a ticket happens ONLY when the dev strictly asks for it, or when ticketize sees a concrete reason a clone would serve better and PROPOSES it — created only on the dev's explicit OK (a mutation is its own gate, TTT). Absent that, one ticket per work unit, forever.

## Run summary — the faithful ledger

List every ticket: title, affected repo(s), created issue key (or `drafted-only` / `rejected: <reason>`), and dependency order. Tickets that were rejected or left drafted are listed first, not buried (Transparency). State the tracker and project they were filed in.

## Boundaries

- **Tracker writes are gated**; nothing else here mutates. No code, no branches, no commits — the local mirror is a DRAFTED commit in the docs repo the dev applies (no-auto-commit, `ttt.md`); pushing the docs repo is a separate explicit instruction.
- **Ticketize does not build.** It ends at filed tickets; the build is the dev picking a ticket up and running `plan` / `implementator` / `executor`. It never starts that flow itself.
- **Docs repo is a project folder** — write the mirror into the cloned sibling; never worktrees, copies, or temp clones.
- Never connects to the database.
- Capability failures (tracker MCP binding/reachability, docs repo, checkout) route to the sibling `preflight` skill.
