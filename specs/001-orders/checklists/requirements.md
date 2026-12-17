# Review Checklist: Order Management for a Small Seller

**Purpose**: Check the delivered code against the spec before calling the feature done
**Created**: 2026-12-17
**Feature**: [spec.md](../spec.md)

## Spec Quality (before planning)

- [ ] CHK001 No `[NEEDS CLARIFICATION]` markers left in spec.md
- [ ] CHK002 Every user story has a priority and an Independent Test
- [ ] CHK003 Success Criteria are measurable and do not mention technology

## Code vs Spec (after implementing)

- [ ] CHK004 Every acceptance scenario (Given/When/Then) has a passing test
- [ ] CHK005 Every requirement FR-001 to FR-010 is covered by code and at least one test
- [ ] CHK006 Edge cases from the spec are handled (duplicate, zero quantity, cancelled after payment)
- [ ] CHK007 Nothing was built that the spec does not ask for
- [ ] CHK008 SC-001: new order registered in under 60 seconds on a phone
- [ ] CHK009 SC-003: "what do I deliver today?" answered in one screen

## Notes

- If the code had to behave differently from the spec, update spec.md first, then the code.
