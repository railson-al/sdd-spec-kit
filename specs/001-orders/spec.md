# Feature Specification: Order Management for a Small Seller

**Feature Branch**: `001-orders`

**Created**: 2026-12-17

**Status**: Draft

**Input**: User description: "I sell through WhatsApp and lose orders in the middle of the chats. I need one place to register every order, see what is pending and know what has already been delivered and paid."

## Clarifications

### Session 2026-12-17

- Q: How does the seller sign in: email and password, or a code sent by WhatsApp? → A: Email and password in v1. WhatsApp code is out of scope (FR-010).

> In the first draft, FR-010 read: "System MUST allow the seller to sign in with [NEEDS CLARIFICATION: email and password, or a code sent by WhatsApp?]". The clarify step resolves every marker like this before planning.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Register an order (Priority: P1)

The seller receives an order in a WhatsApp chat and registers it in under a minute: customer name, phone, items with quantities and the delivery date. The order is saved with status "New".

**Why this priority**: This is the core pain. If the seller can only do this, no order is lost anymore.

**Independent Test**: Can be fully tested by registering an order and finding it in the list afterwards. Delivers value alone: every order lives in one place.

**Acceptance Scenarios**:

1. **Given** the seller is on the new order screen, **When** they fill customer, phone, at least one item and the delivery date and save, **Then** the order appears in the list with status "New" and the correct total.
2. **Given** the seller leaves the items empty, **When** they try to save, **Then** the system blocks the save and says at least one item is required.
3. **Given** a customer with the same phone already exists, **When** the seller types that phone, **Then** the system suggests the existing customer instead of creating a duplicate.

---

### User Story 2 - Track pending orders (Priority: P2)

The seller opens the app in the morning and sees, in one list, every order that is not delivered yet, sorted by delivery date, with late orders highlighted.

**Why this priority**: After orders are registered, the next pain is forgetting what must be delivered today.

**Independent Test**: With a few orders registered, the list shows only the pending ones, in date order, and late orders stand out.

**Acceptance Scenarios**:

1. **Given** there are orders with status "New" and "In progress", **When** the seller opens the pending list, **Then** both appear, sorted by delivery date, oldest first.
2. **Given** an order's delivery date is before today and it is not delivered, **When** the list loads, **Then** that order is marked as late.

---

### User Story 3 - Update status and payment (Priority: P3)

The seller changes an order's status (New → In progress → Delivered, or Cancelled) and marks whether it is paid.

**Why this priority**: Closes the loop: the seller knows what was delivered and what still has to be charged.

**Independent Test**: Change one order to "Delivered" and "Paid" and confirm it leaves the pending list and shows in the delivered list as paid.

**Acceptance Scenarios**:

1. **Given** an order "In progress", **When** the seller marks it as "Delivered", **Then** it leaves the pending list and the change is stored with date and time.
2. **Given** a delivered order that is not paid, **When** the seller filters "Delivered, unpaid", **Then** the order appears in that filter.
3. **Given** a delivered order, **When** the seller tries to move it back to "New", **Then** the system blocks it and explains that a delivered order can only be cancelled.

---

### Edge Cases

- What happens when the same order is registered twice by mistake (same customer, same items, same day)? The system warns about a possible duplicate before saving.
- What happens when an item quantity is zero or negative? The save is blocked.
- How does the system handle an order cancelled after payment? It stays recorded as "Cancelled" and "Paid" so the seller knows a refund may be due.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow the seller to register an order with customer name, phone, one or more items (name, quantity, unit price) and a delivery date.
- **FR-002**: System MUST calculate the order total from its items.
- **FR-003**: System MUST reuse an existing customer when the phone number already exists.
- **FR-004**: System MUST list pending orders (not "Delivered" and not "Cancelled") sorted by delivery date.
- **FR-005**: System MUST mark orders as late when the delivery date is past and the order is pending.
- **FR-006**: System MUST allow status changes following the flow New → In progress → Delivered, with Cancelled possible from any status.
- **FR-007**: System MUST record the date and time of every status change.
- **FR-008**: System MUST allow marking an order as paid or unpaid, independent of status.
- **FR-009**: System MUST warn about a possible duplicate order before saving.
- **FR-010**: System MUST allow the seller to sign in with email and password.

### Key Entities

- **Customer**: a person who buys. Name and phone (unique).
- **Order**: belongs to one customer. Delivery date, status, paid flag, total, created at.
- **Order Item**: a line of an order. Product name, quantity, unit price.
- **Status Change**: history of an order. Old status, new status, changed at.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The seller registers a new order in under 60 seconds.
- **SC-002**: Zero orders lost in the first month of use (every order received is in the system).
- **SC-003**: The seller answers "what do I deliver today?" by opening one screen, in under 10 seconds.
- **SC-004**: At the end of the month, the seller knows exactly how much is still unpaid, without going back to WhatsApp.

## Assumptions

- One seller per account for v1; teams and multiple users are out of scope.
- Orders still arrive by WhatsApp; integration with the WhatsApp API is out of scope for v1.
- The seller uses the app mostly on the phone, so the screens must work well on mobile.
- No online payment in v1; "paid" is a flag the seller sets by hand.
