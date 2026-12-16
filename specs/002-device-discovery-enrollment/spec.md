# Feature Specification: Device Discovery and Enrollment

**Feature Branch**: `002-device-discovery-enrollment`

**Created**: 2026-12-15

**Status**: Draft

**Input**: Use FRD-002 and create a spec.

**Parent PRD**: [PRD-001](../../docs/prd-001.md)

**Parent FRD**: [FRD-002](../../docs/frds/FRD-002.md)

**FRD revision reviewed**: 0.2.0

**FRD requirement IDs**: FRD-002-R-001, FRD-002-R-002, FRD-002-R-003, FRD-002-R-004, FRD-002-R-005, FRD-002-R-006

**Applicable policy IDs**: PRD-001-BR-001, PRD-001-BR-002, PRD-001-BR-003, PRD-001-BR-006, PRD-001-C-003, PRD-001-C-007, PRD-001-C-008, FRD-002-BR-001, FRD-002-BR-002, FRD-002-C-001

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start Local Device Discovery (Priority: P1)

An operator starts discovery from the Local Manager console to find eligible
devices on the operator's local network. The operator can observe when discovery
is starting, in progress, complete, or unsuccessful.

**Why this priority**: Discovery is the entry point for establishing managed
device membership and is required by FRD-002-R-001.

**Independent Test**: Start discovery in a controlled local-network test
environment and verify that eligible candidates appear and that progress and
completion states are understandable.

**Acceptance Scenarios**:

1. **Given** the operator is viewing the discovery workflow on the local
   network, **When** the operator starts discovery, **Then** the workflow shows
   that discovery is active and prevents a second discovery run from starting
   concurrently.
2. **Given** discovery is active, **When** eligible devices are found,
   **Then** the candidates become visible as discovery progresses.
3. **Given** discovery completes under normal local-network conditions,
   **When** the operator reviews the result, **Then** at least 90% of eligible
   test devices are presented within 60 seconds of discovery starting.
4. **Given** discovery finds no eligible devices, **When** discovery completes,
   **Then** the operator sees an explicit no-results state rather than an
   unexplained empty list.
5. **Given** discovery cannot complete due to an available network or discovery
   error, **When** the operator reviews the outcome, **Then** the workflow
   identifies the failure and offers a clear retry action.

**Traceability**: FRD-002-R-001, FRD-002-R-002, FRD-002-C-001,
PRD-001-M-003, FRD-002-D-002.

---

### User Story 2 - Review and Enroll a Candidate (Priority: P1)

The operator reviews discovered devices, identifies which are already managed,
and explicitly chooses an eligible candidate to enroll. The operator sees a
clear success or failure outcome and whether the candidate is now in managed
membership.

**Why this priority**: Explicit enrollment creates the managed-device
membership required by monitoring and multi-device workflows and is required
by FRD-002-R-003 and FRD-002-R-004.

**Independent Test**: Discover an eligible device, enroll it, and verify that
it changes from a candidate to managed membership with a visible outcome.

**Acceptance Scenarios**:

1. **Given** a discovered candidate is eligible and not already enrolled,
   **When** the operator enrolls it, **Then** the device becomes an enrolled
   member of the managed set after enrollment succeeds.
2. **Given** a discovered device is already enrolled, **When** the operator
   reviews discovery results, **Then** the device is visibly labeled as
   enrolled and the workflow does not offer duplicate enrollment.
3. **Given** an enrollment attempt succeeds, **When** the result is displayed,
   **Then** the operator sees a success outcome and can identify the enrolled
   device in managed membership.
4. **Given** an enrollment attempt fails, **When** the result is displayed,
   **Then** the operator sees a clear failure outcome and the device is not
   falsely shown as enrolled.
5. **Given** the operator starts enrollment for a candidate, **When** the
   action is in progress, **Then** the candidate's state remains pending and
   does not imply that enrollment has already succeeded.

**Traceability**: FRD-002-R-003, FRD-002-R-004, FRD-002-BR-001,
FRD-002-D-001.

---

### User Story 3 - Enroll Devices by Available Capabilities (Priority: P1)

The operator can enroll a target that does not have Local Manager installed
when it exposes at least one supported, configured management interface. The
workflow identifies the target's available capabilities and does not present
unsupported operations as available.

**Why this priority**: Capability-based enrollment delivers agentless
management and prevents false claims of device support, as required by
FRD-002-R-006 and PRD-001-BR-006.

**Independent Test**: Enroll target devices with and without Local Manager,
including differing supported interfaces, and compare the available capability
labels for each target.

**Acceptance Scenarios**:

