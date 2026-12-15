# Console HTTP Contract

## `GET /`

Returns the Local Manager console document.

- Success: `200 text/html`
- The document loads orientation, workflow navigation, and device status.

## `GET /api/v1/console`

Returns the read-only console snapshot.

Example:

```json
{
  "generated_at": "2026-12-15T22:41:02Z",
  "devices": [
    {
      "id": "node-east",
      "display_name": "East Node",
      "status_observation": {
        "availability": "available",
        "collected_at": "2026-12-15T22:40:57Z"
      }
    }
  ],
  "workflows": [
    {"id": "devices", "label": "Devices", "href": "/devices", "available": true},
    {"id": "monitoring", "label": "Monitoring", "href": "/monitoring", "available": true},
    {"id": "containers", "label": "Containers", "href": "/containers", "available": false},
    {"id": "deployments", "label": "Deployments", "href": "/deployments", "available": false}
  ]
}
```

### Response Rules

- `devices` is always present. An empty array means no managed device.
- `workflows` is always present.
- `status_observation` may be null.
- `collected_at` may be omitted or null. It is never parsed by the browser.
- Invalid timestamps are returned to the browser only as unavailable metadata;
  they are never labeled current or stale.
- This endpoint does not mutate device, workflow, container, deployment, or
  tunnel state.

### Errors

- `200` with a snapshot that reports no device or unavailable status is an
  explicit data state, not an HTTP error.
- `500 application/json` may report that a snapshot adapter failed.
- Adapter failures must not display fabricated current status or timestamps.

## `GET /healthz`

Returns a minimal local process health response:

```json
{"status":"ok"}
```

No public-network route or remote access behavior is created by this endpoint.
