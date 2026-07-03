# Investigation playbook — per-layer recipes

How to work each evidence layer of a backend service project. Prerequisite: the target project's architecture map (see `architecture-map.md`) — it supplies the concrete ports, table names, subjects, and correlation keys these recipes parameterize on.

## Layer 1 — Service health

Hit each relevant service's health/liveness endpoint (from the map) before anything else — a "why did X fail" that coincides with a dead service is a different investigation. For workers with no HTTP surface, check container/process state directly (`docker ps`, systemd, etc.).

## Layer 2 — Logs

Find where logs actually go (map: stdout/container, files, or a log store) and read them there:

```bash
docker ps
docker logs --since 2h <container> 2>&1 | grep -F '<pivot-key>'
```

- Narrow by time window FIRST, then grep — prod log volume can be high, especially if debug/trace ships in release builds.
- Pivot on the project's correlation keys from the map (idempotency/signature UUID, external tx hash, entity id) — never assume a request ID exists. A cross-service story is assembled by following ONE key through each service's log in flow order.
- Grep for the exact no-op/drop log lines identified in the map's flow table, not just "error" — silent drops log at info/warn and then ack.

## Layer 3 — Database (dev-run only — the investigator NEVER connects)

The investigator never opens a DB connection and never executes SQL, not even a SELECT (see the skill's Hard rules). This layer works as a prepare → hand over → interpret loop:

1. **Resolve schema from the canonical source named in the map** (the owning service's ORM schema + migrations) before writing ANY SQL. Duplicated schema copies drift; ORM field names can differ from SQL column names (e.g. a `type_` field mapping to column `type`) — confirm in the schema file.
2. **Prepare the exact query, copy-paste-ready** — real table/column names, the correlation key filled in, one clearly-stated purpose per query ("this tells us whether the intent row was ever created"). Batch related queries into one handover so the dev round-trips once, not five times.
3. **Hand it to the dev, wait for the pasted result** — never fill the gap with an assumed result; a step that needs the DB answer blocks until it arrives.
4. **Interpret**: locate the flow's state row by its correlation key (often in a JSON/jsonb column: `WHERE fields->>'<key>' = '<value>'`), read its status enum, and branch: missing row = intent never created; stuck non-terminal status = stalled downstream; terminal status = look at what read/displayed it.

For mutations (still dev-run, still gated):

- **SELECT-before-UPDATE**: hand over the verification `SELECT` (same `WHERE` as the mutation) first; the mutation goes over only after the dev confirms it returned exactly the intended rows. No exceptions.
- Prefer mutations that mimic the code's own write path (same fields, same atomicity — if the code updates two tables in one transaction, so does the handover), and that neutralize replays (flip the state row to terminal so a later redelivery can't double-apply).

## Layer 4 — Message broker

For a JetStream/Kafka/AMQP-style broker, check stream and consumer health with the native CLI (broker URL and stream/consumer names from the map). NATS example:

```bash
nats stream ls
nats stream info <stream>              # messages, first/last seq
nats consumer info <stream> <durable>  # num_pending, num_ack_pending, last delivered
```

- Growing pending count with no delivery progress = a dead consumer. A common cause: consumer loops that `.unwrap()`/rethrow handler errors, panicking the task so consumption silently stops until restart — check the consuming service's logs for a panic backtrace.
- Distinguish the three loss modes, they have different remedies:
  - **un-ack'd, pending** — redelivered after consumer restart; DO NOT manually apply the effect or it double-applies.
  - **ack'd-and-dropped** — handler logged a no-op branch and ack'd; gone for good, manual remediation may be warranted.
  - **never published** — the producer's trigger never fired; look upstream.

## Layer 5 — External systems

Whatever sits outside the codebase (a blockchain, a payment provider, a third-party API): verify the external truth independently via its explorer/dashboard/API before trusting any internal record about it. Check exactly the fields the ingesting code validates (destination, reference/comment format, amount) — each validation is a potential silent-drop condition. Note whose value is authoritative: systems often credit the externally-reported amount (minus fees), not the user-intended one — a mismatch then credits the actual value rather than failing.

## The silent-drop hunting method

When an event or update "disappeared" with no error anywhere:

1. From the map's flow table, list every no-op/early-return branch along the path (validation rejects, "not found → Ok(())", dedup misses, mismatch warnings).
2. Grep each service's logs for those branches' exact log lines around the incident window.
3. Check consumer health (Layer 4) — a panicked consumer produces the same symptom as a drop.
4. Only after these, consider the exotic explanations.

## Generic stuck-flow checklist (in order)

1. **State row** by correlation key — status? missing = intent never created; non-terminal = stalled downstream; terminal = presentation-layer question.
2. **Owning service's logs** by the key — did the final handler run? Which no-op branch?
3. **External truth** — did the outside event actually happen, with the exact fields the code validates?
4. **Bridge/ingest service logs** by the external id — did resolution run? Which drop branch?
5. **The trigger** — did the entry-point (webhook, poller, cron) fire at all? Access logs.
6. **Broker consumer health** — dead task / backlog on the relevant stream.

## Environment sanity

Before comparing anything across services, confirm they point at the SAME infrastructure: same physical DB (host/port/user can differ per service and still be — or not be — the same instance), same broker, same network (testnet vs mainnet, staging vs prod). An "inconsistency" between two services looking at different environments is not a bug.
