# 05 — Testing & Fixtures

**Status:** Draft for v1. The fixture harness is built **before** any driver code
(README build order step 3).

## 1. Strategy: recorded-fixture contract tests

All driver and envelope tests run against recorded backend responses stored in-repo. No test
ever calls a live vendor API. Rationale:

- Development proceeds fully before live API credentials are authorized — the management
  gate blocks go-live, not the build.
- Vendor rate limits are never consumed by CI.
- Real, historical troubleshooting exports — including pathological ones — become permanent
  executable regression checks encoding hard-won methodology lessons.
- Byte-fidelity (`raw` untouched) is only provable against a known-good recording.

## 2. Fixture layout

```
tests/fixtures/
  aruba_central/
    client_events/
      silent_window/              # scenario name
        request.json              # tool params as the test issues them
        backend/                  # recorded transport-level responses, one file per call
          001_response.json
          002_response.json
        expected_envelope.json    # full expected envelope (or targeted assertions file)
        README.md                 # provenance note: which (sanitized) real case, what it proves
    ap_events/
      partial_window_0859/
      paginated_three_pages/
    diagnostic/
      gw_show_log_all_basic/
      poll_timeout/
      token_echo_error/           # backend error that echoes a credential — redaction test
    ...
```

Rules:

- `backend/` files are byte-preserved as recorded (post-sanitization) — they substitute at
  the driver's transport class, not at the driver method, so pagination/backoff logic is
  actually exercised.
- Every scenario README states provenance and the specific behavior it locks in.
- `expected_envelope.json` comparisons ignore volatile fields (`retrieved_at_utc`,
  `record_id`) via a documented normalizer; `raw` comparison is always exact bytes.

## 3. Sanitization — mandatory before any fixture enters the repo

This project may ship publicly. **No real identifier ever enters version control.**

| Identifier | Rule |
|---|---|
| MAC addresses | Replace with locally-administered range `02:xx:...`, **consistently per fixture set** (same real MAC → same fake MAC everywhere, or timeline cross-references break) |
| IP addresses | Map into `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (TEST-NET), consistent mapping |
| Hostnames / AP names | Structure-preserving pseudonyms (keep prefix pattern & length class, e.g. `SITE1XW0281`) so parsers face realistic shapes |
| Serials / tenant IDs / session IDs | Random same-format replacements |
| Usernames / real names | Remove or replace with `user01…` |
| Site names | Generic (`SITE-A`) |
| Timestamps | **Keep real** (relative structure is the point); shifting all timestamps in a set by a constant offset is permitted if desired |
| Log line structure, event text wording, field order | **Never altered** — that's what's under test |

Tooling requirement: a `sanitize-check` script (regex sweep for MAC/IPv4/known org patterns)
wired as a pre-commit hook and a CI job. A fixture that fails the sweep fails the build.

## 4. Canonical pathological fixtures (v1 must include all)

These encode real failure modes from prior casework. Each is a named scenario with a
one-line "lesson" in its README.

| # | Scenario | Source lesson | Locks in |
|---|---|---|---|
| P1 | `ap_events/partial_window_0859` | Real AP export began 08:59 local against an 08:34 incident; truncation was invisible and cost investigation time | `partial_window` gap with exact `covered_from_utc`; `complete: false` (T05-1, E-3) |
| P2 | `client_events/silent_window` | A client log with only a morning connection sequence, then hours of true silence — the strongest wireless-clearing evidence | empty remainder + `complete: true` ⇒ silence is a *finding*, never a gap (E-4) |
| P3 | `client_events/tz_boundary` | UTC↔CEST conversion is a recurring operational hazard | dual timestamps exact across a DST transition (E-6) |
| P4 | `ap_events/paginated_three_pages` | Default exports truncate; pagination must reassemble losslessly | zero loss/dup, page count recorded (T05-2) |
| P5 | `diagnostic/gw_show_log_all_basic` | Gateway layer clearance requires verbatim CLI lines | per-line records, `raw` exact (T10-2) |
| P6 | `diagnostic/poll_timeout` | Async command facility can hang | `retrieval_error` gap, bounded polling (T10-3) |
| P7 | `errors/token_echo_error` | Backends echo auth material in error bodies | redaction in envelope, logs, exceptions (E-7) |
| P8 | `series/metric_partially_supported` | Vendors expose different metric sets | supported series returned + `unsupported_by_backend` gap for the rest (T06-1) |
| P9 | `errors/rate_limited_429` | Strict per-org limits (Meraki-class) | backoff then `rate_limited` gap, partial data kept (D-4) |
| P10 | `vendor_insights/clean_0_0_0` | A 0/0/0 insights result is itself corroborating data | empty + `complete: true`, vendor fields only in `vendor_fields` (T11-1) |

## 5. Test tiers

1. **Envelope/unit** — pure model validation, canonicalization, tz math (property-based tests
   for MAC formats and tz conversion encouraged).
2. **Driver contract** — fixtures at the transport seam; per-tool acceptance criteria from
   `docs/04` implemented as named tests (`test_T05_1_partial_window`), so spec↔test traceability
   is grep-able.
3. **Core-with-FakeDriver** — proves core vendor-independence (D-1) and gap-representation
   ownership.
4. **MCP surface** — server started in-process over stdio; assert the registered tool list
   equals the catalog exactly (name + description text hash) — a failing test is the
   mechanical enforcement of "the catalog is closed"; assert every response validates against
   the exported JSON Schema.
5. **Dogfood replay (manual milestone, scripted where possible)** — a Claude session drives
   a closed case's data-gathering against the fixture-backed server; findings feed the final
   pre-1.0 envelope revision.

## 6. Live smoke tests (post-authorization, not CI)

A separate, manually-invoked suite (`make smoke CONNECTION=...`) that runs read-only calls
against a live tenant and checks: auth flow, one page of each endpoint, schema validation.
Never asserts on data content. Documented as the entire go-live procedure — if smoke passes,
the config-change cutover is done.

## 7. Definition of done, per tool

A catalog tool is done when: fixtures exist (happy path + at least one pathological where
applicable) · acceptance-criteria tests named per `docs/04` pass · byte-fidelity diff passes ·
sanitize-check passes · audit-log entries asserted · description text registered verbatim.
One tool per commit.
