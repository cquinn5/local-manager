# Discovery and Enrollment HTTP Contract

All routes require the Local Manager node's private-interface listener. JSON
responses use `application/json`.

## `POST /api/v1/discovery`

Starts a discovery operation.

- Success: `202`
- Conflict: `409` when another discovery operation is active
- Invalid scope/listener: `400`

Example response:

```json
{
  "id": "disc-001",
  "scope_cidr": "192.168.1.0/24",
  "state": "starting"
}
```

## `GET /api/v1/discovery/{operation_id}`

Returns the current discovery operation and discovered candidates.

Terminal states are `complete`, `no_results`, `partial`, or `failed`.
Candidates are always labeled `candidate` or `enrolled`; discovery never returns
them as successfully enrolled.

Example candidate:

```json
{
  "id": "target-192-168-1-42",
  "address": "192.168.1.42",
  "display_name": "Office Printer",
  "interfaces": [
    {
      "id": "generic_http",
      "base_url": "http://192.168.1.42",
      "configured": true,
      "probe_evidence": "approved management metadata detected"
    }
  ],
  "membership_state": "candidate",
  "last_seen_at": "2026-12-15T21:00:00Z"
}
```

## `POST /api/v1/enrollment`

Explicitly starts enrollment for a candidate.

Request:

```json
{"candidate_id": "target-192-168-1-42"}
```

Response states:

- `202` with `state: pending`
- `200` with `state: succeeded` after membership is committed
- `409` for an existing managed device
- `422` for no supported configured interface or an unavailable candidate
- `503` for a transient target failure

The response must include an explicit `managed` boolean and must never change
membership until enrollment succeeds.

## `GET /api/v1/devices`

Returns managed membership and per-target capability evidence.

Example:

```json
[
  {
    "id": "target-192-168-1-42",
    "address": "192.168.1.42",
    "display_name": "Office Printer",
    "interfaces": [
      {
        "id": "generic_http",
        "base_url": "http://192.168.1.42",
        "configured": true,
        "probe_evidence": "approved management metadata detected"
      }
    ],
    "capabilities": [
      {
        "id": "status",
        "status": "available",
        "source_interface": "generic_http",
        "evidence": "management metadata exposes status"
      },
      {
        "id": "containers",
        "status": "indeterminate",
        "evidence": "container interface was not verified"
      }
    ],
    "enrolled_at": "2026-12-15T21:01:00Z"
  }
]
```

## Errors

Errors are JSON with `message`, `operation_id` or `candidate_id` when relevant,
and a safe retry recommendation. Errors must not falsely imply managed
membership or available capabilities.
