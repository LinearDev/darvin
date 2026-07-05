# Project config & the docs-repo knowledge home

> Governed by `ttt.md`. Read by the forward-design skills (`design`, `feature`, `ticketize`) and by
> `preflight` (which probes and, in setup mode, writes the binding). This file defines WHERE a
> project's knowledge base lives and HOW the skills reach external tools (tracker, docs) for THAT
> project — the plugin ships no project facts; everything project-specific lives in the config
> file described here, inside the user's project, never in a skill.

## `project.config.json` — the per-project binding

One file per product, at the **docs repo root** (the repo that owns the system view — see below).
It declares the knowledge home and the external-tool bindings the skills use for this project.

```json
{
  "docsRepo": {
    "path": "../docs",
    "remote": "git@<git-host>:<group>/docs.git",
    "render": "gitlab"
  },
  "tracker": {
    "mcp": "<mcp-server-name-as-connected>",
    "type": "jira",
    "projectKey": "<KEY>",
    "baseUrl": "https://<tracker-host>"
  },
  "docs": {
    "mcp": "<mcp-server-name>",
    "type": "confluence",
    "space": "<SPACE>",
    "baseUrl": "https://<docs-host>"
  }
}
```

- **`docsRepo`** — the dedicated repo that is this product's knowledge home. `path` is relative to
  the config file (the cloned sibling); `remote` is the git URL used as a fallback and push target;
  `render` names the host whose Markdown preview renders the diagrams (`gitlab` / `github`) so the
  skills know Mermaid fenced blocks will render.
- **`tracker`** — the issue tracker binding `ticketize` writes to. `mcp` is the MCP server NAME as
  connected in the session (one project may use a corporate tracker MCP, another a public
  Atlassian MCP — the binding is what disambiguates when several tracker servers are visible at
  once). `projectKey` / `type` / `baseUrl` parameterize the tracker calls.
- **`docs`** — an OPTIONAL second docs sink (e.g. Confluence) for products that publish prose
  outside the git docs repo. A block set to `null` means "this product deliberately has no such
  sink" — reported OK, not a gap (the same "a deliberate state is not a setup gap" rule the
  `target-checkout` capability uses).

A missing file, or a missing required block, is what `preflight`'s `tracker-mcp` / `docs-repo`
probes FAIL on; the remediation is preflight's setup mode (a gated write of this file).

It lives at the **docs repo root** (`<docs-repo>/project.config.json`). The docs repo is the
product's system-view owner, so a product-wide binding belongs there — not nested under a
`docs/darvin/` tree the pure-docs repo has no other use for. (This supersedes an earlier sketch that
placed it at `docs/darvin/project.config.json`.)

## The docs repo is the knowledge home for a multi-repo product

The `architect` skill (reverse code-mapping) writes the system map to "the repo that owns the
system view". For a single-repo project that is the code repo. For a **multi-repo product**, that
owner is a **dedicated docs repo** — a repo holding only knowledge documents, cloned as a sibling
of the code repos. The forward-design skills write there:

```
<docs-repo>/                         # cloned as a sibling of the code repos
  project.config.json                # the binding above
  architecture.md                    # product architecture            ← design skill
  README.md                          # human navigation index
  features/<feature>.md              # one feature spec per file        ← feature skill
  tickets/<feature>.md               # local ticket mirror (pre-tracker) ← ticketize skill
```

All product-level documents render on the host `docsRepo.render` names — diagrams go in
fenced ```mermaid blocks (topology and component maps in `architecture.md`, sequence/flow diagrams
in feature specs) so the tracker/GitLab preview renders them without an external tool.

**Two layers, two homes.** The docs repo holds the HIGHER-LEVEL view — the product architecture and
the feature specs (the `design` and `feature` outputs). The reverse-mapped, implementation-level
knowledge stays in the CODE repos, alongside the code it describes: `architect`'s per-feature
knowledge files (`docs/darvin/features/<feature>.md`), and any repo-specific implementation docs a
future task needs. The two layers are linked through `local.config.json` — a code repo's index
points UP at the docs repo's architecture and feature specs. So: docs repo = higher view (`design` /
`feature` / `ticketize`); code repos = implementation detail (`architect` / `plan` / `implementator`).

For a multi-repo product the docs repo is therefore "the repo that owns the system view", and its
`architecture.md` (at the docs repo root) is the single system map — `design` initializes it
forward, and `architect` refreshes and verifies it against the code. There are not two competing
architecture documents.

## `local.config.json` gains dual resolution (local path + remote fallback)

So a session finds the knowledge base whether or not the docs repo is cloned, each external-docs
entry MAY carry a `remote` alongside `path`:

```json
{
  "docs": [
    { "name": "product-architecture",
      "path": "../docs/architecture.md",
      "remote": "git@<git-host>:<group>/docs.git#architecture.md",
      "description": "product system map: topology, services, data, event contracts" }
  ]
}
```

Resolution order for a reader: try `path` on disk first; if it is absent and `remote` is declared,
fetch it through the git-docs host's MCP (the `docsRepo.remote` repo). An entry with neither a
resolvable `path` nor a `remote` is a dangling link — the `docs-config` probe still FAILs it.

`name` / `path` / `description` remain required; `remote` is the new OPTIONAL field. This is a
strict superset of the schema the `architect` skill writes and the `docs-config` probe validates —
older indexes without `remote` stay valid.

> **OPEN QUESTION (pending dev confirmation):** how far the `docs-config` probe verifies `remote`.
> Provisional: the probe checks `path` with `test -e` as today; when `path` is absent but a
> well-formed `remote` is present, it reports `OK` with a "resolved-via-remote (not verified on
> disk)" note rather than doing an MCP round-trip per entry (keeping the probe cheap and
> deterministic). A missing `path` with no `remote` stays FAIL.
