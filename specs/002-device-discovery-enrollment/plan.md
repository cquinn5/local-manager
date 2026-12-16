# Implementation Plan: Device Discovery and Enrollment

**Branch**: `002-device-discovery-enrollment` | **Date**: 2026-12-15 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-device-discovery-enrollment/spec.md`

## Summary

Add discovery and explicit enrollment to the existing Local Manager node.
The implementation will use a dependency-free Python standard-library HTTP
service, bounded concurrent probes inside one explicitly configured private
network, and an interface-adapter registry that can recognize supported
management endpoints. A candidate is never added to managed membership until
enrollment succeeds. Managed membership and capability records persist locally;
the browser receives explicit discovery and enrollment states through JSON
contracts.

The initial implementation uses HTTP/HTTPS management interfaces and optional
Local Manager HTTP API presence. It does not assume that installation or network
reachability alone provides a capability.

## Technical Context

**Language/Version**: Python 3.11+; HTML5, CSS, and modern vanilla JavaScript

**Primary Dependencies**: Python standard library only

**Storage**: One small local JSON file for managed membership and capability
snapshots; discovery operations are in-memory

**Testing**: Python `unittest` for discovery, adapters, membership transitions,
HTTP contracts, private-network bounds, and browser workflow behavior

**Target Platform**: Linux Local Manager controller with an explicitly
configured private IPv4 network

**Project Type**: Local-network web application and node service

**Performance Goals**: Present at least 90% of a defined eligible test set
within 60 seconds under normal network conditions

**Constraints**: One private network scope, no wildcard or public listener,
bounded concurrent discovery, no direct public route, no duplicate enrollment,
and no capability claim without successful interface detection

**Scale/Scope**: One operator, one controller, one configured local subnet,
and a small managed-target set

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Pre-Research Gates

| Gate | Result | Evidence / action |
|------|--------|-------------------|
| Specification precedes implementation | PASS | Approved draft spec and FRD/PRD traceability are present |
| Test-first delivery | PASS | Define failing discovery, enrollment, and network-boundary tests before production code |
| Small, reviewable scope | PASS | Reuse the one-node standard-library HTTP application; no framework or database |
| Verification and observability | PASS | Contract tests, bounded-network tests, outcome diagnostics, and quickstart validation |
| Reusable structure | PASS | Discovery service, interface adapter registry, membership store, and HTTP/UI layers remain separate |
| Dependency justification | PASS | Standard library avoids an otherwise-unrequired dependency |

No constitution exception is required. The plan must not add public listeners,
remote routing, or capability assumptions.

## Project Structure

### Documentation (this feature)

```text
specs/002-device-discovery-enrollment/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── discovery-enrollment-api.md
└── tasks.md                 # Created later by /speckit-tasks
```

### Source Code (repository root)

```text
src/local_manager/
├── discovery/
│   ├── app.py              # Discovery and enrollment HTTP entry point
│   ├── service.py          # Operation lifecycle and enrollment transitions
│   ├── scanner.py          # Bounded private-subnet candidate discovery
│   ├── membership.py       # Managed-device persistence and deduplication
│   └── interfaces.py       # Supported HTTP/HTTPS capability adapters
└── web/
    ├── discovery.html
    ├── discovery.css
    └── discovery.js

tests/local_manager/
└── discovery/
    ├── test_service.py
    ├── test_scanner.py
    ├── test_membership.py
    ├── test_interfaces.py
    └── test_app.py
```

**Structure Decision**: Extend the existing Local Manager Python application
pattern with focused discovery, interface, membership, HTTP, and browser
modules. No separate frontend process or framework is justified.

## Complexity Tracking

No constitution violations or complexity exceptions are required.

## Post-Design Constitution Re-check

| Principle | Result | Post-Design Evidence |
|-----------|--------|----------------------|
| Specification before implementation | PASS | The plan preserves FR-001 through FR-013 and FRD/PRD traceability |
| Test-first delivery | PASS | Contract, unit, integration, and quickstart validation precede implementation |
| Small, reviewable scope | PASS | Initial scope is discovery, interface detection, enrollment, persistence, and UI states |
| Verification and observability | PASS | Operation states, explicit diagnostics, membership checks, and network-boundary tests |
| Reusable structure | PASS | Scanner, adapters, service, store, HTTP, and browser remain replaceable and isolated |

No unresolved design clarification remains. Discovery protocols and capability
interfaces are implementation choices resolved in `research.md`; the secure
tunnel remains outside this feature and no direct public route is implemented.
