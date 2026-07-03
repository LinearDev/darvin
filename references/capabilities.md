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
- **execute** = the `executor` skill (worktree build via subagents + mechanical gate + /code-review).
- **architect** = the `architect` skill (whole-project sweep; writes the knowledge base other paths read).

## Capabilities

### target-checkout

- **what**: The target project's repos exist locally and are readable — the grounding for every
  path (schema resolution, log-line lookup, review checkout).
- **probe**: From the map's repos root, for each service repo: `git -C <repos-root>/<repo> rev-parse --short HEAD`.
  PASS = every declared repo prints a commit hash. FAIL = missing directory or not a git repo.
- **remediation**: Clone the missing repo(s) into the repos root the map declares, or fix the
  map's repos-root path if the checkout moved.
- **required-by**: investigate, fix, review, plan, implementator, execute, architect. **On fail: blocks all paths.**

### architecture-map

- **what**: The target project's dated architecture map — the read-gate document every
  investigation grounds on (see `architecture-map.md` for what it must contain).
- **probe**: The map file exists at its convention path — `docs/architecture.md` in the repo
  that owns the system view (other repos reach it via their `docs/local.config.json` external
  links), its header carries a
  "Verified against the repos on YYYY-MM-DD" date, and sections 1–7 of the checklist are present
  (non-empty). PASS = all three. FAIL = missing file, undated, or checklist sections absent.
  Additionally report the date's age; a map older than the newest commit across the repos is
  stale — still `OK`, but say so.
- **remediation**: Run the `architect` skill — it sweeps the whole project and writes the map
  (content contract: `architecture-map.md`), the per-feature knowledge files, and the
  documentation indexes, date-stamped.
- **required-by**: investigate, fix, plan, implementator, execute. **On fail: blocks investigation and
  planning** (the `architect` skill is the remediation; `architect` itself is what this FAIL routes to,
  so it is never blocked by it).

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
     and `test -e` each one;
  4. no entry points INSIDE the repo's own `docs/` (a self-registration is a misuse, not a link).
  PASS = all legs in every repo in scope. FAIL = any repo missing the file, invalid JSON, a
  dangling path, or a self-registered local doc — name the failing repos and entries.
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
- **required-by**: investigate, fix, review, plan, implementator, execute (context grounding for every path).
  **On fail: never blocks** — but every run reports it, because without the index each session
  re-discovers the project blind; the architecture map may also live behind one of its entries.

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
- **required-by**: review, fix, execute. **On fail: blocks review-mode, fix-mode base updates, and executor worktree setup.**

### external-truth

- **what**: Verifying external-system facts (a chain explorer, a payment provider dashboard, a
  third-party API console) — Layer 5.
- **probe**: MANUAL by design — these are browser/dashboard checks the dev performs; there is no
  credentialed CLI to probe without inventing one. Reported as `MANUAL`, never red.
- **remediation**: none needed — the working path is the dev's browser. Automating (an API key
  for the explorer) is optional.
- **required-by**: investigate.
