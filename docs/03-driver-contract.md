# 03 — Driver Contract

**Status:** Draft for v1. The contract is validated, not just designed: Catalyst Center is the
planned second implementation (stress test), Meraki the third (capability-matrix stress test).
Do not write speculative code for either during v1.

## 1. Architecture

```
┌────────────────────────────────────────────────────┐
│ FastMCP server layer                               │
│  - tool registration (descriptions from docs/04)   │
│  - transport: stdio + streamable HTTP (+auth)      │
│  - audit log, request validation                   │
├────────────────────────────────────────────────────┤
│ Core                                               │
│  - envelope construction (docs/02)                 │
│  - timestamp normalization (single implementation) │
│  - identifier canonicalization                     │
│  - connection registry / config loading            │
│  - driver discovery (entry points)                 │
├──────────────┬──────────────┬──────────────────────┤
│ aruba_central│ catalyst_    │ meraki   (planned)   │
│ driver       │ center       │                      │
│  auth        │ (planned)    │                      │
│  transport   │              │                      │
│  pagination  │              │                      │
│  backoff     │              │                      │
│  parsers     │              │                      │
└──────────────┴──────────────┴──────────────────────┘
```

Hard rules:

- **Core contains zero vendor logic.** If a `if vendor == "aruba"` appears in core, the
  design has failed.
- **Drivers contain zero interpretation.** Drivers map backend responses into Record/Series
  objects and declare gaps. Category mapping tables are the only "judgment" a driver holds,
  and they are fixture-tested.
- **Transport isolation.** Each driver's HTTP layer is one thin class implementing
  `send(request) -> response` so tests substitute recorded fixtures and go-live is config.

## 2. Abstract interface (normative sketch)

```python
class WirelessBackendDriver(ABC):
    vendor_id: str            # "aruba_central" | "catalyst_center" | "meraki" | ...
    driver_version: str

    @abstractmethod
    def capabilities(self) -> CapabilityMatrix: ...

    # Retrieval methods — 1:1 with catalog tools that touch a backend (docs/04).
    # All windowed methods take start_utc/end_utc as timezone-aware datetimes; the core
    # has already validated presence and converted from site-local if needed.
    @abstractmethod
    def get_client_360(self, mac: str) -> DriverResult: ...
    @abstractmethod
    def get_client_events(self, mac: str, start_utc, end_utc) -> DriverResult: ...
    @abstractmethod
    def get_ap_events(self, ap_name: str, start_utc, end_utc) -> DriverResult: ...
    @abstractmethod
    def get_client_health_series(self, mac: str, metrics: list[str], start_utc, end_utc) -> DriverResult: ...
    @abstractmethod
    def get_rf_health_series(self, ap_name: str, band: str | None, metrics: list[str], start_utc, end_utc) -> DriverResult: ...
    @abstractmethod
    def get_roaming_history(self, mac: str, start_utc, end_utc) -> DriverResult: ...
    @abstractmethod
    def get_arm_neighbors(self, ap_name: str) -> DriverResult: ...
    @abstractmethod
    def get_vendor_insights(self, subject: Subject, start_utc, end_utc) -> DriverResult: ...
    @abstractmethod
    def run_diagnostic_command(self, device: DeviceRef, command_id: str) -> DriverResult: ...
```

`DriverResult` carries records/series **plus** the driver-observed gap facts (covered range,
pagination truncation, errors). The **core** converts these into envelope `completeness` —
drivers report facts, core owns representation.

Unsupported methods: a driver whose capability matrix marks a capability `unsupported` may
raise `UnsupportedCapability`; the core short-circuits before calling (envelope criterion E-5),
so the raise is a defensive backstop only.

## 3. Capability matrix

Capability IDs (v1): `client_360` · `client_events` · `ap_events` · `client_health_series`
· `rf_health_series` · `roaming_history` · `arm_neighbors` · `vendor_insights`
· `diagnostic_commands`

```jsonc
{
  "vendor": "meraki",
  "capabilities": {
    "client_events":       { "support": "supported" },
    "arm_neighbors":       { "support": "unsupported", "note": "No RRM neighbor API in Dashboard" },
    "diagnostic_commands": { "support": "unsupported", "note": "Cloud-managed; no controller CLI" },
    "rf_health_series":    { "support": "partial",
                             "note": "channel_utilization_pct available; noise_floor_dbm not exposed",
                             "metrics": ["channel_utilization_pct", "client_count"] },
    ...
  },
  "diagnostic_command_ids": []            // per §5, only for drivers supporting them
}
```

`support` ∈ `supported | partial | unsupported`. `partial` **requires** a `note` and, for
series capabilities, the explicit `metrics` list. The matrix is what `get_capabilities`
returns, verbatim.

