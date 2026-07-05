# darvin — Claude Code plugin (darvin-flow)

A skill set that carries product work from architecture down to shipped code. Two flows meet at the ticket:

- **Forward design** — `design` (product architecture) → `feature` (one feature spec) → `ticketize` (work-unit tickets in your tracker). The output is tickets: each describes the changes and Definition of Done a dev picks up.
- **Build** — a dev picks up a ticket → `plan` (high-level plan) → `implementator` (executable plan) → `executor` (built via subagents, gated by `/code-review`). Plus `investigate` for production triage and gated fixes, and `architect`/`preflight` maintaining the ground truth underneath.

Codebase-agnostic: the skills ground themselves on a per-project knowledge base built from the target code and a per-project `project.config.json` binding (docs repo + issue tracker), instead of baked-in project facts.

## TTT — Truth, Trust, Transparency

The constitution of the whole skill set (`references/ttt.md`), binding on every skill: **Truth** — no claim without graded evidence, statuses from closed vocabularies, outcomes reported faithfully. **Trust** — user-owned decisions are surfaced, never made silently; every gate (fix, mutation, push, deploy) is its own explicit OK; nothing "ran" that was only prepared. **Transparency** — DO NOT HIDE INFORMATION FROM THE USER: open questions, assumptions, risks, discarded alternatives, and the not-investigated list ship with every deliverable. When any shortcut conflicts with TTT, TTT wins.

One Trust rule worth naming on its own: **no auto-commit, ever** — a `git commit` is always applied by the dev, never by the agent. Skills that build code (executor, fix-mode) accumulate work on a branch in the project folder and end with a drafted commit set (message + file list each) for the dev to review and apply; a plan step saying "Commit" is a draft, never an action.

And a workspace rule: **project folders only** — the skills never create `.worktrees/` directories, `git worktree` checkouts, repo copies, or temp clones; all work happens on a branch inside the project's own folder.

## Install

From GitHub (https://github.com/LinearDev/darvin), inside Claude Code:

```
/plugin marketplace add LinearDev/darvin
/plugin install darvin-flow@darvin
```

(or via SSH: `/plugin marketplace add git@github.com:LinearDev/darvin.git`)

To update later: `/plugin marketplace update darvin`.

For local development of the plugin itself, add your clone as the marketplace instead:

```
git clone https://github.com/LinearDev/darvin.git
/plugin marketplace add ./darvin
/plugin install darvin-flow@darvin
```

## Layout

```
.claude-plugin/
  plugin.json        # plugin manifest
  marketplace.json   # lets this repo be added as a marketplace
commands/            # slash commands: /design /feature /ticketize /architect /plan /implementator /executor /investigate /preflight
skills/
  design/SKILL.md                 # forward product-architecture design -> the docs-repo knowledge home
  feature/SKILL.md                # one feature from the architecture -> a reviewable feature spec
  ticketize/SKILL.md              # one feature spec -> work-unit tickets filed in the bound tracker (gated)
  architect/SKILL.md              # whole-project sweep -> writes the knowledge base (map + feature files + indexes)
  plan/SKILL.md                   # question-driven high-level planning under TTT
  implementator/SKILL.md          # turns the settled plan into an executable implementation plan
  executor/SKILL.md               # builds the plan via cheapest-model subagents + /code-review gate
  investigate/SKILL.md            # production investigation / triage / gated fix / diff review
  preflight/SKILL.md              # active capability check (+ setup mode: binds the project, gated)
references/
  ttt.md                          # TTT — Truth, Trust, Transparency: the skill-set constitution
  architecture-map.md             # checklist for building a per-project architecture map
  investigation-playbook.md       # per-layer recipes: health, logs, DB, broker, external systems
  capabilities.md                 # capability manifest: active probes + remediations for preflight
  project-config.md               # project.config.json schema + the docs-repo knowledge home
```

## Skills

- **design** — design a product's high-level architecture, FORWARD (the mirror of `architect`, which reads existing code backward into a knowledge base). Two modes: greenfield (from requirements, pairs with superpowers:brainstorming) or brownfield (a new epic layered on an existing codebase, grounded on the `architect` map). Output → the docs repo's `architecture.md` (Markdown + Mermaid) plus the **feature inventory** the `feature` skill consumes. Question-driven and TTT-governed: design decisions are surfaced, existing-code claims are evidence-graded.
- **feature** — turn ONE feature from the architecture's inventory into a reviewable feature spec (`<docs-repo>/features/<feature>.md`): scope, behavior, flows, data/contracts, and testable acceptance criteria. Product/team altitude — describes WHAT the feature is (distinct from `plan`, which describes HOW one picked-up ticket gets built). Question-driven, evidence-graded.
- **ticketize** — split one feature spec into work-unit tickets (changes + Definition of Done + order), mirror them locally in the docs repo, then file them in the bound issue tracker via its MCP — a **gated write** (drafting is free; filing needs an explicit OK). Each ticket links back to its spec and is the hand-off to the build flow.
- **investigate** — answer a production question ("why did X fail", stuck flow, stale data, consumer backlog) or review a diff. Read-only findings digest by default; escalates to a root-cause-and-fix only after explicit human OK (red-test-first), and stops at the push boundary. Grounds on the knowledge base the `architect` skill maintains (and routes to `architect` first when the map is missing). Hard constraint: the agent never connects to the database — all SQL (reads included) is prepared, schema-verified, and handed to the dev to run.
- **architect** — reads the WHOLE project (every repo in the checkout) and initializes/refreshes its knowledge base: the system architecture map, a knowledge file per feature (`docs/darvin/features/<feature>.md` — entry points, flow, data, contracts, failure points, tests, unknowns), and each repo's `docs/local.config.json` index. Every fact verified against the code with a path; gaps written as `UNKNOWN`, never guessed; refresh mode updates only what drifted and preserves human edits. This is what every other skill grounds on.
- **plan** — develop a high-level implementation plan for a task or feature before any code is written. Question-driven: generates questions exhaustively, answers most itself from the code and the docs index (with cited evidence), batches the genuinely user-owned ones (recommended-option-first), and carries the rest as explicit open questions. Governed by **TTT — Truth, Trust, Transparency**: every claim is evidence-graded, no decision the user owns is made silently, and the full question ledger / assumptions / risks / discarded alternatives ship inside the plan. Uses superpowers:writing-plans for the task format; execution is a separate authorization.
- **implementator** — turns the settled high-level plan into the actual implementation plan: bite-sized TDD tasks with exact files, complete code, and executable verification (superpowers:writing-plans format), written to the zero-inference bar a cheapest-model executor needs. Carries the plan's open questions and assumptions forward — a task shaped by an unanswered question is marked `blocked-on`, never guessed. Plan document only; no code.
- **executor** — executes an approved implementation plan on a work branch in the project folder via the superpowers:subagent-driven-development flow: fresh implementer subagent per task on the **cheapest model available** (explicit escalation ladder, reported never silent), controller re-runs every verification and the repo's mechanical gate itself, then the whole diff is gated by **`/code-review` at high effort on the normal session model** — findings fixed or explicitly user-accepted, never dropped. Stops at the push boundary.
- **preflight** — actively probes every preconfig the skills depend on (checkout, architecture map, `docs/local.config.json` documentation index, container logs, broker CLI, health endpoints, toolchain gate, git auth; the DB is manual-by-design — dev-run SQL, never probed) and prints a readiness matrix with a verbatim fix for each failure. Run it on install as the setup guide, or targeted (`/preflight broker-read`) when a capability fails mid-investigation.

## The external-docs index (`docs/local.config.json`)

**Per-project, at each repo's root** — never one workspace-level file. The index links knowledge documents that live OUTSIDE the repo into its local knowledge base (a sibling repo's architecture map or feature files, shared runbooks), so an agent working in this repo can reach the cross-repo context:

