# Phase 0: Research

## Decision: Configured-Subnet Concurrent Discovery

**Decision**: Discovery uses the operator-configured private IPv4 subnet and
scans only addresses that belong to that subnet. It performs bounded concurrent
TCP reachability probes and then asks the interface adapter registry whether
each reachable target exposes an eligible management endpoint.

**Rationale**:
- It directly implements the local-network boundary.
- Bounded concurrency makes normal /24 discovery practical within 60 seconds.
- It requires no third-party discovery package.
- Out-of-scope addresses, wildcard scopes, and public addresses are rejected.

**Alternatives considered**:
- mDNS-only discovery: rejected because it depends on targets advertising
  mDNS and would not provide a reliable eligible-set percentage.
- Unbounded route-table scanning: rejected because it violates scope.
- UDP/SNMP auto-detection: rejected for the initial slice because it adds
  protocols, dependencies, credentials, and device assumptions not required by
  the approved spec.

## Decision: HTTP/HTTPS Interface Adapter Registry

**Decision**: Initial supported interfaces are named `local_manager_http` and
`generic_http`. Detection succeeds only from a bounded local probe that returns
an approved response signature or documented management metadata. No installed
software or open port alone grants enrollment or capabilities.

**Rationale**:
- Standard-library HTTP/TLS support can detect and validate agentless endpoints.
- The registry allows additional interfaces to be added without changing
  discovery or membership code.
- Capability records remain evidence-based: `detected`, `unavailable`, or
  `indeterminate` is never converted into `available`.

**Alternatives considered**:
- Assume every target supports all operations: rejected by FRD-002-BR-002.
- Start with SSH/SNMP: rejected because those protocols need credential and
  secret handling not established by this feature.
- Detection based on open ports only: rejected because an open management port
  does not prove an approved, configured interface.

## Decision: JSON Membership Store With Atomic Rewrites

**Decision**: Persist managed membership as a small JSON document using complete
encoded writes followed by atomic replacement. Store stable target identity,
display identity, enrollment result, interface evidence, and capability status.

**Rationale**:
- The repository has no database or persistence convention.
- Atomic replacement prevents partially written membership.
- Stable identity is checked before duplicate enrollment.

**Alternatives considered**:
- SQLite: rejected for the initial small set because it introduces schema and
  migration cost not justified by the spec.
- In-memory membership only: rejected because managed membership should survive
  controller restarts.

## Decision: Operation Polling and Explicit State Machines

**Decision**: Discovery and enrollment return operation IDs and explicit
`starting`, `in_progress`, `complete`, `no_results`, `partial`, `failed`,
`pending`, `succeeded`, or `failed` states. The UI polls the same server
contract and never derives success from discovery candidates.

**Rationale**:
- Polling is simpler than a persistent push connection.
- Explicit terminal states satisfy no-results, partial-results, retry, and
  failure requirements.

**Alternatives considered**:
- WebSockets/SSE: rejected as an initial dependency-free complexity increase
  when short polling is sufficient.
- Rendering candidates as enrolled: rejected because it violates
  FRD-002-BR-001.

## Resolved Clarifications

| Unknown | Resolution |
|---------|------------|
| Discovery protocol | Bounded concurrent TCP reachability plus approved HTTP/HTTPS interface probing |
| Supported interface types | `local_manager_http` and `generic_http` in the initial adapter registry |
| Capability source | Evidence returned by interface probes, with unknowns recorded unavailable or indeterminate |
| Network scope | One configured private IPv4 CIDR; IPv6 deferred |
| Storage | Small atomic JSON document |
| Remote access | No implementation; tunnel owned by FRD-007 |
| Authorization | Deferred to the existing one-operator model |
