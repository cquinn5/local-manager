# Feature Specification: System Status and Resource Monitoring

**Feature Branch**: `003-system-status-resource-monitoring`

**Created**: 2026-12-15

**Status**: Draft

**Input**: Specify FRD 3: system status and resource monitoring.

**Parent PRD**: [PRD-001](../../docs/prd-001.md)

**Parent FRD**: [FRD-003](../../docs/frds/FRD-003.md)

**FRD revision reviewed**: 0.2.0

**FRD requirement IDs**: FRD-003-R-001, FRD-003-R-002, FRD-003-R-003, FRD-003-R-004, FRD-003-R-005, FRD-003-R-006

**Applicable policy IDs**: PRD-001-BR-001, PRD-001-BR-002, PRD-001-BR-005, PRD-001-BR-006, PRD-001-C-003, PRD-001-C-004, PRD-001-C-007, PRD-001-C-008, FRD-003-BR-001, FRD-003-C-001

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Review Managed-Device Health (Priority: P1)

An operator selects or reviews an enrolled device and sees its latest health
and status. The operator can distinguish healthy, degraded, offline, and
unknown status without the console implying that unavailable data is current.

**Why this priority**: Device health is the primary operational outcome and is
required by FRD-003-R-001.

**Independent Test**: Review representative devices in healthy, degraded,
offline, and unknown states and verify that each state is clear and linked to
its latest collection time.

**Acceptance Scenarios**:

1. **Given** an enrolled device provides a recent supported health
   observation, **When** the operator reviews the device, **Then** the console
   shows the latest health status and collection time.
2. **Given** a device reports itself as degraded, **When** the operator reviews
   the device, **Then** the console identifies it as degraded rather than
   healthy.
3. **Given** a device cannot be reached, **When** the operator reviews the
   device, **Then** the console identifies the status as unavailable or offline
   and does not present a stale status as current.
4. **Given** no supported health observation is available, **When** the
   operator reviews the device, **Then** the console labels health as
   unavailable and does not imply that an interface was checked successfully.

**Traceability**: FRD-003-R-001, FRD-003-R-004, FRD-003-BR-001,
PRD-001-BR-005.

---

### User Story 2 - Review Device Resource Information (Priority: P1)

An operator views CPU, memory, storage, and network resource information for a
managed device, including units and collection time. Unsupported, missing, or
inaccessible resource fields remain explicitly unavailable.

**Why this priority**: Resource visibility is a P0 monitoring capability and is
required by FRD-003-R-002.

**Independent Test**: Review a set of devices with differing supported
resource fields and verify that available values, units, timestamps, and
unavailable fields are presented correctly.

**Acceptance Scenarios**:

1. **Given** a supported device resource observation is available,
   **When** the operator reviews the resource, **Then** the console shows the
   latest value, its unit or percentage basis, and collection time.
2. **Given** CPU, memory, storage, or network data is unsupported or
   inaccessible, **When** the operator reviews the device, **Then** that field
   is shown as unavailable rather than as zero or complete.
3. **Given** resource fields have incompatible units or formats,
   **When** the console presents them, **Then** each value retains an
   understandable unit and no value is misleadingly combined across fields.
4. **Given** resource observations are from different collection times,
   **When** the operator reviews the device, **Then** each observation keeps
   its own collection time and freshness state.

**Traceability**: FRD-003-R-002, FRD-003-R-004, FRD-003-D-003,
PRD-001-C-008.

---

### User Story 3 - Review Managed-Workload Resource Usage (Priority: P1)

An operator can see supported resource usage for managed workloads associated
with an enrolled device. The operator can distinguish workloads and see which
resource observations are available.

**Why this priority**: Workload visibility helps operators understand the
impact of applications and is required by FRD-003-R-003.

**Independent Test**: Review representative workloads with complete and
partial resource observations and verify that available values and unavailable
fields are distinct.

**Acceptance Scenarios**:

1. **Given** a workload has supported CPU, memory, storage, or network
   observations,
   **When** the operator reviews the workload, **Then** the console shows the
   available resource values with units and collection time.
2. **Given** a workload resource field is not supported or inaccessible,
   **When** the operator reviews the workload, **Then** the field is shown as
   unavailable.
3. **Given** a workload is no longer running or is no longer associated with
   the managed device, **When** the operator reviews it, **Then** the console
   does not present its latest sample as current device activity.

**Traceability**: FRD-003-R-003, FRD-003-R-004, FRD-003-D-003,
FRD-004 boundary.

---

### User Story 4 - Understand Freshness and Agentless Monitoring (Priority: P1)

An operator can determine whether each status or resource sample is current,
stale, or unavailable. Monitoring can collect supported observations from a
target without requiring Local Manager on that target.

**Why this priority**: Freshness prevents operational decisions from relying
on uncertain data, and agentless monitoring is a P0 product requirement.

**Independent Test**: Test targets with and without Local Manager using
supported and unsupported interfaces, then verify freshness, availability,
network-boundary, and collection-time behavior.

