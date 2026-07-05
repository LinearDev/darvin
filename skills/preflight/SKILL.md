---
name: preflight
description: Use when checking, verifying, setting up, or diagnosing the preconfigs the darvin-flow skills depend on - on plugin install, before a serious investigation, when something seems off, when a capability (target checkout, docker logs, broker CLI, health endpoints, git auth, toolchain, architecture map, docs index, docs repo, tracker/docs MCP binding) failed mid-run, or to bind a project to its docs repo and issue tracker (setup mode writes project.config.json, gated). NOT Claude Code's built-in /doctor, which diagnoses the Claude Code install itself.
---

# Preflight — capability check for the darvin-flow skills

Actively verify the preconfigs the darvin-flow skills depend on. A probe PROVES the capability works by running the real call — "tool installed" and "host reachable" are NOT passes (a CLI can be present with no credentials; a DB host can answer ping and refuse the connection). Never invent a fix: the manifest's remediation is the only fix you print.

**REQUIRED BACKGROUND:** `../../references/ttt.md` (relative to this SKILL.md) — **TTT (Truth, Trust, Transparency)** is the constitution of this skill set. Here it means: statuses only from the closed vocabulary and an unrun probe is a FAIL, never relabelled (Truth); remediations printed for the dev to apply, never applied silently (Trust); every bounded or skipped probe stated in the output (Transparency).

## The manifest is the source of truth

Read `../../references/capabilities.md` (relative to this SKILL.md). It lists, per capability: `id`, what it is, the ACTIVE probe (the exact command and what PASS looks like), the remediation on failure, the required-by paths, and the on-fail disposition. Run the probes and print the remediations exactly as written there — do not author probes or fixes from memory.

If the manifest cannot be read (relative reference paths do not always resolve), the whole check is `FAIL ("could not run: manifest unreadable — attempted <resolved path>")`. Run NOTHING from memory — a probe or remediation authored without the manifest is exactly the from-memory improvisation this skill forbids. Report the failure and stop.

## Probes are parameterized on the target project's architecture map

The manifest declares HOW to probe; the target project's architecture map declares WHAT to probe against (repos root, container names, env files, broker URL, health ports, canonical schema service, gate targets). So:

1. Identify the target project (from the request, or the working directory).
2. Read its architecture map FIRST — it is itself a capability (`architecture-map`) and the parameter source for the rest.
3. If the map is missing, report `architecture-map: FAIL` and run only the probes that need no map parameters (e.g. `docker ps`, toolchain versions); every map-parameterized probe is `FAIL` ("map incomplete") with the map as the remediation — do not guess ports, URLs, or container names.

## Three modes

- **FULL CHECK** — invoked with no target (`/preflight`). Run EVERY capability's probe from the manifest. This is what a dev runs on install or when something seems off. The plugin ships no environment config, so on a fresh setup most probes FAIL — that is expected: this mode doubles as the SETUP GUIDE, where each FAIL's remediation is the setup step.
- **TARGETED** — invoked with one or more capability ids (e.g. `/preflight db-read`, or another skill calls it because a capability failed mid-run). Run JUST those probes, confirm pass/fail, show the remediation for any fail. This is the on-failure path — not a blanket re-test of everything.
- **SETUP** — the remediation for `project-config` (a missing or incomplete `project.config.json`). It is the ONLY mode that writes, and it writes exactly one file, gated. It never runs during FULL CHECK or TARGETED probing — those only ever REPORT that setup is needed.

## Setup mode — the one gated write

When `project-config` FAILs "no binding" (and only then), preflight may PROPOSE and, on the dev's explicit OK, WRITE `project.config.json` (schema: `../../references/project-config.md`):

