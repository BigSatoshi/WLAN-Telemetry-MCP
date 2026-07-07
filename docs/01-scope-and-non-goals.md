# 01 — Scope and Non-Goals

**Status:** Draft for v1 · **Owner:** Operator · **Consumers:** developers, security reviewers, adopting organizations

## 1. Purpose

`wlan-telemetry-mcp` is a vendor-agnostic MCP server whose sole function is to **retrieve raw
wireless troubleshooting telemetry** from enterprise WLAN management platforms and return it
unmodified, wrapped in a versioned envelope that adds only:

- deterministic timestamp normalization (UTC + site-local),
- provenance (which backend, which connection, which query was actually executed),
- completeness accounting (what was retrieved vs. what was requested, and why any gap exists).

It exists to feed downstream consumers that perform analysis — an interactive LLM
troubleshooting session, or a dedicated analysis tool. The separation is deliberate:
a retrieval-only server is auditable, testable byte-for-byte against manual exports,
and safe to grant read-only credentials to.

## 2. The boundary rule

> The MCP may **fetch, filter, paginate, and normalize**.
> It may never **interpret, correlate, classify, or conclude**.

Applications of the rule:

| Behavior | In/out | Rationale |
|---|---|---|
| Dual timestamps (UTC + site-local) on every record | **In** | Data hygiene, deterministic, removes a recurring correlation-error class |
| Handling pagination internally; returning complete windows | **In** | Completeness of retrieval is the server's job |
| `gaps[]` reporting (partial windows, unsupported capability, errors) | **In** | Provenance about retrieval, not interpretation of content |
| Light record categorization (`roaming`, `auth`, `dhcp`…) | **In, minimal** | Routing aid only; the verbatim `raw` text remains the evidence |
| Vendor analytics passthrough (e.g., Aruba AI Insights) | **In, labeled** | Returned verbatim under vendor attribution; never re-scored or filtered by "importance" |
| Severity scoring, root-cause fields, summaries, recommendations | **Out** | Analysis — belongs to consumers |
| Deciding what data is "relevant to an incident" (composite fan-out) | **Out** | Encodes investigative judgment; consumers own phase logic. A dumb `batch of explicit requests` facility is acceptable; an opinionated `gather_incident_context` is not. |
| Config/write operations of any kind | **Out** | Different risk class entirely |
| Arbitrary vendor API/CLI passthrough | **Out of core** | Destroys the bounded-surface audit story; see §4 |

## 3. Compliance posture

The design target is that a security reviewer at any adopting organization can verify the
server's blast radius in minutes:

1. **Surface area** — the tool catalog (`docs/04`) is the complete inventory of what the
   system can touch. Nothing else is reachable through this server.
2. **Credential scope** — each driver documents the minimal read-only role/scope to
   provision (Aruba Central: monitoring read; Catalyst Center: observer; Meraki: read-only
   API key). The read-only guarantee lives in the credential, not in code discipline.
3. **Two separate trust decisions** — auth *to* the MCP (who may query) is independent of
   the backend credentials (what may be queried). Both are the operator's to configure.
4. **Audit log** — every tool call recorded with parameters, connection, caller, and
   completeness outcome. This is how an operator later verifies an autonomous consumer
   requested only what its case needed.
5. **Evidence fidelity** — record text is verifiable byte-for-byte against a manual export
   from the vendor console. Divergence is a defect.

## 4. Non-goals (v1 and core, explicitly)

1. **No analysis** of any kind (see §2). This includes "small helpful" additions: event
   deduplication, anomaly flags, "top talkers", trend summaries.
2. **No write or configuration operations**, including "safe" ones (blink LED, ping from AP).
3. **No arbitrary passthrough tool** (`run_vendor_query(raw_endpoint)`) in the shipped core.
   Diagnostic CLI access exists only through the enumerated, allowlisted command catalog in
   `docs/04` §T10. A passthrough may later exist behind an explicit operator opt-in flag,
   documented as voiding the bounded-surface claim — decision deferred until after 1.0.
4. **No Teams / Microsoft CQD / endpoint data.** Different tenant, different auth, different
   trust domain — a separate connector if ever built. Consequence: this server can clear or
   implicate wireless and gateway layers; the WAN/relay layer is implicated only by
   elimination and confirmed elsewhere.
5. **No packet capture initiation.** OTA captures are escalation-level actions performed by
   humans; the server does not trigger them. (Retrieving an already-exported capture file is
   out of scope for v1; may be revisited.)
6. **No multi-vendor drivers in v1.** Aruba Central only. The driver contract generalizes
   on paper; it is *validated* by implementing Catalyst Center second and Meraki third —
   deliberately after the core is proven, because Meraki's thin API (no controller, no
   arbitrary show commands, no RRM neighbor detail) is the honest stress test for the
   capability matrix.
7. **No bundled credentials, no demo tenants, no default connections.**
8. **No UI.** MCP transports only: stdio (local/embedded) and streamable HTTP (remote).

## 5. v1 deliverable definition

v1 is done when:

- Envelope schema implemented and exported as JSON Schema, tagged `1.0.0` after dogfooding.
- Aruba Central driver implements every tool in `docs/04` marked `v1`, passing recorded-fixture
  contract tests including the pathological fixtures in `docs/05`.
- FastMCP server exposes exactly the catalog tools over stdio and streamable HTTP, with
  bearer-token auth required on HTTP.
- Audit logging and credential redaction verified by tests.
- A Claude session has successfully replayed the data-gathering of at least one closed
  real case end-to-end through the server (fixture-backed), and envelope revisions from
  that exercise are folded in.

Live Aruba Central access is **not** required for v1 completion. The transport class is
isolated so that go-live is a connection-config change plus a smoke test.