1. **Given** a target has no Local Manager installation but exposes one
   supported, configured management interface, **When** the operator enrolls
   the target, **Then** enrollment succeeds and records the available
   capabilities detected through that interface.
2. **Given** a target exposes more than one supported management interface,
   **When** the operator reviews the target, **Then** all available capabilities
   are identified without implying that unsupported capabilities exist.
3. **Given** a target exposes no supported, configured management interface,
   **When** the operator considers enrollment, **Then** the target is not
   enrolled and the workflow explains that no supported capability is available.
4. **Given** a target has Local Manager installed, **When** enrollment is
   reviewed, **Then** capabilities are listed according to the supported
   interfaces actually available rather than assumed solely from the
   installation.

**Traceability**: FRD-002-R-006, PRD-001-BR-006, PRD-001-C-003,
PRD-001-C-008, FRD-002-BR-002, FRD-002-D-004.

---

### User Story 4 - Preserve the Local-Network Boundary (Priority: P1)

The operator performs discovery and enrollment only within the configured
local-network scope. Discovery and enrollment do not create public-internet
access or send traffic outside the local-network boundary except through an
explicit secure-tunnel path authorized by product policy.

**Why this priority**: Network isolation is a P0 product security and privacy
constraint and is required by FRD-002-R-005.

**Independent Test**: Run discovery and enrollment while monitoring network
scope and exposure, then confirm all traffic stays local except an explicitly
configured tunnel path.

**Acceptance Scenarios**:

1. **Given** discovery is started, **When** candidates are sought,
   **Then** discovery is restricted to the operator's local network.
2. **Given** enrollment is initiated for a local target,
   **When** enrollment traffic is observed, **Then** the traffic remains within
   the local-network boundary.
3. **Given** no secure tunnel is configured or authorized,
   **When** the operator attempts remote access for discovery or enrollment,
   **Then** the workflow does not route the operation outside the local network.
4. **Given** an explicit secure tunnel is configured and authorized,
   **When** an operator uses it for permitted remote access,
   **Then** discovery and enrollment remain consistent with the tunnel policy
   and do not create a direct public-internet route.

**Traceability**: FRD-002-R-005, PRD-001-BR-001, PRD-001-BR-002,
PRD-001-BR-003, PRD-001-C-007, FRD-002-D-003.

---

### Edge Cases

- When discovery is interrupted or a candidate becomes unavailable, the
  operator sees partial or failure status without treating unavailable devices
  as enrolled.
- When a candidate disappears after discovery, enrollment reports that the
  target was unavailable and leaves managed membership unchanged.
- When an enrollment succeeds but the capability check is incomplete, the
  workflow records the enrollment and clearly labels each undetected capability
  as unavailable rather than guessing.
- When discovery is retried, candidates and enrolled devices remain correctly
  distinguished and duplicate enrollment remains prevented.
- When discovery includes a device outside the configured local-network scope,
  that device is excluded and the network-boundary rule is not relaxed.
- When a target has Local Manager installed but exposes no supported configured
  interface, enrollment does not occur solely because the software is present.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow an operator to start discovery of eligible
  devices within the operator's configured local network.
  **Traceability**: FRD-002-R-001, PRD-001-BR-003.
- **FR-002**: The system MUST present discovery progress and an explicit
  completion, no-results, partial-results, or failure state.
  **Traceability**: FRD-002-R-001, FRD-002-R-002, FRD-002-D-002.
- **FR-003**: The system MUST present eligible discovered devices as
  candidates without representing them as managed until enrollment succeeds.
  **Traceability**: FRD-002-R-002, FRD-002-BR-001.
- **FR-004**: The system MUST show enough identifying information for the
  operator to distinguish candidates and already-enrolled devices.
  **Traceability**: FRD-002-R-002, FRD-002-R-004.
- **FR-005**: The system MUST require an explicit operator action to enroll an
  eligible discovered device.
  **Traceability**: FRD-002-R-003.
- **FR-006**: The system MUST add a device to managed membership only after
  enrollment succeeds and MUST present success or failure explicitly.
  **Traceability**: FRD-002-R-003, FRD-002-R-004.
- **FR-007**: The system MUST prevent duplicate enrollment of an
  already-managed device and clearly label it in discovery results.
  **Traceability**: FRD-002-R-004, FRD-002-BR-001.
- **FR-008**: The system MUST keep discovery and enrollment traffic within the
  configured local-network boundary unless an explicit, authorized
  secure-tunnel path applies.
  **Traceability**: FRD-002-R-005, PRD-001-BR-001, PRD-001-BR-002,
  PRD-001-BR-003, PRD-001-C-007.
