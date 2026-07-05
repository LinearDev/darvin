# Capability manifest

> Governed by `ttt.md` (the skill-set constitution): statuses are honest, closed-vocabulary,
> and an unrun probe is reported as unrun — never dressed up.
>
> Read by `/preflight` (the setup / break-fix entry point, also invocable before an investigation).
> Each entry declares: `id`, what it is, an ACTIVE probe, the remediation when the probe fails,
> and which skill paths require it.
>
> Probes are ACTIVE — they prove the capability WORKS, not that it is present. "Tool installed"
> or "host reachable" does NOT mean "works" (a CLI can be present with no credentials; a DB host
> can answer ping and refuse the connection). A probe that only checks presence is wrong — run
> the real call and confirm the payload comes back.
>
> Probes are PARAMETERIZED on the target project's architecture map (repos root, env files,
> broker URL, health ports, canonical schema service). Resolve each parameter from the map
> before probing; a parameter the map does not declare makes that probe `FAIL` ("map incomplete:
> <missing field>") with remediation "complete the architecture map section N".
>
> Status vocabulary is CLOSED — the matrix uses ONLY these four; never invent another
> (no `PARTIAL` / `DEGRADED` / `WARN` / "almost ok"):
> - `OK` — the probe ran and PASSED (every leg, for a composite probe).
> - `FAIL` — the probe ran and did not pass, OR could not be executed ("could not run"). A real
>   setup gap the dev fixes; the entry's remediation is the fix.
> - `MANUAL` — no automated probe-passable form BY DESIGN; the working path is a human step.
>   Reported, never red, never blocks. Used ONLY where an entry declares it.
>
> Gating rule: `required-by` is NOT the same as "blocks on FAIL". Each entry states its on-fail
> disposition; only a blocking FAIL stops a path. `MANUAL` / non-blocking rows are
> reported but never enter "fix before running".

## Required-by legend

- **investigate** = the `investigate` skill's read-only path (health / logs / DB / broker layers).
- **fix** = `investigate` fix-mode (local build + test gate).
- **review** = `investigate` review-mode (fetching and reading someone else's branch).
- **plan** = the `plan` skill (question-driven planning; reads code + docs, never the runtime).
- **implementator** = the `implementator` skill (detailing the implementation plan; same read-only needs as plan).
- **execute** = the `executor` skill (in-folder branch build via subagents + mechanical gate + /code-review).
- **architect** = the `architect` skill (whole-project sweep; writes the knowledge base other paths read).
- **design** = the `design` skill (forward product-architecture design; writes to the docs repo).
- **feature** = the `feature` skill (one feature from the architecture → a feature spec in the docs repo).
- **ticketize** = the `ticketize` skill (one feature spec → work-unit tickets filed in the bound tracker).

## Capabilities

### target-checkout

- **what**: The target project's repos exist locally, are readable, sit on their DEFAULT branch,
  and are up to date — the grounding for every path (schema resolution, log-line lookup, review
  checkout). Work started from a feature branch or a stale checkout produces conclusions about
  code that isn't what runs.
- **probe**: COMPOSITE, from the map's repos root, for each service repo:
  1. `git -C <repo> rev-parse --short HEAD` — a commit hash prints (exists, is a git repo);
  2. current branch is the default: `git -C <repo> branch --show-current` equals the branch
     `origin/HEAD` points at (fallback list: `main`, `master`, `dev`);
  3. clean tree: `git -C <repo> status --porcelain` prints nothing;
  4. fresh: `git -C <repo> fetch --quiet` (the one sanctioned fetch — it updates remote-tracking
     refs only, never the working tree), then `git -C <repo> status -sb` shows neither `behind`
     nor `ahead`.
  PASS = all legs in every repo. FAIL = missing/not-a-repo, wrong branch, dirty tree, or
  behind/ahead/diverged — name the failing repos and which leg. A leg-4 fetch that cannot
  authenticate or reach the git host is `FAIL ("freshness unverified — remote unreachable")`;
  the fix is `git-remote-auth`'s remediation, not this entry's.
- **remediation**: Clone the missing repo(s) into the repos root the map declares (or fix the
  map's repos-root path). For a repo behind with a clean tree: `git pull --ff-only`. For a repo
  on another branch, dirty, or diverged: the DEV decides (switch/stash/reset are their calls) —
  the agent reports and never performs them silently. A branch the dev has EXPLICITLY chosen to
  work on passes leg 2 by choice — report it `OK` with the chosen branch noted (a deliberate
  state is not a setup gap), and downstream deliverables state that base.
- **required-by**: investigate, fix, review, plan, implementator, execute, architect, design, feature, ticketize.
  **On fail: legs 1–3 block all paths. A leg-4 FAIL blocks fix, review, and execute (they build
  on the base); the read-only paths (investigate, plan, implementator, architect) proceed with
  the staleness named — verified-stale (`behind`/`ahead`) carries the trivial remediation above,
  unverifiable freshness (remote unreachable) is stated as "freshness unverified" in the
  deliverable.**

### architecture-map

- **what**: The target project's dated architecture map — the read-gate document every
  investigation grounds on (see `architecture-map.md` for what it must contain).
- **probe**: The map file exists at its convention path — `docs/architecture.md` in the code repo
  that owns the system view, OR, for a multi-repo product with a dedicated docs repo, `architecture.md`
  at the docs repo root (per `project-config`'s `docsRepo`; other repos reach it via their
  `docs/local.config.json` external links). Its header carries a
  "Verified against the repos on YYYY-MM-DD" date, and sections 1–7 of the checklist are present
  (non-empty). PASS = all three. FAIL = missing file, undated, or checklist sections absent.
  Additionally report the date's age; a map older than the newest commit across the repos is
  stale — still `OK`, but say so.
- **remediation**: Run the `architect` skill — it sweeps the whole project and writes the map
  (content contract: `architecture-map.md`), the per-feature knowledge files, and the
  documentation indexes, date-stamped.
- **required-by**: investigate, fix, plan, implementator, execute; and `design`/`feature` in BROWNFIELD
  mode (a new capability layered on existing code grounds on the map). **On fail: blocks
  investigation and planning** (the `architect` skill is the remediation; `architect` itself is what
  this FAIL routes to, so it is never blocked by it). GREENFIELD `design` (no code yet) does not need
  it — there is nothing to map.

### docs-config

- **what**: `docs/local.config.json` at EACH project's (repo's) root — the EXTERNAL-docs index.
  It links knowledge documents that live OUTSIDE this repo (a sibling repo's architecture map or
  feature files, shared runbooks, other external documentation) into this project's local
  knowledge base, so an LLM agent working in this repo can reach the cross-repo context.
  PER-PROJECT, never a single workspace-level file. What it is NOT: a registry of the repo's OWN
  docs — local knowledge files are discovered by convention (`docs/architecture.md`,
  `docs/darvin/features/`) and MUST NOT be registered; working documents (plans in
  `docs/darvin/plans/`, specs in `docs/darvin/spec/`, investigation outputs) MUST NOT be
  registered either. Expected shape: a JSON object with a `docs` array, each entry
  `{ "name": "...", "path": "<path relative to THAT repo's root, typically reaching outside it>", "description": "what this doc covers" }`.
- **probe**: COMPOSITE, run per repo — for EVERY repo the target checkout declares (map section 1),
  from that repo's root:
  1. `test -f docs/local.config.json` — the file exists;
  2. `jq -e '.docs | type == "array"' docs/local.config.json` — valid JSON with a `docs` array
     (EMPTY is valid — a repo with no external docs to link has `"docs": []`);
  3. every declared `path` resolves relative to that repo's root: `jq -r '.docs[].path' docs/local.config.json`
     and `test -e` each one — UNLESS the entry also declares a well-formed `remote` (the
     dual-resolution fallback: disk first, git-docs MCP second — see `project-config.md`), in which
     case a missing `path` is reported `OK` with a "resolved-via-remote (not verified on disk)"
     note rather than a FAIL (the probe does NOT do an MCP round-trip per entry — that keeps it
     cheap and deterministic);
  4. no entry points INSIDE the repo's own `docs/` (a self-registration is a misuse, not a link).
  PASS = all legs in every repo in scope. FAIL = any repo missing the file, invalid JSON, a
  dangling path with NO `remote` fallback, or a self-registered local doc — name the failing repos
  and entries.
- **remediation**: Create `docs/local.config.json` under EACH repo's own `docs/` and link the
  EXTERNAL knowledge docs this repo's work depends on — each by a path reaching into its owning
  location (e.g. `../backend-proj/docs/architecture.md`), never duplicated, never the repo's own
  local docs:

  ```json
  {
    "docs": [
      { "name": "backend-architecture", "path": "../backend-proj/docs/architecture.md", "description": "system map owned by the backend: topology, schema source of truth, event contracts, key flows" },
      { "name": "shared-infrastructure", "path": "../infra/docs/infra.md", "description": "hosts, containers, DB/broker endpoints, deploy surface" }
    ]
  }
  ```

  If the file exists but a path dangles, fix or remove that entry — a dangling index is worse
  than none (an agent trusts it and reads nothing).
- **required-by**: investigate, fix, review, plan, implementator, execute, design, feature, ticketize
  (context grounding for every path). **On fail: never blocks** — but every run reports it, because
  without the index each session re-discovers the project blind; the architecture map may also live
  behind one of its entries (for a multi-repo product, behind a `remote`-fallback entry pointing at
  the docs repo — see `docs-repo` below and `project-config.md`).

### container-logs

- **what**: Access to the runtime's logs — Layer 2 of every investigation. The map declares the
  runtime (docker / compose / systemd / a log store).
- **probe**: For docker: `docker ps` lists containers AND `docker logs --tail 1 <one-declared-container>`
  returns a line (composite — both legs). For another runtime: the equivalent list + read-one-line
  pair the map declares. PASS = a real log line comes back. FAIL = daemon unreachable, container
  absent, or empty read errors.
- **remediation**: Start / point the container runtime at the right host (docker context, DOCKER_HOST,
  or SSH to the box the map names); if the container names drifted, update the map's inventory.
- **required-by**: investigate. **On fail: blocks the log layer only** — DB/broker layers still run;
  say which layer is degraded.

### db-read

- **what**: SQL evidence for Layer 3 — via the dev, ONLY. By hard constraint of the `investigate`
  skill, the agent never queries a shared or deployed database by any means (not even SELECT): it
  prepares schema-verified queries, hands them to the dev, and interprets the pasted results.
  (Local ephemeral test databases the repo's own test suite spins up, with no production data,
  are exempt — running the suite is fine.)
- **probe**: MANUAL by design — there is deliberately no automated connection to probe. Do NOT
  test connectivity, do NOT install a client, do NOT read connection strings from env files for
  this entry.
- **remediation**: none — the working path IS the dev running the prepared SQL. Automating this
  is not "optional automation"; it is forbidden by the investigate skill's hard rules.
- **required-by**: investigate. **Never blocks; never red.**

### broker-read

- **what**: Read access to the message broker's stream/consumer state — Layer 4 (backlogs, dead
  consumers). Broker URL and stream names come from the map.
- **probe**: `nats --server <MESSAGE_BROKER_URL> stream ls` (or the Kafka/AMQP equivalent the map
  declares) AND `... stream info <one-declared-stream>` (composite). PASS = the declared stream
  reports its message counts. FAIL = CLI missing, connection refused, stream absent.
- **remediation**: Install the broker CLI (`nats` via `brew install nats-io/nats-tools/nats`, or
  the project's equivalent); network to the broker host must be up; if the stream name drifted,
  update the map's contracts section.
- **required-by**: investigate. **On fail: blocks the broker layer only.**

### health-endpoints

- **what**: The services' health/liveness endpoints answer — Layer 1. Ports/paths from the map's
  inventory.
- **probe**: `curl -sf --max-time 5 <base>/<health-path>` for each declared HTTP service. PASS =
  every declared endpoint returns its health payload. FAIL = any declared endpoint times out or
  errors (name the ones that failed).
- **remediation**: If ALL fail: check network/VPN/tunnel to the environment first — then treat it
  as an outage finding, not a preflight gap. If ONE fails: that service is down or its port
  drifted; either is itself an investigation finding — record it.
- **required-by**: investigate. **On fail: never blocks** — a dead endpoint is evidence, not a
  setup gap.

### repo-gate

- **what**: The toolchain to run a repo's mechanical gate locally (format / lint / build / test) —
  what fix-mode commits are gated on.
- **probe**: In the canonical service repo: the toolchain version command succeeds (e.g.
  `cargo --version` / `node --version` per the map) AND the repo's cheapest gate target runs
  (e.g. `make check` or the map-declared equivalent) to completion (composite). PASS = both.
  FAIL = toolchain missing or the gate target errors on a clean tree.
- **remediation**: Install the toolchain the repos use (map section 1); run the gate once
  manually to surface missing system deps (native libs the map's ops-gotchas section lists) and
  install them.
- **required-by**: fix, execute. **On fail: blocks fix-mode and executor runs** — investigation proceeds.

### git-remote-auth

- **what**: Authenticated fetch from the project's git remotes — review-mode fetches the author's
  branch; fix-mode pulls the latest base.
- **probe**: AMBIENT-FIRST — the capability is "can git authenticate", not "is a specific recipe
  set". In one declared repo: `GIT_TERMINAL_PROMPT=0 git ls-remote origin HEAD` (fails fast
  instead of hanging on a prompt). PASS = a ref hash prints. FAIL = auth error, prompt-blocked,
  or host unreachable.
- **remediation**: Fix the credential path the dev normally uses (credential helper / keychain /
  SSH key for the host the map names); network/VPN to the git host must be up.
- **required-by**: review, fix, execute. **On fail: blocks review-mode, fix-mode base updates, and executor base-branch setup.** (Every path's repo state gate also fetches — `target-checkout` leg 4 — so an auth failure additionally leaves freshness unverified there; per that entry, the read-only paths proceed with "freshness unverified" stated in the deliverable.)

### project-config

- **what**: `project.config.json` — the per-project binding the forward-design skills read: WHERE
  the knowledge base lives (`docsRepo`) and WHICH external tools this project uses (`tracker`,
  optional `docs`). See `project-config.md` for the schema. Without it, `design`/`feature`/`ticketize`
  do not know where to write or which tracker to file to.
- **probe**: COMPOSITE, at the file's convention path (per `project-config.md`): 1. the file exists;
  2. `jq -e .` parses it; 3. a `docsRepo` block is present with a `path` or a `remote`; 4. a
  `tracker` block is present, OR is explicitly `null` (a deliberate "this product files no tickets"
  — reported, not a gap). PASS = all legs. FAIL = missing, invalid JSON, or `docsRepo` absent.
- **remediation**: run `preflight`'s SETUP MODE — it detects the tracker/docs MCP servers actually
  connected in the session, proposes a binding, and writes `project.config.json` on the dev's
  explicit OK, then re-probes. Connecting the MCP server itself stays the dev's (printed, never done).
- **required-by**: design, feature, ticketize. **On fail: blocks the forward-design paths** (they need
  the docs home and tracker binding); investigation/planning that use only code-repo convention docs
  proceed.

### docs-repo

- **what**: The docs repo — a multi-repo product's knowledge home, where `design`/`feature`/`ticketize`
  write the product design doc, `features/`, and `tickets/`. Parameters (`path`, `remote`) from
  `project-config`'s `docsRepo` block.
- **probe**: COMPOSITE: 1. `test -d <docsRepo.path>/.git` — the docs repo is cloned as a sibling and
  is a git repo (the WRITABLE working home); OR, if absent, 2. `GIT_TERMINAL_PROMPT=0 git ls-remote
  <docsRepo.remote> HEAD` prints a ref (the remote is reachable, so the git-docs MCP can READ it).
  PASS = the clone exists, OR the remote is reachable — say WHICH: writes need the clone; a
  remote-only-reachable docs repo grounds reads but must be cloned before any write.
  FAIL = neither the clone nor the remote is reachable.
- **remediation**: clone the docs repo to `docsRepo.path` (`git clone <docsRepo.remote> <path>`)
  next to the code repos; if the remote itself is unreachable, that is `git-remote-auth`'s
  remediation for the docs host.
- **required-by**: design, feature, ticketize. **On fail (neither reachable): blocks the forward-design
  paths.** Clone-absent-but-remote-reachable is `OK`-with-note for reads; the write skills report
  "clone the docs repo before writing".

### tracker-mcp

- **what**: The bound issue tracker, reachable through its MCP server, with a real READ proven —
  `ticketize` files tickets here. Binding (server name, `projectKey`, `type`, `baseUrl`) from
  `project-config`'s `tracker` block.
- **probe**: COMPOSITE: 1. the bound MCP server (`tracker.mcp`) is connected and its issue
  search/create tools are discoverable in the session (via ToolSearch); 2. a real READ returns a
  payload — search/list issues filtered to the declared `projectKey` returns without error. WRITES
  are NEVER probed — a probe that created an issue would mutate (the `db-read` rule: read-only by
  construction). PASS = tools reachable AND the read returns. FAIL = server not connected, project
  key not found, or auth error. A `tracker: null` binding is `MANUAL` (this product files no tickets
  by design), never FAIL.
- **remediation**: connect the tracker MCP server the binding names (the dev's step — e.g.
  `claude mcp add` / enable the plugin — printed, never done); if the `projectKey`/`baseUrl` drifted,
  fix the `tracker` block (or re-run `preflight` setup mode).
- **required-by**: ticketize. **On fail: blocks ticketize's tracker WRITE only** — the local ticket
  mirror in the docs repo is still produced (drafted); filing is what is blocked.

### docs-mcp

- **what**: An OPTIONAL second docs sink (e.g. Confluence) reachable through its MCP, for products
  that publish prose OUTSIDE the git docs repo. Binding from `project-config`'s `docs` block.
- **probe**: if the `docs` block is `null`/absent → `MANUAL` (no such sink by design; never red).
  Else COMPOSITE: the bound MCP tools are discoverable AND a real READ (fetch/search one page in the
  declared `space`) returns. Writes never probed.
- **remediation**: connect the docs MCP the binding names; fix the `space`/`baseUrl` if drifted.
  Optional by design — a product whose only knowledge home is the git docs repo carries `"docs": null`.
- **required-by**: design, feature (only when publishing to the external sink; the git docs repo is the
  primary home and needs no MCP). **On fail: never blocks** — the git docs repo is the primary
  knowledge home; this sink is a publish target.

### external-truth

- **what**: Verifying external-system facts (a chain explorer, a payment provider dashboard, a
  third-party API console) — Layer 5.
- **probe**: MANUAL by design — these are browser/dashboard checks the dev performs; there is no
  credentialed CLI to probe without inventing one. Reported as `MANUAL`, never red.
- **remediation**: none needed — the working path is the dev's browser. Automating (an API key
  for the explorer) is optional.
- **required-by**: investigate.
