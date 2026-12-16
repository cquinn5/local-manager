# Feature Specification: Container Management

**Feature Branch**: `004-container-management`

**Created**: 2026-12-15

**Status**: Draft

**Input**: User description: "Using FRD-004 Container Management"

**Parent PRD**: [PRD-001](../../docs/prd-001.md)
**Parent FRD**: [FRD-004](../../docs/frds/FRD-004.md)
**FRD revision reviewed**: 0.2.0
**FRD requirement IDs**: FRD-004-R-001, FRD-004-R-002, FRD-004-R-003, FRD-004-R-004, FRD-004-R-005, FRD-004-R-006
**Applicable policy IDs**: PRD-001-BR-001, PRD-001-BR-002, PRD-001-BR-006, PRD-001-C-003, PRD-001-C-004, PRD-001-C-005, PRD-001-C-007, PRD-001-C-008, FRD-004-BR-001, FRD-004-BR-002, FRD-004-BR-003

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Inspect a Container (Priority: P1)

An operator selects a managed target and identifies a container by name or
identifier, then reviews its current state and container details from the
console.

**Why this priority**: Inspection provides the information needed to confirm
the correct container before performing a lifecycle action.

**Independent Test**: With a supported target interface available, an operator
can identify and inspect at least one container without using a separate
command-line tool.

**Acceptance Scenarios**:

1. **Given** a managed target with a supported container interface, **When**
   the operator opens its container list, **Then** the console shows the
   container identity and current state.
2. **Given** a container is selected, **When** the operator requests container
   details, **Then** the console shows identifying information and the latest
   observable state.

---

### User Story 2 - Perform a Container Lifecycle Action (Priority: P1)

An operator selects a container and requests start, stop, or restart. The
console reports when the request is pending and confirms success or failure
after the operation outcome is observable.

**Why this priority**: Direct lifecycle control is a primary business outcome
of container management.

**Independent Test**: On a supported target, the operator can request each
available action and receive an accurate confirmed result.

**Acceptance Scenarios**:

1. **Given** a running container, **When** the operator requests stop, **Then**
   the console shows the pending state and confirms stopped only after the
   target reports it.
2. **Given** a stopped container, **When** the operator requests start, **Then**
   the console shows the pending state and confirms running only after the
   target reports it.
3. **Given** a container that can accept a restart, **When** the operator
   requests restart, **Then** the console reports pending and confirmed
   success or failure.
4. **Given** a lifecycle request fails or times out, **When** the target
   returns or reports no confirmed result, **Then** the console clearly
   identifies the failure or unknown outcome and does not claim success.

---

### User Story 3 - Review Container Logs (Priority: P1)

An operator selects a container and opens a bounded view of its recent logs
for troubleshooting.

**Why this priority**: Log access reduces reliance on command-line tools and
helps operators diagnose container problems.

**Independent Test**: The operator can open and review recent logs for a
supported container entirely through the console.

**Acceptance Scenarios**:

1. **Given** a container with accessible logs, **When** the operator requests
   logs, **Then** the console shows the bounded recent log view.
2. **Given** a container has unavailable or inaccessible logs, **When** the
   operator requests logs, **Then** the console shows a clear unavailable
   state and the reason that can be shown safely.

---

### User Story 4 - Use Container Workflows on Agentless Targets (Priority: P1)

An operator manages a target that exposes a supported, authenticated container
interface without requiring Local Manager to be installed on that target.

**Why this priority**: Optional target installation is a product boundary and
must not be treated as a prerequisite for available container workflows.

**Independent Test**: On a target with no Local Manager installation, an
operator can complete applicable inspection and lifecycle workflows and sees
unsupported operations clearly marked.

**Acceptance Scenarios**:

1. **Given** a target with a supported authenticated interface and no Local
   Manager installation, **When** the operator uses an applicable container
   workflow, **Then** the workflow completes or reports a clear unavailable
   state.
2. **Given** a target interface does not support a requested operation,
   **When** the operator views or requests that operation, **Then** the console
   disables or marks it unavailable rather than attempting it silently.

### Edge Cases

- The selected container disappears or becomes unavailable while an operation
  is pending.
- The target interface cannot be reached or authentication fails.
- The container operation succeeds but its updated state is not immediately
  observable.
- A log response exceeds the displayed log bound.
- A target reports capability information that is incomplete or stale.
- The selected target or container changes during a workflow.
- Sensitive application information appears in logs.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The console MUST list containers available from a selected
  managed target and show each container's identity and current observable
  state. [Maps to FRD-004-R-001]
- **FR-002**: The console MUST allow the operator to select a target and
  container before offering a lifecycle action. [Maps to FRD-004-R-001,
  FRD-004-BR-001]
- **FR-003**: The console MUST offer start, stop, and restart actions only when
  the selected target reports that the action is supported. [Maps to
  FRD-004-R-002, FRD-004-R-006, PRD-001-C-008]
