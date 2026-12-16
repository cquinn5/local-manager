# Quickstart

## Prerequisites

- Python 3.11 or later on a Linux Local Manager node
- A private IPv4 address and CIDR configured for the node
- A standard web browser on the same local network
- A defined eligible test set for discovery
- No third-party application package or database

## Start the Node

Set the private interface and subnet explicitly:

```bash
LM_BIND_HOST=192.168.1.25 \
LM_DISCOVERY_CIDR=192.168.1.0/24 \
python3 -m local_manager.discovery.app
```

Startup must reject public addresses, wildcard addresses, mismatched CIDRs,
and a discovery scope broader than the configured private network.

## Automated Validation

Run from the repository root:

```bash
python3 -m unittest discover -s tests/local_manager/discovery -v
```

The suite must cover:

- Discovery starts once and rejects concurrent starts
- Candidates appear without becoming managed
- No-results, partial, and failed discovery states
- 90% eligible-device presentation within 60 seconds in the integration fixture
- Supported HTTP/HTTPS interface evidence and no unsupported capability claims
- Pending, succeeded, and failed enrollment states
- Duplicate enrollment prevention
- Candidate disappearance and no false membership
- Private-CIDR rejection and no public or wildcard listener

Test-first: observe the focused suite fail before adding production code.

## API Smoke Validation

```bash
curl --fail --noproxy '*' -X POST \
  -H 'Content-Type: application/json' \
  http://192.168.1.25:8080/api/v1/discovery

curl --fail --noproxy '*' \
  http://192.168.1.25:8080/api/v1/discovery/disc-001
```

Enroll only after identifying an eligible candidate:

```bash
curl --fail --noproxy '*' -X POST \
  -H 'Content-Type: application/json' \
  -d '{"candidate_id":"target-192-168-1-42"}' \
  http://192.168.1.25:8080/api/v1/enrollment
```

Verify:

```bash
curl --fail --noproxy '*' \
  http://192.168.1.25:8080/api/v1/devices
```

## Browser Validation

1. Open `http://192.168.1.25:8080/discovery`.
2. Start discovery and verify progress and the inability to start a duplicate.
3. Verify eligible candidates and already-enrolled targets are distinct.
4. Enroll an eligible target and verify pending, success, and managed-membership
   presentation.
5. Repeat with an unavailable target and verify failure does not add membership.
6. Verify targets without a supported interface are not enrollable.
7. Verify available and unavailable or indeterminate capabilities are distinct.
8. Verify no-results and retry actions are understandable.

## Network Boundary Validation

- Capture discovery and enrollment traffic while running the flow.
- Confirm every destination address is inside `LM_DISCOVERY_CIDR`.
- Confirm the HTTP listener is on the private interface and is not published
  through NAT, firewall, reverse proxy, or public DNS.
- Verify direct public access fails.
- If remote access is used, confirm it traverses only the explicitly configured
  secure tunnel owned by FRD-007 and creates no direct public route.
