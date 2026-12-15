# Data Model

## Managed Device

Represents a device known to Local Manager.

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `id` | string | Yes | Stable opaque identifier |
| `display_name` | string | Yes | Non-empty operator-facing name |
| `status_observation` | Status Observation | No | Absent means status is unavailable |

**Validation**:
- A missing device set means no-device state.
- A present device with no status observation is not a no-device state.
- An unknown or invalid status observation is unavailable, never current.

## Status Observation

Represents the latest known status for a managed device.

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `collected_at` | RFC3339 timestamp | No | If present, must be parseable |
| `availability` | enum | Yes | `available` or `unavailable` |

**Derived state**:
- `no_device`: the managed-device set is empty
- `unavailable`: collection is unavailable or timestamp is missing or invalid
- `current`: `availability=available` and elapsed age is 0 through 10 seconds
- `stale`: `availability=available` and elapsed age is more than 10 seconds

Future timestamps are invalid for freshness and must be displayed as
unavailable.

## Workflow Destination

Represents console navigation to an adjacent workflow.

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `id` | enum | Yes | `devices`, `monitoring`, `containers`, or `deployments` |
| `label` | string | Yes | Non-empty operator-facing label |
| `href` | string | Yes when available | Relative destination |
| `available` | boolean | Yes | Controls navigation or unavailable presentation |

**Validation**:
- An unavailable destination is labeled unavailable and is not a broken link.
- Workflow metadata does not make the console responsible for adjacent behavior.

## Console Snapshot

The read-only aggregate supplied to the browser.

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `devices` | Managed Device[] | Yes | Empty means no-device state |
| `workflows` | Workflow Destination[] | Yes | May contain unavailable destinations |
| `generated_at` | RFC3339 timestamp | Yes | Snapshot creation time |

No snapshot is persisted. Only the latest request result is rendered.
