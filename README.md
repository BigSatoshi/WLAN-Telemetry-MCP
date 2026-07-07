# wlan-telemetry-mcp

A **retrieval-only** MCP server for enterprise wireless telemetry. It fetches raw troubleshooting
data — client events, AP events, RF health, roaming history, gateway/switch diagnostics — from
wireless management platforms and returns it **verbatim, normalized only for time and provenance**,
inside a versioned response envelope.

It does **not** analyze, correlate, classify, or conclude. Analysis belongs to consuming tools
(a separate analysis product, or an interactive Claude session). See `docs/01-scope-and-non-goals.md`.

## Supported backends

| Backend | Status | Driver package |
|---|---|---|
| Aruba Central (AOS-10) | **v1 target — implement first** | `drivers/aruba_central` |
| Cisco Catalyst Center (ex-DNA Center) | Planned — contract stress test | `drivers/catalyst_center` |
| Cisco Meraki Dashboard | Planned — capability-matrix stress test | `drivers/meraki` |
| Cisco WLC 9800 direct (RESTCONF) | Deferred | — |
| Other vendors (Mist, Ruckus, Extreme…) | Via third-party drivers against the driver contract | — |

## Repository documents

| Doc | Purpose |
|---|---|
| `CLAUDE.md` | Non-negotiable invariants for agentic development. Read every session. |
| `docs/01-scope-and-non-goals.md` | What this server is, what it is explicitly not, compliance posture. |
| `docs/02-envelope-schema.md` | The versioned response envelope. **The most important contract in the repo.** |
| `docs/03-driver-contract.md` | Abstract driver interface, capability matrix, connection/config model, auth ownership. |
| `docs/04-tool-catalog.md` | The complete, closed list of MCP tools with descriptions and acceptance criteria. |
| `docs/05-testing-and-fixtures.md` | Recorded-fixture contract testing, sanitization rules, known pathological fixtures. |
| `docs/06-security-threat-model.md` | Threat model, trust zones, injection defenses, security acceptance criteria, review summary. |
| `docs/methodology-source.md` | Operator's troubleshooting methodology (source doctrine for judgment calls). |

## Build order (do not reorder)

1. **Envelope models** — implement `docs/02` as Pydantic models + JSON Schema export. Freeze at `0.x`.
2. **Driver contract** — implement `docs/03` as an ABC + capability matrix types. No driver yet.
3. **Fixture harness** — implement `docs/05` loader + sanitization checker before any driver code.
4. **Aruba Central driver** — transport class isolated from driver logic (fixtures now, live later:
   going live must be a config change, not a rewrite). Implement only the tools in `docs/04`,
   one tool at a time: fixtures → acceptance tests → implementation → byte-fidelity check → commit.
5. **FastMCP server layer** — tool registration using the exact description text from `docs/04`.
6. **Dogfood milestone** — connect via stdio to a Claude session and replay a closed case's
   data-gathering (CASE-004 / CASE-006 fixtures). Revise envelope, then tag `schema_version 1.0.0`.
7. Only after 1.0.0: analysis-tool integration (separate project), then Catalyst Center driver.

## Non-goals (summary — full list in docs/01)

No analysis. No write operations. No arbitrary vendor passthrough. No credentials in code,
fixtures, logs, or responses. No tools outside `docs/04` without a spec change first.

## License / distribution

Intended to be shippable to third parties. Every design decision assumes an external security
reviewer will audit the tool catalog, envelope, and credential scopes in minutes, not days.
