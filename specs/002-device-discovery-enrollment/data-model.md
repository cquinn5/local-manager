# Data Model

## Discovery Operation

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `id` | string | Yes | Stable operation identifier |
| `scope_cidr` | string | Yes | Private IPv4 CIDR selected at start |
| `state` | enum | Yes | `starting`, `in_progress`, `complete`, `no_results`, `partial`, `failed` |
| `started_at` | RFC3339 timestamp | Yes | Set before the first probe |
| `finished_at` | RFC3339 timestamp | No | Required for terminal states |
| `candidates` | Discovered Candidate[] | Yes | No managed state inferred |
| `error` | string | No | Actionable failure or interruption text |

## Discovered Candidate

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `id` | string | Yes | Stable identity derived from address plus interface evidence |
| `address` | string | Yes | Private IPv4 address in the operation scope |
| `display_name` | string | Yes | Endpoint metadata or normalized address |
| `interfaces` | Supported Interface[] | Yes | Empty means ineligible |
| `membership_state` | enum | Yes | `candidate`, `enrolled`, or `unavailable` |
| `last_seen_at` | RFC3339 timestamp | Yes | Latest successful probe |

Validation: an address outside the operation CIDR is excluded. Candidates are
eligible only when at least one supported, configured interface is present.

## Managed Device

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `id` | string | Yes | Stable opaque identity |
| `address` | string | Yes | Last verified private IPv4 address |
| `display_name` | string | Yes | Non-empty operator-facing name |
| `interfaces` | Supported Interface[] | Yes | Evidence from successful enrollment |
| `capabilities` | Target Capability[] | Yes | Available or unavailable evidence |
| `enrolled_at` | RFC3339 timestamp | Yes | Set only after successful enrollment |

The managed-device set is the only source of truth for enrollment. Duplicate
requests for an existing identity are rejected and remain unchanged.

## Supported Interface

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `id` | enum | Yes | `local_manager_http` or `generic_http` |
| `base_url` | URI | Yes | Private HTTP/HTTPS endpoint |
| `configured` | boolean | Yes | Must be true for enrollment |
| `probe_evidence` | string | Yes | Safe, actionable detection summary |

An open port or installed Local Manager process alone is not sufficient.
Generic HTTP capability availability is defined by a successful approved
management metadata contract.

## Target Capability

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `id` | string | Yes | Stable capability identifier |
| `status` | enum | Yes | `available`, `unavailable`, `indeterminate` |
| `source_interface` | string | No | Required when available |
| `evidence` | string | Yes | Why the status is known or unknown |

An incomplete capability check may set a capability to `indeterminate`; the
UI must display it as undetected, never available.
