<!--
Sync Impact Report:
- Version change: none -> 1.0.0
- Modified principles: none
- Added sections: Core Principles; Technology and Scope Constraints; Development Workflow;
  Governance
- Removed sections: none
- Follow-up TODOs: RATIFICATION_DATE is unknown and is recorded as TODO in the constitution
-->

# Local Manager Constitution

## Core Principles

### I. Specification Before Implementation

Every feature MUST begin with a written specification that defines its user outcomes,
scope, constraints, and acceptance criteria. The specification MUST be approved before
implementation begins. Plans and tasks MUST trace back to approved requirements so that
unrequested work is excluded.

This keeps implementation aligned with stakeholder intent and makes scope decisions reviewable.

### II. Test-First Delivery (NON-NEGOTIABLE)

Testable acceptance criteria MUST be converted into executable tests before implementation.
The approved test suite MUST be run and observed failing before production code is changed,
then code MUST be added only as needed to satisfy those tests. Refactoring is permitted after
green tests when behavior remains unchanged.

This prevents implementation details from becoming the only definition of correctness.

### III. Small, Reviewable Changes

Changes MUST be surgical, preserve existing behavior unless the specification explicitly
changes it, and avoid unrelated cleanup or dependency additions. Public interfaces and
behavioral changes MUST be called out in the associated spec or plan.

Small diffs reduce review risk and make failures easier to diagnose and revert.

### IV. Verification and Observability

Behavior MUST be verified with the smallest relevant test, build, or runtime check before
completion. Failures MUST be reported with actionable diagnostics rather than hidden or
converted into success-shaped fallbacks. Automated checks MUST not depend on environment
secrets or nondeterminable external services.

This ensures that working behavior is demonstrated and defects are diagnosable.

### V. Reusable, Maintainable Structure

Implementation MUST favor clear existing project patterns, reusable helpers, and focused
modules over duplicate logic or speculative abstractions. Documentation and templates MUST
describe stable workflows and remain consistent with executable behavior.

This keeps the repository understandable while avoiding complexity that is not justified by
current requirements.

## Technology and Scope Constraints

The repository MUST keep governance in `.specify/memory/constitution.md` and MUST NOT
duplicate constitution policies in versioned template or extension layers. Application
source, feature routes, components, tests, and deployment configuration are outside a
constitution-only change. New dependencies MUST be justified by a requirement and be
available in the project's declared package or tool manifest.

## Development Workflow

Work SHOULD progress through `/speckit-specify`, `/speckit-plan`, `/speckit-tasks`, and
`/speckit-implement` as applicable. Reviews MUST verify requirement traceability, test
coverage, scope compliance, and the absence of unrelated changes. Generated artifacts
MUST preserve the approved requirements and must not silently alter their meaning.

## Governance

This constitution supersedes conflicting repository practices. Amendments MUST document the
reason, update the semantic version, and record a `Sync Impact Report` in the draft. Reviews
MUST check changed requirements against this constitution and report exceptions explicitly.
Any amendment migration that affects existing specifications or implementation plans MUST
identify and sequence the required follow-up work.

Version increments follow semantic rules: MAJOR for incompatible governance or principle
removals or redefinitions, MINOR for new or materially expanded principles or sections, and
PATCH for clarification or wording-only refinements. Compliance reviews are required for
specifications, implementation plans, tasks, pull requests, and constitution amendments.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): record the original adoption date |
**Last Amended**: 2026-12-14
