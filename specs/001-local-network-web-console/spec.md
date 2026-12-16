# Feature Specification: Local Network Web Console

**Feature Branch**: `001-local-network-web-console`

**Created**: 2026-12-14

**Status**: Draft

**Input**: Use FRD-001 and PRD-001 to specify the implementation of this feature.

**Parent PRD**: [PRD-001](../../docs/prd-001.md)

**Parent FRD**: [FRD-001](../../docs/frds/FRD-001.md)

**FRD revision reviewed**: 0.2.0

**FRD requirement IDs**: FRD-001-R-001, FRD-001-R-002, FRD-001-R-003, FRD-001-R-004, FRD-001-R-005

**Applicable policy IDs**: PRD-001-BR-001, PRD-001-BR-002, PRD-001-BR-005, PRD-001-BR-006, PRD-001-C-001, PRD-001-C-002, PRD-001-C-003, PRD-001-C-004, PRD-001-C-008, FRD-001-BR-001, FRD-001-C-001

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Open the Local Manager Console (Priority: P1)

An operator on the local network opens Local Manager in a standard web browser
and reaches a usable console page. The page establishes that the console is
available and provides a clear starting point for operator workflows.

**Why this priority**: Browser access is the foundation for every other Local
Manager workflow and is required by FRD-001-R-001.

**Independent Test**: From a browser on the local network, open the console and
confirm that a usable page appears without a dedicated server or a separate
tool.

**Acceptance Scenarios**:

1. **Given** the Local Manager node is running on the local network,
   **When** an operator opens the console address in a standard web browser,
   **Then** the operator sees a usable Local Manager console page.
2. **Given** the operator is using a standard browser on the local network,
   **When** the console page loads,
   **Then** the page presents Local Manager orientation and workflow navigation
   without requiring command-line access.

**Traceability**: FRD-001-R-001, PRD-001-C-002, PRD-001-C-004.

---

### User Story 2 - Understand Status and Available Workflows (Priority: P1)

An operator opens the console and can identify which workflows are available,
whether managed devices are present, and the status of each displayed device.
The console gives a coherent overview without making adjacent features own the
console shell.

**Why this priority**: A single clear control plane is the primary user value
of the console and is required by FRD-001-R-002.

**Independent Test**: With one or more managed devices available, open the
console and verify that navigation identifies device, monitoring, container,
and deployment workflows and that each device has a visible status.

**Acceptance Scenarios**:

1. **Given** managed devices are available,
   **When** the operator views the console,
   **Then** the console presents a coherent overview of available workflows and
   managed-device status.
2. **Given** no managed device is available,
   **When** the operator views the console,
   **Then** the console clearly shows an empty state and does not imply that a
   device or status is available.
3. **Given** the operator selects a workflow from the console,
   **When** the workflow is available,
   **Then** the operator is navigated to that workflow without using a separate
   tool.
4. **Given** an enrolled target does not have Local Manager installed,
   **When** the operator views the console,
   **Then** the target remains visible and only workflows reported as available
   by adjacent features are presented as available.

**Traceability**: FRD-001-R-002, FRD-001-R-005, PRD-001-G-001,
PRD-001-BR-006, PRD-001-C-008.

---

### User Story 3 - Identify Status Freshness (Priority: P1)

An operator can see when a managed device's latest status was collected and
whether that status is current, stale, or unavailable. The console never
present stale or unavailable data as current.

**Why this priority**: Freshness is essential for trustworthy operational
decisions and is required by FRD-001-R-003 and PRD-001-BR-005.

**Independent Test**: Review the console with current, stale, unavailable, and
no-device states and verify that each state has a distinct, understandable
presentation.

**Acceptance Scenarios**:

1. **Given** a managed device has status collected within the current-status
   window,
   **When** the operator views the device,
   **Then** the console shows the latest collection time and labels the status
   as current.
2. **Given** a managed device's latest status was collected more than the
   current-status window ago,
   **When** the operator views the device,
   **Then** the console shows the latest collection time and labels the status
   as stale.
3. **Given** status data is unavailable for a managed device,
   **When** the operator views the device,
   **Then** the console shows an unavailable state and does not display a
   current-status label or timestamp as if data were available.
4. **Given** no managed device is available,
   **When** the operator views the console,
   **Then** the console shows a no-device state rather than a stale or
   unavailable device status.

**Traceability**: FRD-001-R-003, PRD-001-BR-005, FRD-001-BR-001.

---

### User Story 4 - Preserve the Private Network Boundary (Priority: P1)

An operator accesses the console from the local network, while remote access
is possible only through an explicit secure-tunnel path. The console does not
create a direct public-internet route.

**Why this priority**: The private boundary is a P0 product policy and is
required by FRD-001-R-004.

**Independent Test**: Verify local-network browser access and confirm that
network exposure checks find no direct public-internet route; any remote
access succeeds only through the configured secure-tunnel path.

**Acceptance Scenarios**:

1. **Given** the operator is on the local network,
   **When** the operator opens the console,
   **Then** the console is reachable through a standard browser.
2. **Given** the console is exposed to the public internet,
   **When** network exposure is verified,
   **Then** the verification fails because direct public-internet exposure is
   prohibited.
