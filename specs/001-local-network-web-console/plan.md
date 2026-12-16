# Implementation Plan: Local Network Web Console

**Branch**: `001-local-network-web-console` | **Date**: 2026-12-15 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-local-network-web-console/spec.md`

## Summary

Implement a lightweight browser console as part of one Local Manager
controller. A dependency-free Python HTTP application will serve a static
HTML/CSS/vanilla JavaScript console and a read-only JSON contract for managed
targets and workflow availability. Targets do not need Local Manager installed;
the snapshot reports capabilities supplied by adjacent features. The UI will
distinguish no-device, current, stale, and unavailable states, and the server
will bind only to an explicitly selected private-network interface.

Adjacent monitoring, discovery, container, deployment, and tunnel features
remain outside this implementation. The console consumes adapters for the
monitoring status contract and workflow availability rather than owning those
capabilities.

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: Python 3.11+ for the node HTTP application; HTML5,
CSS, and modern vanilla JavaScript for the browser UI

**Primary Dependencies**: Python standard library only for the initial
implementation; no application framework or third-party package required

**Storage**: N/A; this console is read-only and consumes status and workflow
state supplied by Local Manager feature adapters

**Testing**: Python `unittest` for HTTP, adapter, freshness, and network-binding
behavior; standard-browser end-to-end validation for console states

**Target Platform**: Linux controller on an operator's private IPv4 or IPv6 network

**Project Type**: Lightweight web application within the Local Manager controller

**Performance Goals**: Console page and read-only snapshot should become
available on a healthy local-network connection within the normal browser
first-load window; status aging is classified at a strict 10-second threshold

**Constraints**: No dedicated server or public-internet listener; bind to a
single private interface address supplied or selected by Local Manager; no
database, secret, or external network service dependency

**Scale/Scope**: One operator, one controller, and a small managed-target set;
no roles, authorization model, or multi-user state

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Pre-Research Gates

| Gate | Result | Evidence / action |
|------|--------|-------------------|
| Specification precedes implementation | PASS | Approved draft spec and FRD traceability are present |
| Test-first delivery | PASS | Phase 1 contracts and quickstart define executable acceptance coverage before implementation |
| Small, reviewable scope | PASS | One static console, one read-only snapshot endpoint, and private-interface binding |
| Verification and observability | PASS | HTTP and browser checks plus exposed diagnostics for invalid or unavailable status |
| Reusable structure | PASS | Separate UI, snapshot adapter, and freshness evaluator boundaries |
| Dependency justification | PASS | Python standard library avoids a dependency not required by the specification |

No constitution violations are expected. Public exposure is prevented by
binding design, but network configuration outside the process must be verified
before release.

## Project Structure

### Documentation (this feature)

```text
specs/001-local-network-web-console/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)
```text
src/
└── local_manager/
    ├── console/
    │   ├── app.py              # HTTP entry point and private-interface binding
    │   ├── snapshot.py         # Read-only snapshot adapter
    │   └── freshness.py        # Current/stale/unavailable classification
    └── web/
        ├── index.html
        ├── styles.css
        └── console.js

tests/
└── local_manager/
    └── console/
        ├── test_app.py
        ├── test_snapshot.py
        └── test_freshness.py
```

**Structure Decision**: Use one lightweight application package with server,
snapshot, freshness, and static browser modules. There is no persistence or
separate frontend build. This matches the repository's absence of an existing
application stack and keeps the console and controller entry point in one
deployable process; managed targets do not require a separate Local Manager
installation.

## Complexity Tracking

No constitution violations or complexity exceptions are required. The selected
design uses one standard-library node process, one read-only snapshot contract,
and static browser assets.

## Post-Design Constitution Re-check

| Principle | Result | Post-Design Evidence |
|-----------|--------|----------------------|
| Specification before implementation | PASS | The plan preserves FR-001 through FR-010 and FRD/PRD traceability, including the controller and optional target-installation model |
| Test-first delivery | PASS | The quickstart and contract define executable tests and acceptance states |
| Small, reviewable changes | PASS | Scope is limited to console shell, snapshot adapter, and private binding |
| Verification and observability | PASS | HTTP health, contract tests, browser states, and exposure validation are defined |
| Reusable, maintainable structure | PASS | Server, snapshot, freshness, and static UI modules are separated |

No unresolved design clarification remains for the console slice. The status,
device, and per-target capability sources are deferred to their owning adjacent
contracts, and the secure tunnel remains owned by FRD-007.
