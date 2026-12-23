---
name: app-testing
description: Plan and write non-UI tests (unit, integration, API). Use when adding or changing business logic, endpoints, or database access.
---

1. Read the acceptance criteria in the feature `prd.md`.
2. List test cases: success, invalid input, edge cases, permissions, and failures of external services.
3. Unit test business rules. Integration test endpoints and database access against a test database, never production.
4. Mock only external services (payment, email, third party APIs).
5. Assert on behavior and results, not internal implementation.
6. Run all tests. Report results honestly, including what is not covered.
7. Record the test cases in the feature `testing.md`.
