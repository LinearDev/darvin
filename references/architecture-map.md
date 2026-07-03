# Architecture map — what to capture before investigating

The map is the grounding document every investigation reads first. Build it by exploring the target project's code — never from memory — and save it at its convention path: `docs/architecture.md` in the repo that owns the system view (e.g. `backend-proj/docs/architecture.md`), date-stamped ("Verified against the repos on YYYY-MM-DD. When code and this doc disagree, the code wins."). Do NOT register it in the owning repo's own `docs/local.config.json` — that index links EXTERNAL docs only; it is the OTHER repos that link the map from their indexes by relative path (e.g. `../backend-proj/docs/architecture.md`). Refresh sections as they drift.

Capture, with concrete file paths for everything:

## 1. Service inventory

One row per deployable: purpose, port, framework, datastore/broker clients, and how it runs (Dockerfile, entrypoint, env vars, Makefile targets). Explicitly mark scaffolds/WIP services that have no real runtime behavior. Note API surface conventions (route prefix, OpenAPI endpoint, health/liveness endpoints).

## 2. Topology

What is shared vs per-service: databases (which services point at which host/port/user — flag anything that MIGHT be a different instance), message broker, caches, external APIs. A shared-DB topology changes every investigation — say it prominently.

## 3. Schema source of truth

The ONE canonical ORM schema + migrations location (usually the service that owns writes). List every place the schema is duplicated and whether each copy is current or stale. Table list, status enums with their exact values, and any ORM-field→SQL-column name differences. Note representation conventions (e.g. money as split integer units/fractions and the conversion helpers).

## 4. Event / message contracts

Broker, streams, subjects, durable consumer names, payload structs (and which repos duplicate them), who publishes and who consumes each subject. Note consumer-loop error handling (does a handler error panic/kill the task?).

## 5. Errors and logging

Error taxonomy (stable codes/types and where they're defined), logging library and format, where logs land in each environment, log level shipped in prod, and — critically — the project's real correlation keys (request IDs if they exist; otherwise the domain keys: idempotency/signature UUIDs, external tx hashes, entity ids).

## 6. Key flows, step by step

For each money/data-critical flow (deposit, order, sync, ...): the numbered path across services with file:line anchors for each handler, AND a table of every silent-drop / no-op branch along it — condition, behavior (rejected / logged-and-ack'd / panics), and where to see it. Include the dedup/idempotency rule and its blind spots (e.g. only non-terminal rows are matched, so a failed row is never reprocessed). Mark any step whose trigger lives OUTSIDE the repo (external webhook/poller) — those are the "did it even fire?" checks.

## 7. Ops gotchas

Anything that will mislead an investigator: entrypoint bugs, migrations disabled, secrets baked into images, env-file conventions, test-run constraints (sequential-only), missing observability (no metrics, no tracing), notification webhooks and where their alerts land.
