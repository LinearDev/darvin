# darvin — Claude Code plugin (darvin-flow)

Planning, production investigation, triage, and gated-fix skills for backend service projects. Codebase-agnostic: the skills ground themselves on a per-project architecture map built from the target code, instead of baked-in project facts.

## TTT — Truth, Trust, Transparency

The constitution of the whole skill set (`references/ttt.md`), binding on every skill: **Truth** — no claim without graded evidence, statuses from closed vocabularies, outcomes reported faithfully. **Trust** — user-owned decisions are surfaced, never made silently; every gate (fix, mutation, push, deploy) is its own explicit OK; nothing "ran" that was only prepared. **Transparency** — DO NOT HIDE INFORMATION FROM THE USER: open questions, assumptions, risks, discarded alternatives, and the not-investigated list ship with every deliverable. When any shortcut conflicts with TTT, TTT wins.

One Trust rule worth naming on its own: **no auto-commit, ever** — a `git commit` is always the dev's explicit choice. Skills that build code (executor, fix-mode) ask for the commit mode up front (per-task commits pre-authorized, or drafted commits presented at the end); a plan step saying "Commit" is never itself an authorization.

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
commands/            # slash commands: /plan /implementator /executor /investigate /preflight
skills/
  plan/SKILL.md                   # question-driven high-level planning under TTT
  implementator/SKILL.md          # turns the settled plan into an executable implementation plan
  executor/SKILL.md               # builds the plan via cheapest-model subagents + /code-review gate
  investigate/SKILL.md            # production investigation / triage / gated fix / diff review
  preflight/SKILL.md              # active capability check for everything the skills depend on
references/
  ttt.md                          # TTT — Truth, Trust, Transparency: the skill-set constitution
  architecture-map.md             # checklist for building a per-project architecture map
  investigation-playbook.md       # per-layer recipes: health, logs, DB, broker, external systems
  capabilities.md                 # capability manifest: active probes + remediations for preflight
```

## Skills

- **investigate** — answer a production question ("why did X fail", stuck flow, stale data, consumer backlog) or review a diff. Read-only findings digest by default; escalates to a root-cause-and-fix only after explicit human OK (red-test-first), and stops at the push boundary. On first use in a project it builds a dated architecture map inside that project and grounds every later investigation on it. Hard constraint: the agent never connects to the database — all SQL (reads included) is prepared, schema-verified, and handed to the dev to run.
- **plan** — develop a high-level implementation plan for a task or feature before any code is written. Question-driven: generates questions exhaustively, answers most itself from the code and the docs index (with cited evidence), batches the genuinely user-owned ones (recommended-option-first), and carries the rest as explicit open questions. Governed by **TTT — Truth, Trust, Transparency**: every claim is evidence-graded, no decision the user owns is made silently, and the full question ledger / assumptions / risks / discarded alternatives ship inside the plan. Uses superpowers:writing-plans for the task format; execution is a separate authorization.
- **implementator** — turns the settled high-level plan into the actual implementation plan: bite-sized TDD tasks with exact files, complete code, and executable verification (superpowers:writing-plans format), written to the zero-inference bar a cheapest-model executor needs. Carries the plan's open questions and assumptions forward — a task shaped by an unanswered question is marked `blocked-on`, never guessed. Plan document only; no code.
- **executor** — executes an approved implementation plan in a git worktree via the superpowers:subagent-driven-development flow: fresh implementer subagent per task on the **cheapest model available** (explicit escalation ladder, reported never silent), controller re-runs every verification and the repo's mechanical gate itself, then the whole diff is gated by **`/code-review` at high effort on the normal session model** — findings fixed or explicitly user-accepted, never dropped. Stops at the push boundary.
- **preflight** — actively probes every preconfig the skills depend on (checkout, architecture map, `docs/local.config.json` documentation index, container logs, broker CLI, health endpoints, toolchain gate, git auth; the DB is manual-by-design — dev-run SQL, never probed) and prints a readiness matrix with a verbatim fix for each failure. Run it on install as the setup guide, or targeted (`/preflight broker-read`) when a capability fails mid-investigation.

## The documentation index (`docs/local.config.json`)

Each target project carries a machine-readable index at `docs/local.config.json` pointing at the rest of its documentation (architecture, infrastructure, runbooks), so any LLM agent can load full project context without hunting the tree:

```json
{
  "docs": [
    { "name": "architecture", "path": "docs/architecture.md", "description": "topology, schema source of truth, event contracts, key flows" },
    { "name": "infrastructure", "path": "docs/infra.md", "description": "hosts, containers, DB/broker endpoints, deploy surface" }
  ]
}
```

`preflight` validates it (exists, parses, no dangling paths); `investigate` reads it first as the read-gate's entry point.
