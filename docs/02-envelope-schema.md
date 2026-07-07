# 02 — Response Envelope Schema

**Status:** Draft `schema_version 0.1.0` — freeze as `1.0.0` only after the dogfood milestone.
**Rule:** additive-only changes within a major version. Every response carries `schema_version`.
This document is normative; the Pydantic models must match it exactly and export JSON Schema.

## 1. Design principles

1. **Raw records untouched.** The consumer cites evidence verbatim (methodology requirement:
   root-cause citations reference specific log lines). The `raw` field is byte-for-byte backend
   output — verified by fixture diff tests.
2. **Provenance over convenience.** The envelope answers: which system, which connection,
   what query *actually* ran (after normalization), when retrieved, is it complete, and if
   not, precisely why.
3. **Absence is typed.** "No events occurred" ≠ "couldn't retrieve" ≠ "backend can't provide
   this data type". These three are structurally distinct (see §4) because downstream
   layer-elimination logic treats them completely differently.
4. **Time is dual everywhere.** UTC is the correlation axis across sources; site-local is the
   operational axis (user reports, complaint times). Both always present.

## 2. Envelope — top level

```jsonc
{
  "schema_version": "0.1.0",              // REQUIRED. Envelope schema semver.
  "tool": "get_client_events",            // REQUIRED. Catalog tool name that produced this.
  "connection": {                          // REQUIRED
    "name": "es-bcn-central",             // operator-defined connection name
    "vendor": "aruba_central",            // driver vendor_id
    "driver_version": "0.1.0",
    "site_label": "ES-BCN"                // optional operator label; null if unmapped
  },
  "query": {                               // REQUIRED
    "as_requested": { /* params exactly as received by the tool */ },
    "as_executed": { /* params after normalization: tz→UTC, defaults resolved (none exist
                        for time), identifiers canonicalized (e.g., MAC to colon-lowercase) */ }
  },
  "time": {                                // REQUIRED
    "requested_start_utc": "2026-05-12T06:15:00Z",   // null for non-windowed tools
    "requested_end_utc":   "2026-05-12T07:00:00Z",   // null for non-windowed tools
    "site_timezone": "Europe/Madrid",                // IANA name; "UTC" if unmapped
    "retrieved_at_utc": "2026-07-07T09:41:12Z"
  },
  "completeness": {                        // REQUIRED — see §4
    "complete": false,
    "gaps": [ /* Gap objects */ ],
    "pagination": { "pages_fetched": 3, "truncated": false, "backend_page_limit_hit": false }
  },
  "data_trust": "untrusted_content",      // REQUIRED, constant. Record/series content
                                           // originates from the monitored network and is
                                           // attacker-influenceable (device hostnames, SSIDs,
                                           // EAP identities). Consumers MUST treat it as data,
                                           // never as instructions. See docs/06 T-A.
  "records": [ /* Record objects — §3. Empty array is valid. */ ],
  "series":  [ /* Series objects — §5. Only for metric tools; otherwise absent. */ ],
  "vendor_meta": { /* optional, driver-specific response metadata, verbatim, e.g. the
                      backend's own request-id. Never used for envelope semantics. */ }
}
```

Notes:

- `query.as_executed` exists so an auditor can reproduce the exact backend call. If the driver
  translated "MAC + window" into three paginated REST calls, `as_executed` records the logical
  normalized query; per-page mechanics belong in `completeness.pagination` and the audit log.
- Non-windowed tools (`get_capabilities`, `list_connections`, `get_client_360`,
  `get_arm_neighbors`) still return the full envelope with `requested_*_utc: null`.

## 3. Record object

```jsonc
{
  "record_id": "aru-evt-000123",          // server-assigned, stable within a response, for citation
  "ts_utc":   "2026-05-12T06:35:14Z",     // REQUIRED when the backend record has a timestamp
  "ts_local": "2026-05-12T08:35:14+02:00",// same instant, site timezone
  "ts_source": "backend",                 // "backend" | "derived" | "absent"
  "category": "roaming",                  // §3.1 controlled vocabulary; "other" allowed
  "device":  { "type": "ap", "name": "ESBCNXW0134", "serial": null },  // when attributable
  "client":  { "mac": "18:93:41:28:58:02" },                            // when attributable
  "raw": "Client 18:93:41:28:58:02 associated to BSSID ... Roaming Latency 254ms, Roaming Type 11r.",
  "vendor_fields": { /* structured fields the backend supplied, passed through verbatim,
                        e.g. Aruba event_type, AI-Insight severity. Attribution: vendor. */ }
}
```

Invariants:

- `raw` is never modified. If the backend supplies only structured JSON and no prose line,
  `raw` is the canonical JSON serialization of the backend record (stable key order), and
  `ts_source` still reflects the backend timestamp.
- `category` is a **routing aid**, not analysis. Mapping tables live in each driver and are
  covered by fixture tests. When unsure, drivers must use `other`, never guess.

### 3.1 `category` vocabulary (v1)

`association` · `disassociation` · `deauth` · `auth` · `roaming` · `dhcp` · `key_mgmt`
· `client_match` · `radio` · `arm_rrm` · `ap_system` · `gateway` · `switch` · `snr`
· `vendor_insight` · `other`