- **FR-004**: An operator MUST be able to request start, stop, and restart for
  a supported container. [Maps to FRD-004-R-002]
- **FR-005**: The console MUST show pending, confirmed success, confirmed
  failure, unavailable, or unknown outcome states for lifecycle requests.
  [Maps to FRD-004-R-004, FRD-004-BR-002]
- **FR-006**: The console MUST NOT report a lifecycle action as successful until
  the target confirms the requested resulting state. [Maps to
  FRD-004-BR-002]
- **FR-007**: The console MUST provide a bounded operator-initiated view of
  recent logs for a selected container. [Maps to FRD-004-R-003,
  FRD-004-D-004]
- **FR-008**: Log access MUST clearly indicate unavailable logs, including
  inaccessibility and unsupported-interface cases. [Maps to FRD-004-R-003,
  FRD-004-R-004]
- **FR-009**: Container workflows MUST complete common inspection, lifecycle,
  and log tasks through the console without requiring a separate command-line
  tool on the operator's device. [Maps to FRD-004-R-005]
- **FR-010**: Container workflows MUST support targets with supported,
  authenticated container interfaces even when Local Manager is not installed
  on the target. [Maps to FRD-004-R-006, PRD-001-BR-006]
- **FR-011**: Management traffic MUST remain within the operator's local
  network except through an explicitly configured secure tunnel. [Maps to
  PRD-001-BR-001, PRD-001-BR-002, PRD-001-C-007]
- **FR-012**: The console MUST display unavailable target capabilities instead
  of presenting an operation as available when the configured interface does
  not provide it. [Maps to PRD-001-C-008, FRD-004-R-006]

### Key Entities *(include if feature involves data)*

- **Managed Target**: A device selected for management, with identity and
  container-interface capabilities.
- **Container**: A workload on a managed target, with identity and observable
  operational state.
- **Lifecycle Operation**: A requested start, stop, or restart action, including
  pending and final outcome.
- **Container Log View**: A bounded, operator-requested recent log result for a
  selected container.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: An operator can inspect a selected container and review recent
  logs in at least 90% of supported container tasks without a separate
  command-line tool.
- **SC-002**: In tested supported targets, start, stop, and restart requests
  each produce an accurate confirmed success or failure outcome in 100% of
  cases where the target provides a final result.
- **SC-003**: At least 90% of common container tasks consisting of inspect,
  start, stop, restart, and logs are completed through the console on capable
  targets during the first 30 days of use.
- **SC-004**: 100% of tested unavailable-container and failed-operation cases
  produce a visible non-success outcome rather than a success message.
- **SC-005**: On a target without Local Manager that exposes a supported
  authenticated container interface, applicable inspection and lifecycle tasks
  are usable and unsupported operations are explicitly identified.

## Assumptions

- **Assumption**: The initial release targets container interfaces that provide
  identity, current state, lifecycle actions, and bounded recent log access.
- **Assumption**: Docker-compatible container interfaces are the initial
  supported runtime assumption because no narrower runtime was identified in
  the FRD. The implementation plan will record exact supported interface
  variants and authentication behavior.
- **Assumption**: A bounded log view will initially retrieve at most the most
  recent 1,000 lines and 1 MiB, with clear indication when output is truncated.
- **Dependency**: Managed targets must provide or be configured with a
  supported, authenticated container-management interface.
- **Dependency**: The console shell must provide target selection and container
  workflow navigation.
- **Out of scope**: Installing container runtimes, enrolling devices,
  application deployment scripts, application-specific configuration, and
  arbitrary runtime compatibility.

## Requirements Coverage

| FRD requirement or policy ID | Spec requirement / success criterion IDs | Coverage |
|------------------------------|-------------------------------------------|----------|
| FRD-004-R-001 | FR-001, FR-002, SC-001 | Covered |
| FRD-004-R-002 | FR-003, FR-004, SC-002 | Covered |
| FRD-004-R-003 | FR-007, FR-008, SC-001 | Covered |
| FRD-004-R-004 | FR-005, FR-006, FR-008, SC-002, SC-004 | Covered |
| FRD-004-R-005 | FR-009, SC-001, SC-003 | Covered |
| FRD-004-R-006 | FR-010, FR-012, SC-005 | Covered |
| PRD-001-BR-001, PRD-001-BR-002, PRD-001-C-007 | FR-011 | Covered |
| PRD-001-BR-006, PRD-001-C-003, PRD-001-C-008 | FR-003, FR-010, FR-012 | Covered |
| PRD-001-C-004 | Assumption: lightweight controller and optional target support | Covered at product scope |
| PRD-001-C-005 | FR-001, FR-004, FR-007 | Covered |
| FRD-004-BR-001 | FR-002 | Covered |
| FRD-004-BR-002 | FR-005, FR-006, SC-002, SC-004 | Covered |
| FRD-004-BR-003 | FR-010, FR-011 | Covered |
