# Orders App Constitution

## Core Principles

### I. Spec Before Code
No code is written without an approved `spec.md`. The spec describes WHAT the user needs and WHY, never HOW. Any change in behavior starts as a change in the spec.

### II. Small, Independent Slices
Every user story must be deliverable and testable on its own. User Story 1 (P1) is always a usable MVP.

### III. Test the Acceptance Scenarios
Each Given/When/Then scenario in the spec becomes at least one automated test. A task is only done when its tests pass.

### IV. Simplicity
Start with the simplest design that meets the spec. New libraries, services or layers need a written reason in `plan.md` (Complexity Tracking).

### V. Traceability
Every task in `tasks.md` points to a user story (US1, US2...) and every requirement (FR-xxx) is covered by at least one task.

## Quality Gates

- The spec has no open `[NEEDS CLARIFICATION]` markers before planning starts.
- The plan passes the Constitution Check before tasks are generated.
- The review step checks the code against the spec's Success Criteria, not against personal taste.

## Governance

This constitution overrides ad-hoc decisions. Changes require updating this file and explaining the reason in the commit message.

**Version**: 1.0.0 | **Ratified**: 2026-12-17 | **Last Amended**: 2026-12-17
