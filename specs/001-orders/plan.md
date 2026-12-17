# Implementation Plan: Order Management for a Small Seller

**Branch**: `001-orders` | **Date**: 2026-12-17 | **Spec**: [spec.md](./spec.md)

> The stack below is only a reference. Swap it for the one you use: the spec does not change, only this file does.

## Summary

A mobile-first web app where a seller registers orders received on WhatsApp, sees what is pending by delivery date, and updates status and payment. A REST API stores customers, orders, items and status history; a single-page front end consumes it.

## Technical Context

**Language/Version**: Python 3.12 (back end), TypeScript 5 (front end)

**Primary Dependencies**: Django 5 + Django REST Framework (back end), React 19 + Vite (front end)

**Storage**: PostgreSQL 16

**Testing**: pytest + pytest-django (back end), Vitest + Testing Library (front end)

**Target Platform**: Linux server (Docker); mobile browsers as the main client

**Project Type**: web application (back end + front end)

**Performance Goals**: pending list loads in under 1 s with 5,000 orders (supports SC-003)

**Constraints**: usable on a 360 px wide screen; new order form in a single screen (supports SC-001)

**Scale/Scope**: one seller per account, up to ~5,000 orders per year, 4 screens

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Check | Status |
|-----------|-------|--------|
| I. Spec Before Code | spec.md approved, no open `[NEEDS CLARIFICATION]` (FR-010 resolved in Clarifications) | PASS |
| II. Small, Independent Slices | US1, US2, US3 each testable alone; US1 is the MVP | PASS |
| III. Test the Acceptance Scenarios | every Given/When/Then maps to a test in tasks.md | PASS |
| IV. Simplicity | one API + one SPA, no queues, no microservices | PASS |
| V. Traceability | FR-001 to FR-010 mapped to tasks (see tasks.md) | PASS |

## Project Structure

### Documentation (this feature)

```text
specs/001-orders/
├── spec.md              # What and why (specify step)
├── plan.md              # This file (plan step)
├── tasks.md             # Task list (tasks step)
└── checklists/
    └── requirements.md  # Review checklist (review step)
```

### Source Code (repository root)

```text
backend/
├── orders/
│   ├── models.py        # Customer, Order, OrderItem, StatusChange
│   ├── services.py      # status flow rules, duplicate check, total
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
└── tests/
    ├── test_orders_create.py
    ├── test_orders_pending.py
    └── test_orders_status.py

frontend/
├── src/
│   ├── pages/           # NewOrder, PendingOrders, OrderDetail, Login
│   ├── components/
│   └── services/api.ts
└── tests/
```

**Structure Decision**: Web application with separate `backend/` and `frontend/`, because the spec asks for a mobile-first interface and the API can later serve a WhatsApp integration (out of scope for v1).

## Data Model

| Entity | Fields | Rules |
|--------|--------|-------|
| Customer | id, name, phone (unique) | phone normalized to digits only (FR-003) |
| Order | id, customer_id, delivery_date, status, paid, total, created_at | status in New, In progress, Delivered, Cancelled (FR-006) |
| OrderItem | id, order_id, product_name, quantity > 0, unit_price ≥ 0 | total = sum(quantity × unit_price) (FR-002) |
| StatusChange | id, order_id, from_status, to_status, changed_at | created on every status change (FR-007) |

## API Contracts

| Method | Path | Covers |
|--------|------|--------|
| POST | /api/orders/ | FR-001, FR-002, FR-003, FR-009 |
| GET | /api/orders/?pending=true | FR-004, FR-005 |
| GET | /api/orders/?status=delivered&paid=false | FR-008 |
| PATCH | /api/orders/{id}/status/ | FR-006, FR-007 |
| PATCH | /api/orders/{id}/paid/ | FR-008 |
| POST | /api/auth/login/ | FR-010 |

## Complexity Tracking

No violations. Nothing to justify.