```json
{
  "docs": [
    { "name": "backend-architecture", "path": "../backend-proj/docs/architecture.md", "description": "system map owned by the backend: topology, schema source of truth, contracts, key flows" }
  ]
}
```

What it is NOT: a registry of the repo's own docs. Local knowledge files are discovered by convention (`docs/architecture.md`, `docs/darvin/features/`) and never registered; working documents (plans, specs, investigation outputs) never appear in any index. A repo with nothing external to link carries `{"docs": []}`.

Each entry may also carry an optional **`remote`** alongside `path` — dual resolution: a reader tries the local `path` first, and falls back to fetching the doc through the git-docs MCP if the docs repo isn't cloned. So the knowledge base is reachable whether or not every repo is checked out locally.

`preflight` validates it (exists, parses, no dangling paths without a `remote` fallback, no self-registrations); the skills read local docs by convention first, then follow the index's external links.

The darvin skills write their own documents. For a single-repo project these live under that repo's `docs/`; for a multi-repo product they live in a dedicated **docs repo** (the knowledge home — see below):

```
<repo-or-docs-repo>/docs/architecture.md            # system map (architect) OR product architecture (design)
<repo>/docs/darvin/features/<feature>.md            # per-feature knowledge base (architect skill)
<docs-repo>/features/<feature>.md                   # feature spec (feature skill)
<docs-repo>/tickets/<feature>.md                    # local ticket mirror (ticketize skill)
<repo>/docs/darvin/spec/YYYY-MM-DD-<feature>.md     # high-level plan (plan skill)
<repo>/docs/darvin/plans/YYYY-MM-DD-<feature>.md    # implementation plan (implementator skill)
```

The architecture map and feature files are registered in that repo's `docs/local.config.json`; **specs, plans, and ticket mirrors are NOT** — the index is the knowledge base only, never working documents.

## The project binding (`project.config.json`) and the docs repo

For a multi-repo product, one code repo is a poor home for the system-wide knowledge. Instead a **dedicated docs repo** — cloned as a sibling of the code repos — is the knowledge home: `design` writes the product design doc there, `feature` writes `features/`, `ticketize` writes `tickets/`, all as Markdown with Mermaid diagrams (which GitLab/GitHub render in preview). Every code repo's `docs/local.config.json` links into it (with `remote` fallback), so any session reaches the whole knowledge base.

A per-project **`project.config.json`** binds the environment (full schema: `references/project-config.md`): the docs repo (`path` + `remote` + `render`) and the external tools this project uses — the issue tracker MCP (`ticketize` files here) and, optionally, a docs sink like Confluence. The MCP server name is part of the binding, so the same skills use `planet-mcp` in one project and, say, `atlassian-mcp-server` in another. `preflight`'s **setup mode** detects the connected MCP servers, proposes a binding, and writes this file on your explicit OK.

**Every skill starts from a verified repo state**: before any work, each in-scope repo must sit on its default branch (`main`/`master`/`dev`, per `origin/HEAD`) and be fetched up to date — a clean-and-behind repo is fast-forwarded, anything else (other branch, dirty, diverged) is reported to the dev first, never silently switched or reset. A dev who explicitly wants to work on the current branch is honored — the choice is simply recorded, and deliverables state which base they were grounded on.

**The knowledge base stays current by contract**: every implementation plan's REQUIRED last task is the knowledge-base update; the executor updates the affected feature files / map sections on the same work branch as the code (and does it even if the plan forgot); a fix in investigate fix-mode amends the feature's failure-points section; `architect`'s change-scoped refresh mode handles any other after-change update. Code changed + docs untouched = the work is not complete.