- **FR-009**: The system MUST allow enrollment of a target without Local Manager
  when it exposes at least one supported, configured management interface.
  **Traceability**: FRD-002-R-006, PRD-001-BR-006, PRD-001-C-003.
- **FR-010**: The system MUST identify supported and unavailable capabilities
  for each enrolled target based on the interfaces or optional Local Manager
  installation that actually provide them.
  **Traceability**: FRD-002-R-006, PRD-001-C-008, FRD-002-BR-002.
- **FR-011**: The system MUST NOT offer enrollment or imply a capability for a
  target that exposes no supported, configured management interface.
  **Traceability**: FRD-002-R-006, FRD-002-BR-002.
- **FR-012**: Discovery MUST present at least 90% of eligible test devices
  within 60 seconds of discovery starting under normal local-network conditions.
  **Traceability**: FRD-002-R-001, FRD-002-R-002, FRD-002-C-001,
  PRD-001-M-003.
- **FR-013**: The system MUST provide an understandable retry action after
  discovery or enrollment failure.
  **Traceability**: FRD-002-D-002.

### Key Entities *(include if feature involves data)*

- **Discovery Operation**: One operator-requested attempt to find eligible
  devices, including start state, progress, completion or failure state, and
  the local-network scope in effect.
- **Discovered Candidate**: A local-network target identified by discovery,
  with identifying information and enrollment status.
- **Managed Device**: A successfully enrolled target and the source of truth
  for managed membership.
- **Supported Interface**: A target management interface that is both supported
  and configured, and from which one or more management capabilities can be
  made available.
- **Target Capability**: A specific management operation available through a
  supported, configured target interface or optional Local Manager installation.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In a normal local-network test environment, at least 90% of an
  agreed eligible-device test set is presented within 60 seconds after
  discovery starts.
  **Traceability**: FRD-002-AC-001, PRD-001-M-003.
- **SC-002**: In end-to-end operator testing, 100% of successful enrollment
  attempts change the candidate to an enrolled managed device and 100% of
  failed attempts leave it unenrolled.
  **Traceability**: FRD-002-AC-002.
- **SC-003**: 100% of discovery and local enrollment verification sessions
  confirm that traffic remains within the configured local network and that no
  direct public-internet exposure or route is created.
  **Traceability**: FRD-002-AC-003, PRD-001-M-007.
- **SC-004**: In capability testing, targets with and without Local Manager
  are enrolled only when a supported, configured interface is available, and
  100% of detected available and unavailable capabilities are presented
  accurately.
  **Traceability**: FRD-002-AC-004.
- **SC-005**: At least 95% of operators in usability testing can start
  discovery, distinguish candidates from managed devices, and complete one
  enrollment on their first attempt.
  **Traceability**: FRD-002-R-001, FRD-002-R-003, FRD-002-R-004.

## Assumptions

- The initial release is operated by a single operator from the local network.
- Eligible-device, supported-interface, and target-capability definitions are
  resolved through the feature's approval and test design rather than inferred
  from every device present on a network.
- A discovery candidate is not managed membership until enrollment succeeds.
- The exact discovery protocol and supported interface types are implementation
  choices; the specification requires them to remain local, supported,
  configured, and capability-aware.
- A secure tunnel may be used only when it is explicitly configured and
  authorized under product policy.
- Retry and no-results behavior follows the operator's understanding of the
  workflow rather than silently treating a failed operation as successful.

## Requirements Coverage

| FRD requirement / policy ID | Spec-local requirement / success criterion IDs | Coverage status |
|------------------------------|-----------------------------------------------|-----------------|
| FRD-002-R-001 | FR-001, FR-002, FR-012, SC-001, SC-005 | Covered |
| FRD-002-R-002 | FR-002, FR-003, FR-004, FR-012, SC-001 | Covered |
| FRD-002-R-003 | FR-005, FR-006, SC-002, SC-005 | Covered |
| FRD-002-R-004 | FR-004, FR-006, FR-007, SC-002, SC-005 | Covered |
| FRD-002-R-005 | FR-008, SC-003 | Covered |
| FRD-002-R-006 | FR-009, FR-010, FR-011, SC-004 | Covered |
| PRD-001-BR-001, PRD-001-BR-002, PRD-001-BR-003 | FR-008, SC-003 | Covered |
| PRD-001-C-003, PRD-001-C-007 | FR-008, FR-009, SC-003 | Covered |
| PRD-001-BR-006, PRD-001-C-008 | FR-009, FR-010, FR-011, SC-004 | Covered |
| FRD-002-BR-001, FRD-002-BR-002 | FR-003, FR-006, FR-007, FR-010, FR-011 | Covered |
| FRD-002-C-001 | FR-012, SC-001 | Covered |
