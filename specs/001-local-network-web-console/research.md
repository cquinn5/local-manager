# Phase 0: Research

## Decision: Python Standard Library Plus Static Browser Assets

**Decision**: Implement the node console with Python 3.11+ using
`http.server`, standard JSON handling, and static HTML/CSS/vanilla JavaScript.

**Rationale**:
- The repository has no application source, framework, package manifest, or
  established runtime convention.
- The feature needs only read-only HTTP delivery and browser rendering.
- Python standard-library dependencies avoid introducing a framework solely
  to serve the initial console.
- The implementation can run alongside Local Manager services on an existing
  Linux node.

**Alternatives considered**:
- A third-party web framework: rejected for the initial scope because it adds
  dependencies and deployment complexity that the spec does not require.
- A compiled static artifact: rejected as the primary implementation because
  it would not provide the small read-only adapter and private-network HTTP
  entry point needed by the node.
- A separate frontend and backend: rejected because it would create two
  processes for a small console shell and would not reduce the implementation
  boundary.

## Decision: Read-Only Snapshot Contract

**Decision**: The browser obtains a `GET /api/v1/console` snapshot containing
the devices, status observations, and workflow destinations. The endpoint is
read-only and does not execute adjacent-feature actions.

**Rationale**:
- The FRD excludes discovery, monitoring collection, lifecycle actions,
  deployment execution, and tunnel configuration from this feature.
- One snapshot contract keeps the browser independent of adjacent feature
  implementations.
- The adapter can produce test fixtures until FRD-002 and FRD-003 contracts
  exist.

**Alternatives considered**:
- Direct browser access to multiple adjacent APIs: rejected because it exposes
  implementation coupling and complicates consistent empty/unavailable states.
- Server-rendered HTML only: rejected because it would make browser state
  updates and contract testing less direct.

## Decision: Private Interface Binding

**Decision**: Bind the HTTP process to exactly one configured private IPv4 or
IPv6 interface address. Startup rejects wildcard addresses and public addresses.
The operator or node installer supplies the address if automatic private-interface
detection is ambiguous.

**Rationale**:
- Binding to `0.0.0.0` or `::` creates a broader listener than the feature
  requires.
- A LAN interface address supports browser access without implying a direct
  public-internet route.
- Direct public exposure also depends on router/firewall configuration outside
  the process, so release verification must review network configuration.

**Alternatives considered**:
- Loopback-only binding: rejected because it cannot satisfy local-network browser
  access.
- Unrestricted wildcard binding: rejected because it conflicts with the
  private-network boundary.
- Implementing a tunnel: rejected because FRD-007 owns tunnel routing.

## Decision: Freshness Evaluation

**Decision**: Compare a valid `collected_at` RFC3339 timestamp with a server clock.
Status is current at an elapsed age of 10 seconds or less and stale above 10
seconds. Missing timestamps, invalid timestamps, or unavailable collection make
the status unavailable.

**Rationale**:
- This implements FR-005 and FR-006 precisely.
- Using collection age rather than presentation color prevents stale data from
  being labeled current.
- The UI repeats the classifier state instead of inferring freshness from
  presentation color or text.

**Alternatives considered**:
- Client-side age calculation: rejected because it depends on browser clock
  consistency and makes contract behavior harder to test.
- Older or fuzzy thresholds: rejected because FR-005 defines the 10-second
  boundary.

## Resolved Clarifications

| Unknown | Resolution |
|---------|------------|
| Framework | Python 3.11+ standard library |
| Storage | None; read-only in-memory/adapted snapshot |
| Status source | Monitoring adapter contract, because collection belongs to FRD-003 |
| Device source | Discovery/enrollment adapter contract, because membership belongs to FRD-002 |
| Workflow destinations | Availability data supplied to the console snapshot adapter |
| Remote access | No implementation; secure tunnel is the FRD-007 handoff |
| Authorization | Deferred; initial release supports one operator |