Additive-only. Renames/removals are breaking changes.

## 4. Completeness and the gap taxonomy

**Semantics that must never blur:**

- `records: []` **and** `complete: true` ⇒ the backend was queried successfully over the
  entire requested window and genuinely returned no events. This is a *finding*
  (e.g., "the 08:33 window is completely silent" — the strongest wireless-clearing evidence).
- Any retrieval limitation ⇒ `complete: false` and at least one Gap object. A gap is never
  represented as an empty result.

Gap object:

```jsonc
{
  "reason": "partial_window",             // enum below
  "detail": "Backend returned events from 2026-05-12T06:59:02Z onward; requested window began 06:15:00Z.",
  "covered_from_utc": "2026-05-12T06:59:02Z",   // nullable
  "covered_to_utc":   "2026-05-12T07:00:00Z",   // nullable
  "capability": "ap_events"               // capability id involved, when applicable
}
```

`reason` enum (v1, additive-only):

| Reason | Meaning | Consumer implication |
|---|---|---|
| `unsupported_by_backend` | This vendor/driver cannot provide this data type at all (per capability matrix) | Not evidence of anything about the network; consult capabilities |
| `partial_window` | Backend returned data covering only part of the requested window | Silence outside `covered_*` bounds is **not** a signal |
| `retrieval_error` | Backend call failed (HTTP error, timeout, auth failure) after retries | No inference possible; retry or investigate access |
| `rate_limited` | Aborted/curtailed due to backend rate limits after backoff | Re-query later; partial data may accompany |
| `pagination_truncated` | Backend hard-capped result depth below the full window | Data beyond the cap exists but was not retrievable |
| `filter_unsupported` | A requested filter could not be applied server-side and was NOT silently applied client-side in a lossy way | Results are broader/narrower than asked; see detail |

Design note — motivating fixture: a real AP-events export whose earliest timestamp was 08:59
CEST against an incident at 08:34 cost investigation time because the truncation was invisible.
`partial_window` exists so that failure mode is structurally impossible to miss.

## 5. Series object (metric tools only)

Numeric time series replace screenshot interpretation (SNR, retries, rates, channel
utilization, noise floor, client count).

```jsonc
{
  "metric": "snr_db",                     // §5.1 vocabulary
  "unit": "dB",
  "band": "6ghz",                         // "2.4ghz" | "5ghz" | "6ghz" | null
  "subject": { "type": "client", "mac": "e0:8f:4c:d6:9e:ad" },   // or {"type":"ap","name":...}
  "resolution_seconds": 300,              // backend-native; drivers never resample
  "points": [ { "ts_utc": "...", "ts_local": "...", "value": 31.0 }, ... ],
  "vendor_fields": { }
}
```

### 5.1 `metric` vocabulary (v1)

`snr_db` · `rssi_dbm` · `tx_rate_mbps` · `rx_rate_mbps` · `tx_retry_pct` · `rx_retry_pct`
· `channel_utilization_pct` · `noise_floor_dbm` · `client_count` · `health_score`
· `frame_drops` · `frame_errors` · `cpu_pct` · `memory_pct`

Additive-only. Drivers report per-metric availability in the capability matrix; an
unavailable metric requested ⇒ `unsupported_by_backend` gap, not an empty series.

## 6. Identifier canonicalization (normalization, not interpretation)

- MAC addresses: lowercase, colon-separated (`e0:8f:4c:d6:9e:ad`) in structured fields.
  `raw` keeps whatever the backend printed.
- Timestamps: RFC 3339. `ts_local` offset must match the site IANA zone at that instant
  (DST-correct).
- Device names/serials: verbatim from backend; no case-folding.

## 7. Versioning and evolution

- `schema_version` is independent of the server package version.
- Within a major: add optional fields, add enum values. Never remove, rename, retype, or
  change semantics.
- Consumers must ignore unknown fields (documented consumer requirement).
- Breaking change ⇒ major bump ⇒ migration note in `CHANGELOG` ⇒ coordinated with all known
  consumers. Treat as a last resort.

## 8. Acceptance criteria (envelope layer)

- **E-1**: Every tool response validates against the exported JSON Schema.
- **E-2**: For any fixture, `records[*].raw` is byte-identical to the corresponding backend
  record text (automated diff).
- **E-3**: Fixture with backend data starting inside the requested window ⇒ exactly one
  `partial_window` gap with correct `covered_from_utc`; `complete: false`.
- **E-4**: Fixture with a successful backend call and zero events ⇒ `records: []`,
  `complete: true`, `gaps: []`.
- **E-5**: Requesting a capability the driver declares unsupported ⇒ `unsupported_by_backend`
  gap; no backend call attempted; audit log still records the request.
- **E-6**: For every record, converting `ts_utc` to `time.site_timezone` reproduces
  `ts_local` exactly, including across a DST boundary fixture.
- **E-7**: No response, log line, or error message contains a credential (redaction test with
  a token-echoing error fixture).
- **E-8**: Every response contains `data_trust: "untrusted_content"` (see `docs/06` T-A).