3. **Given** a user-configured secure tunnel is available,
   **When** the operator accesses the console through that tunnel,
   **Then** the operator reaches the console without a direct public-internet
   route.

**Traceability**: FRD-001-R-004, PRD-001-BR-001, PRD-001-BR-002,
PRD-001-C-001, FRD-001-C-001.

---

### Edge Cases

- What happens when the console is reached but no managed device is available?
  The console presents an explicit no-device state and workflow navigation
  remains usable.
- What happens when status collection has stopped? The console presents the
  latest known collection time and labels the status stale.
- What happens when status data has no valid collection timestamp? The console
  presents an unavailable state and does not infer freshness.
- What happens when a workflow is not yet available? The console identifies it
  as unavailable rather than presenting a broken or misleading destination.
- What happens when the console is accessed through a direct public-internet
  route? That route is prohibited and must fail network exposure verification.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The console MUST be reachable from a standard web browser on the
  operator's local network. **Traceability**: FRD-001-R-001,
  PRD-001-C-002.
- **FR-002**: The console MUST present a coherent shell with Local Manager
  orientation and navigation to available device, monitoring, container, and
  deployment workflows, reflecting the capabilities reported for managed
  targets. **Traceability**: FRD-001-R-002, FRD-001-R-005, PRD-001-C-008.
- **FR-003**: The console MUST distinguish an empty managed-device set from a
  device whose status is unavailable. **Traceability**: FRD-001-R-002,
  FRD-001-D-003.
- **FR-004**: For each managed device with status data, the console MUST show
  the latest status collection time. **Traceability**: FRD-001-R-003,
  PRD-001-BR-005.
- **FR-005**: The console MUST label a managed device's status as current when
  its latest collection occurred within 10 seconds, and stale when it occurred
  more than 10 seconds ago. **Traceability**: FRD-001-R-003,
  PRD-001-BR-005, FRD-001-BR-001.
- **FR-006**: The console MUST present an unavailable state when status data
  exists without a valid collection timestamp or when status collection is
  unavailable. **Traceability**: FRD-001-R-003, FRD-001-BR-001.
- **FR-007**: The console MUST NOT label stale or unavailable status as current.
  **Traceability**: FRD-001-R-003, FRD-001-BR-001.
- **FR-008**: The console MUST remain accessible only on the local network or
  through an explicit user-configured secure-tunnel path. **Traceability**:
  FRD-001-R-004, PRD-001-BR-001, PRD-001-BR-002, PRD-001-C-001,
  FRD-001-C-001.
- **FR-009**: The console MUST NOT create a direct public-internet exposure
  path. **Traceability**: FRD-001-R-004, PRD-001-BR-001, PRD-001-C-001.
- **FR-010**: The console MUST run as part of one Local Manager controller
  without requiring a dedicated server or requiring Local Manager installation
  on each managed target. **Traceability**: FRD-001-R-005, PRD-001-BR-006,
  PRD-001-C-003, PRD-001-C-004.

### Key Entities *(include if feature involves data)*

- **Managed Device**: A device known to Local Manager, with a display identity
  and an optional latest status observation.
- **Status Observation**: The latest collected status for a managed device,
  including a collection timestamp and availability semantics.
- **Workflow Destination**: A console navigation target for a device,
  monitoring, container, or deployment workflow, including whether it is
  available.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 95% of test attempts from a browser on the local network
  reach a usable console page on the first attempt. **Traceability**:
  FRD-001-R-001, PRD-001-C-002.
- **SC-002**: In end-to-end review, 100% of available workflows and managed
  devices are clearly identifiable from the console without a separate tool.
  **Traceability**: FRD-001-R-002.
- **SC-003**: In current, stale, unavailable, and no-device test states, 100%
  of displayed states are distinct and never imply that stale or unavailable
  data is current. **Traceability**: FRD-001-R-003, PRD-001-BR-005,
  FRD-001-BR-001.
- **SC-004**: In network exposure verification, 100% of tested direct
  public-internet routes are blocked and remote access succeeds only through
  the configured secure-tunnel path. **Traceability**: FRD-001-R-004,
  PRD-001-BR-001, PRD-001-BR-002, PRD-001-C-001.
- **SC-005**: The console can be operated as part of one Local Manager
  controller on a representative existing network device without requiring a
  dedicated server or Local Manager installation on each managed target.
  **Traceability**: PRD-001-BR-006, PRD-001-C-003, PRD-001-C-004.

## Assumptions

- The initial release supports a single operator; roles and multi-user
  authorization are outside this feature.
- A status observation contract with collection timestamps and availability
  semantics is provided by the monitoring feature.
- A 10-second current-status window is used to align with the product target
  for maximum displayed status age.
- The secure-tunnel provider and tunnel termination details are owned by the
  secure-tunnel feature; this console preserves the local-network-only boundary
  and hands off remote access to that feature.
- The console runs on one Local Manager controller. Managed targets do not
  require Local Manager installed; adjacent features report which capabilities
  are available through each target's supported, configured interfaces or
  optional Local Manager installation.
- Adjacent workflows may be unavailable during initial release; the console
  must identify unavailable destinations rather than creating their behavior.