**Acceptance Scenarios**:

1. **Given** normal network conditions and a supported observation,
   **When** the console displays the observation, **Then** its collection age
   is no more than 10 seconds and it is labeled current.
2. **Given** an observation's collection time is unknown, or it is stale,
   **When** the console displays it, **Then** it is labeled stale or
   unavailable and is never labeled current.
3. **Given** a target without Local Manager exposes a supported, configured
   monitoring interface, **When** monitoring samples it, **Then** supported
   observations are collected without installing or assuming Local Manager on
   the target.
4. **Given** an observation is unsupported or inaccessible on a target,
   **When** monitoring evaluates it, **Then** the observation is explicitly
   unavailable and no placeholder value is displayed as measured data.
5. **Given** monitoring is operating from a controller,
   **When** observations are collected or displayed, **Then** traffic remains
   local unless an explicit, authorized secure-tunnel path applies.

**Traceability**: FRD-003-R-004, FRD-003-R-005, FRD-003-R-006,
FRD-003-BR-001, FRD-003-C-001, PRD-001-BR-001, PRD-001-BR-002,
PRD-001-BR-006, PRD-001-C-003, PRD-001-C-007, PRD-001-C-008.

---

### Edge Cases

- When collection fails after a previous observation, the console shows the
  latest collection time and marks the affected observation stale or
  unavailable as appropriate rather than silently replacing it.
- When a target becomes unreachable, all observations that cannot be refreshed
  are marked unavailable or stale according to known collection evidence.
- When a resource field is unavailable on one target but available on another,
  the console presents capability-specific values and does not normalize
  missing fields to zero.
- When a workload disappears while monitoring, the workload view does not
  present its last resource sample as a current workload state.
- When repeated observations arrive with the same collection time or conflict,
  the console preserves a deterministic latest observation and explicitly
  identifies uncertain freshness.
- When polling exceeds the controller's lightweight operating limits, the
  operator still sees the latest reliable data and no direct public-network
  exposure is introduced.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST present the latest health and status for each
  enrolled managed device.
  **Traceability**: FRD-003-R-001.
- **FR-002**: The system MUST present CPU, memory, storage, and network
  resource information for managed devices for every supported field.
  **Traceability**: FRD-003-R-002.
- **FR-003**: The system MUST present supported resource usage for managed
  workloads associated with enrolled devices.
  **Traceability**: FRD-003-R-003.
- **FR-004**: The system MUST show a collection time for each displayed
  observation.
  **Traceability**: FRD-003-R-004, PRD-001-BR-005.
- **FR-005**: The system MUST label each displayed observation as current,
  stale, or unavailable.
  **Traceability**: FRD-003-R-004, FRD-003-BR-001.
- **FR-006**: The system MUST NOT present an observation as current when its
  freshness cannot be established.
  **Traceability**: FRD-003-BR-001.
- **FR-007**: The system MUST present units or percentage bases for resource
  values where the supported interface provides them.
  **Traceability**: FRD-003-R-002, FRD-003-R-003, FRD-003-D-003.
- **FR-008**: The system MUST preserve the collection time and freshness of
  each observation independently when devices or workloads report multiple
  fields.
  **Traceability**: FRD-003-R-004, FRD-003-D-003.
- **FR-009**: Under normal network conditions, supported status and resource
  observations MUST reach the console with no more than 10 seconds of maximum
  sample age.
  **Traceability**: FRD-003-R-005, FRD-003-C-001, PRD-001-M-002.
- **FR-010**: The system MUST collect supported observations from targets
  without requiring Local Manager to be installed on the target.
  **Traceability**: FRD-003-R-006, PRD-001-BR-006, PRD-001-C-003.
- **FR-011**: The system MUST identify unsupported or inaccessible observations
  as unavailable rather than as zero or as a successful measurement.
  **Traceability**: FRD-003-R-006, PRD-001-C-008.
- **FR-012**: The system MUST keep monitoring traffic within the configured
  local-network boundary unless an explicit, authorized secure-tunnel path
  applies.
  **Traceability**: FRD-003-R-005, PRD-001-BR-001, PRD-001-BR-002,
  PRD-001-C-007.
- **FR-013**: The system MUST operate within the lightweight-controller
  constraints and avoid polling or retention behavior that introduces
  unreasonable idle resource overhead.
  **Traceability**: FRD-003-D-004, PRD-001-C-004, PRD-001-M-009.
- **FR-014**: The system MUST associate observations with stable enrolled-device
  membership and workload association where applicable.
  **Traceability**: FRD-003-D-001, FRD-003-D-002.
- **FR-015**: The system MUST determine health using reachability and supported
  interface evidence in the following priority: offline when the target is
  unreachable, degraded when the target is reachable but reports degraded,
  healthy when the target is reachable and reports healthy, and unknown when
  neither reachability nor a supported health report establishes a definitive
  state.
  **Traceability**: FRD-003-R-001, FRD-003-BR-001.