1. **Detect, never assume** — enumerate the tracker/docs-capable MCP servers actually connected in this session (via ToolSearch). More than one may be present (e.g. two Jira servers) — that ambiguity is exactly what the binding resolves, so it is surfaced, not guessed.
2. **Discover through a READ** — through a candidate tracker MCP, list the projects the account can see and the docs repo's remote (from the checkout's sibling or the dev), so the proposal is a CONFIRMATION of real values, not a blank form. Reads only — no ticket is created, nothing is pushed.
3. **Propose the full binding** — `docsRepo` (path + remote + render), `tracker` (mcp + type + projectKey + baseUrl), optional `docs` — and STOP for the dev's explicit OK. This is a Trust gate: the write happens only on that OK (the darvin no-auto-commit spirit — the file is drafted, the dev approves it). Installing/connecting an MCP server is the dev's own step; preflight prints it, never performs it.
4. **Write and re-probe** — write the file, then re-run `project-config` / `docs-repo` / `tracker-mcp` (and `docs-mcp` if bound) and report the now-`OK` matrix. A `null` block the dev chooses (e.g. no tracker) is written as `null` and reported `MANUAL`, not `FAIL`.

## Run

For each capability in scope, RUN its active probe (the real command) and record the result against the manifest's stated PASS condition. Do not stub, simulate, or assume — a probe that is not actually executed is a `FAIL` ("could not run").

A COMPOSITE probe (multiple legs, e.g. container-logs = list AND read-one-line) is `OK` only when EVERY leg passes; a half-run composite is `FAIL`, never a softened label. But do not invent a leg the manifest never defined. Probes are read-only by construction — a probe that would mutate anything (create a row, publish a message, push, touch a working tree or local branch, create a tracker ticket) is wrong; do not run it, report the entry as mis-authored instead. TWO sanctioned exceptions, and no others: (1) `git fetch`, where a manifest entry declares it — it updates remote-tracking refs only, never the working tree or any local branch; (2) SETUP MODE's single gated write of `project.config.json` (below), which happens only on the dev's explicit OK and never during a probe.

## Output

1. A compact readiness matrix — one row per probed capability with its required-by paths. The status column uses ONLY the manifest's CLOSED vocabulary, each with its fixed glyph (the glyph is decoration, the token is canonical) — never invent another status (no `PARTIAL`, `DEGRADED`, `WARN`, "almost ok"):
   - `✅ OK` — the probe ran and passed (every leg).
   - `❌ FAIL` — the probe ran and did not pass, or could not be executed. The entry's remediation is the fix.
   - `🔧 MANUAL` — declared manual-by-design in the manifest (e.g. `external-truth`, `db-read` — for `db-read` the manual path is the constraint itself: the agent never connects, the dev runs the SQL; do not probe connectivity). Reported, never blocking. Use ONLY where the manifest declares it — an unrun probe is `❌ FAIL`, not `MANUAL`.
   Keep passes to one line each; do not over-explain a pass.
2. For each `FAIL`: the capability id followed by its remediation copied verbatim from the manifest. For a `MANUAL` row, state the manual path (and that automating it is optional) — do NOT print a remediation as if it were broken.
3. **Gate verdict**: list under "fix before running" ONLY the FAILs whose manifest entry says they BLOCK a path (`required-by` alone does not mean blocking). Give the verdict for EVERY path the manifest's required-by legend defines (currently: investigate / fix / review / plan / implementator / execute / architect / design / feature / ticketize — the legend, not this list, is authoritative): FUNCTIONAL, FUNCTIONAL-with-manual-fallback, or STOPPED until the blocking FAIL is fixed and re-probed. A layer-scoped FAIL (logs, broker) degrades that layer, names it, and leaves the path functional.

## Scope notes

- A failing `health-endpoints` probe is EVIDENCE (a service is down), not a setup gap — record it as a finding, never as "fix your environment", unless ALL endpoints fail (then check network/VPN first).
- Preflight itself is read-only: it never starts containers, never restarts services, never edits env files. It prints the remediation; the dev applies it. Re-probe after the dev says it's fixed.
