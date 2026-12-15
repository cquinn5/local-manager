# Quickstart

## Prerequisites

- Python 3.11 or later on a Linux Local Manager node
- A private IPv4 or IPv6 address that the node will use for local-network access
- A standard web browser on the same local network
- No third-party application package or database

## Start the Console

Set the node's private interface address explicitly:

```bash
LM_BIND_HOST=192.168.1.25 LM_BIND_PORT=8080 python3 -m local_manager.console.app
```

The application must reject wildcard addresses and public addresses. If no
private address is configured and automatic detection cannot identify one, startup
must fail with an actionable configuration error.

## Verify Process Health

```bash
curl --fail --noproxy '*' http://192.168.1.25:8080/healthz
```

Expected result:

```json
{"status":"ok"}
```

## Verify the Read-Only Contract

```bash
curl --fail --noproxy '*' http://192.168.1.25:8080/api/v1/console
```

Expected result:

- `devices` is present
- `workflows` is present
- No device is represented as `[]`, not as a fabricated unavailable device
- Every device with valid available status has a valid collection timestamp

## Browser Validation

1. Open `http://192.168.1.25:8080/` from a browser on the local network.
2. Confirm the page loads and identifies Local Manager orientation and workflow
   navigation.
3. Validate with an empty device snapshot and confirm an explicit no-device
   state.
4. Validate with a status timestamp collected within 10 seconds and confirm the
   status is labeled current.
5. Validate with a timestamp older than 10 seconds and confirm the status is
   labeled stale.
6. Validate with missing collection status or an invalid timestamp and confirm
   the status is labeled unavailable.
7. Confirm an unavailable workflow is clearly identified and not presented as
   a broken or successful destination.

## Automated Validation

Run from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

The test suite should cover private-interface binding, HTTP routes, read-only
snapshot responses, exact 10-second freshness behavior, missing/invalid
timestamp handling, no-device handling, and adapter failure handling.

## Network Boundary Validation

- Confirm browser access succeeds from a second device on the configured private
  network.
- Confirm there is no NAT, firewall rule, or reverse proxy route publishing the
  configured Local Manager listener on the public internet.
- If remote access is configured, verify it reaches the console only through
  the user-configured secure tunnel owned by FRD-007.
- Direct public-internet access must fail.
