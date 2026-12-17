---
description: "Task list for 001-orders"
---

# Tasks: Order Management for a Small Seller

**Input**: Design documents from `/specs/001-orders/`

**Prerequisites**: plan.md, spec.md

**Tests**: Included. The constitution (principle III) requires one test per acceptance scenario.

**Organization**: Tasks are grouped by user story so each story can be implemented and tested on its own.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)

---

## Phase 1: Setup

- [ ] T001 Create `backend/` and `frontend/` per plan.md structure
- [ ] T002 Initialize Django project with DRF and PostgreSQL settings in backend/
- [ ] T003 [P] Initialize React + Vite project in frontend/
- [ ] T004 [P] Configure linting, formatting and test runners for both projects

---

## Phase 2: Foundational (blocks all stories)

- [ ] T005 Create Customer, Order, OrderItem and StatusChange models in backend/orders/models.py
- [ ] T006 Create migrations and apply them
- [ ] T007 [P] Implement email + password login in backend (FR-010)
- [ ] T008 [P] Create API client and login page in frontend/src/services/api.ts and frontend/src/pages/Login.tsx

**Checkpoint**: database, login and API base ready.

---

## Phase 3: User Story 1 - Register an order (P1) 🎯 MVP

**Goal**: every order received on WhatsApp is registered in one place.

**Independent Test**: register an order and find it in the list with status "New" and the right total.

### Tests for User Story 1

- [ ] T009 [P] [US1] Test: valid order is saved with status "New" and correct total, in backend/tests/test_orders_create.py
- [ ] T010 [P] [US1] Test: order without items is rejected, in backend/tests/test_orders_create.py
- [ ] T011 [P] [US1] Test: existing phone reuses the customer, in backend/tests/test_orders_create.py
- [ ] T012 [P] [US1] Test: possible duplicate order returns a warning, in backend/tests/test_orders_create.py

### Implementation for User Story 1

- [ ] T013 [US1] Implement total calculation and duplicate check in backend/orders/services.py (FR-002, FR-009)
- [ ] T014 [US1] Implement POST /api/orders/ with customer reuse by phone (FR-001, FR-003)
- [ ] T015 [US1] Build NewOrder page, one screen, mobile first, in frontend/src/pages/NewOrder.tsx

**Checkpoint**: MVP. The seller stops losing orders.

---

## Phase 4: User Story 2 - Track pending orders (P2)

**Goal**: open one screen and see what must be delivered.

**Independent Test**: only pending orders show, oldest delivery date first, late ones highlighted.

### Tests for User Story 2

- [ ] T016 [P] [US2] Test: pending list excludes Delivered and Cancelled and sorts by delivery date, in backend/tests/test_orders_pending.py
- [ ] T017 [P] [US2] Test: past delivery date marks the order as late, in backend/tests/test_orders_pending.py

### Implementation for User Story 2

- [ ] T018 [US2] Implement GET /api/orders/?pending=true with `is_late` field (FR-004, FR-005)
- [ ] T019 [US2] Build PendingOrders page with late highlight in frontend/src/pages/PendingOrders.tsx

**Checkpoint**: US1 and US2 work independently.

---

## Phase 5: User Story 3 - Update status and payment (P3)

**Goal**: know what was delivered and what still has to be charged.

**Independent Test**: mark an order Delivered and Paid; it leaves the pending list and appears as paid.

### Tests for User Story 3

- [ ] T020 [P] [US3] Test: valid status flow is accepted and history is recorded, in backend/tests/test_orders_status.py
- [ ] T021 [P] [US3] Test: Delivered → New is blocked, in backend/tests/test_orders_status.py
- [ ] T022 [P] [US3] Test: "Delivered, unpaid" filter returns the right orders, in backend/tests/test_orders_status.py

### Implementation for User Story 3

- [ ] T023 [US3] Implement status flow rules and StatusChange history in backend/orders/services.py (FR-006, FR-007)
- [ ] T024 [US3] Implement PATCH status and paid endpoints and the delivered/unpaid filter (FR-008)
- [ ] T025 [US3] Build OrderDetail page with status and payment actions in frontend/src/pages/OrderDetail.tsx

**Checkpoint**: all stories work independently.

---

## Phase 6: Review & Polish

- [ ] T026 Run the review checklist in specs/001-orders/checklists/requirements.md
- [ ] T027 Check each Success Criterion (SC-001 to SC-004) by hand on a phone
- [ ] T028 [P] Fix what the review found and update spec.md if behavior changed

---

## Requirement Coverage

| Requirement | Tasks |
|-------------|-------|
| FR-001 | T014, T015 |
| FR-002 | T009, T013 |
| FR-003 | T011, T014 |
| FR-004 | T016, T018 |
| FR-005 | T017, T018 |
| FR-006 | T020, T021, T023 |
| FR-007 | T020, T023 |
| FR-008 | T022, T024 |
| FR-009 | T012, T013 |
| FR-010 | T007, T008 |

## Dependencies & Execution Order

- Setup → Foundational → stories in priority order (P1 → P2 → P3) → Review.
- Inside each story: tests first (they must fail), then implementation.
- Tasks marked [P] can run in parallel.