**Consumer contract:** "absent from this backend" must be discoverable *before* querying and
distinguishable from "no data" *after* querying. Both paths are tested.

## 4. Connection & configuration model

The server has no notion of hardcoded sites. Operators define **connections**:

```yaml
connections:
  es-bcn-central:
    driver: aruba_central
    site_label: ES-BCN
    site_timezone: Europe/Madrid
    credentials_ref: env:ARUBA_ESBCN     # indirection only — never inline secrets
    options:
      base_url: https://apigw-eucentral3.central.arubanetworks.com
  branch-meraki:
    driver: meraki
    site_label: BRANCH-01
    site_timezone: Europe/Rome
    credentials_ref: env:MERAKI_RO_KEY
```

- `credentials_ref` points into the operator's environment/secret store. Config files with
  inline secrets must fail validation loudly.
- `site_timezone` is authoritative for `ts_local`. If absent, core uses UTC and flags it in
  `connection.site_label`/docs — never guesses from geography.
- Driver discovery via Python entry points (`wlan_telemetry_mcp.drivers`), enabling
  third-party driver packages without core changes.

## 5. Diagnostic command allowlist (per driver)

For backends with a remote-command facility (Aruba Central Device Troubleshooting API;
Catalyst Center Command Runner), the driver declares a **closed list of command IDs**, each
mapping to exactly one read-only command:

Aruba Central v1 allowlist (initial — extend only via spec change):

| command_id | Device type | Backend command |
|---|---|---|
| `gw_show_log_all` | gateway | `show log all` |
| `gw_datapath_utilization` | gateway | datapath CPU/utilization stats |
| `gw_show_version` | gateway | `show version` (platform check is methodology step 1) |
| `gw_tunnel_summary` | gateway | tunnel/user summary |
| `sw_show_log` | AOS-CX switch | `show log` |
| `sw_show_interface` | AOS-CX switch | `show interface <port>` counters — **parameterized**, see grammar rule below |
| `ap_arm_history` | AP | ARM/RRM history |

Rules:

- The allowlist is part of the driver's shipped capability declaration; `run_diagnostic_command`
  rejects unknown IDs *before* any backend call.
- **Parameterized commands require a spec-defined argument grammar** (`docs/06` T-B).
  `sw_show_interface` takes exactly one argument `port` matching
  `^[0-9]{1,2}/[0-9]{1,2}/[0-9]{1,3}$` (AOS-CX member/slot/port). Command text is assembled
  only from the fixed template plus the validated argument; free-form arguments are rejected
  before any backend call (criterion S-6). A parameterized command without a defined grammar
  cannot ship.
- Output is raw CLI text → one Record per line where line-oriented, with `category`
  `gateway`/`switch`, `raw` untouched. Optional structured extraction (TextFSM) may populate
  `vendor_fields`, but only where a fixture-tested template exists; otherwise raw-only.
- The async submit/poll mechanics (session ID, polling, timeout) are driver-internal;
  a poll timeout is a `retrieval_error` gap.

## 6. Backend operational responsibilities (driver-owned)

| Concern | Requirement |
|---|---|
| Auth | Driver owns the full flow (Central OAuth2 refresh; Meraki API key; Catalyst token). Tokens cached in memory only. |
| Pagination | Driver iterates to window completeness; hard caps ⇒ `pagination_truncated` fact. |
| Rate limits | Driver owns backoff (Meraki per-org limits are strict). Exhausted budget ⇒ `rate_limited` fact with any partial data retained. |
| Retries | Idempotent GETs: bounded retry with jitter. Non-2xx after retries ⇒ `retrieval_error`. |
| Redaction | Any backend error text is passed through a redaction filter before logging/enveloping. |
| Min credential scope | Documented per driver in its README: Central = monitoring read-only; Catalyst = OBSERVER role; Meraki = read-only key. |

## 7. Acceptance criteria (contract layer)

- **D-1**: Core test suite runs against a `FakeDriver` implementing the ABC — proves core has
  no vendor dependencies.
- **D-2**: `get_capabilities` output for the Aruba driver validates against the matrix schema
  and matches its actual method behavior (an `unsupported` capability's method raises).
- **D-3**: Unknown `command_id` ⇒ rejected with validation error; zero backend calls (assert
  on transport spy).
- **D-4**: Rate-limit fixture (429 sequence) ⇒ backoff invoked, then `rate_limited` gap; no
  unbounded retry.
- **D-5**: A second, trivial in-repo test driver (e.g., static-fixture "nulldriver") can be
  installed via entry point and discovered without core modification.