- **FR-016**: The system MUST support CPU, memory, storage, and network resource
  observations for managed workloads when those fields are exposed by the
  configured target interface, and MUST show unsupported fields as unavailable.
  **Traceability**: FRD-003-R-003, FRD-003-D-003.
- **FR-017**: The system MUST allow exactly one configured protocol or interface
  family to be selected for each monitored target. Per-field availability MUST
  be determined from that target interface and MAY differ by target.
  **Traceability**: FRD-003-R-005, FRD-003-R-006, FRD-003-D-005.

### Key Entities *(include if feature involves data)*

- **Managed Device**: An enrolled target for which health and resource
  observations may be available.
- **Observation**: A timestamped health or resource value from a supported
  target interface, including availability and freshness state.
- **Device Health**: The latest supported health status for a managed device,
  such as healthy, degraded, offline, or unknown.
- **Resource Sample**: A CPU, memory, storage, network, or workload resource
  measurement with units or percentage basis when available.
- **Managed Workload**: An application or workload associated with a managed
  device for which supported resource observations may be displayed.
- **Monitoring Data Source**: A supported and configured interface used to
  collect observations from a target or optional Local Manager installation.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In normal operation, at least 95% of supported observations for
  capable managed devices are visible in the console.
  **Traceability**: FRD-003-AC-001, PRD-001-M-001.
- **SC-002**: Across a representative 30-day test window, the maximum age of
  displayed supported status and resource samples under normal network
  conditions is no more than 10 seconds.
  **Traceability**: FRD-003-AC-002, FRD-003-C-001, PRD-001-M-002.
- **SC-003**: In end-to-end review, operators can distinguish current, stale,
  unavailable, and no-device states in 100% of tested scenarios.
  **Traceability**: FRD-003-R-004, FRD-003-BR-001.
- **SC-004**: In capability testing, targets with and without Local Manager
  produce the same observation contract for supported fields and 100% of
  unsupported or inaccessible fields remain explicitly unavailable.
  **Traceability**: FRD-003-AC-003, FRD-003-R-006, PRD-001-BR-006,
  PRD-001-C-008.
- **SC-005**: At least 95% of operators in usability testing can identify a
  device's health, resource availability, and sample freshness on their first
  attempt.
  **Traceability**: FRD-003-R-001, FRD-003-R-002, FRD-003-R-004.
- **SC-006**: 100% of monitored network verification sessions confirm that
  collection remains local or uses only an explicitly configured secure-tunnel
  path.
  **Traceability**: FRD-003-R-005, PRD-001-BR-001, PRD-001-BR-002,
  PRD-001-C-007.

## Assumptions

- The initial status contract uses clear states of healthy, degraded,
  offline, and unknown, with unknown treated as unavailable rather than current.
- Health combines reachability evidence with supported interface health:
  unreachable targets are offline; reachable targets report degraded or healthy
  according to interface evidence; unknown is used when definitive evidence is
  unavailable.
- Current, stale, and unavailable are user-facing freshness states; stale
  means collection time is known but exceeds the target freshness window.
- The initial freshness window is 10 seconds for supported observations under
  normal network conditions.
- Resource units follow the supported target interface, while the console
  presents common units or percentage bases in a consistent and understandable
  way.
- Initial workload monitoring reports supported workload CPU, memory, storage,
  and network usage. Unsupported or inaccessible fields remain unavailable.
- Each target is configured with one protocol or interface family for
  monitoring. Supported fields can vary by target and interface capability.
- Sampling frequency and target interface selection are implementation details,
  provided they satisfy the 10-second freshness target without unacceptable
  controller overhead.
- Monitoring depends on stable enrolled-device membership from discovery and
  enrollment; it does not create, remove, or enroll managed devices.
- A secure tunnel may be used only when explicitly configured and authorized
  under product policy.

## Requirements Coverage

| FRD requirement / policy ID | Spec-local requirement / success criterion IDs | Coverage status |
|------------------------------|-----------------------------------------------|-----------------|
| FRD-003-R-001 | FR-001, SC-005 | Covered |
| FRD-003-R-002 | FR-002, FR-007, SC-001, SC-005 | Covered |
| FRD-003-R-003 | FR-003, FR-007, SC-001 | Covered |
| FRD-003-R-004 | FR-004, FR-005, FR-006, FR-008, SC-003 | Covered |
| FRD-003-R-005 | FR-009, FR-012, FR-013, SC-002, SC-006 | Covered |
| FRD-003-R-006 | FR-010, FR-011, SC-004 | Covered |
| PRD-001-BR-001, PRD-001-BR-002, PRD-001-C-007 | FR-012, SC-006 | Covered |
| PRD-001-BR-005 | FR-004, FR-006 | Covered |
| PRD-001-BR-006, PRD-001-C-003, PRD-001-C-008 | FR-010, FR-011, SC-004 | Covered |
| PRD-001-C-004, PRD-001-M-009 | FR-013 | Covered |
| FRD-003-BR-001 | FR-005, FR-006, SC-003 | Covered |
| FRD-003-C-001 | FR-009, SC-002 | Covered |
