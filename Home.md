Welcome to the **drive-ledger** wiki.

## Pages

- [User Stories and Business Rules](01-%E2%80%90-User-Stories-and-Business-Rules) — US-01 to US-04: acceptance criteria and business rules
- [Test Conditions](02-%E2%80%90-Test-Conditions) — 54 test conditions mapped to the test pyramid (Unit · Integration · API)

## Test Suite Overview

| Layer | Framework | Location | Run command |
|---|---|---|---|
| Unit | Node.js native test runner | `test/unit/` | `npm run test:unit` |
| Integration | Node.js native test runner | `test/integration/` | `npm run test:integration` |
| API | Mocha + Chai + Supertest | `test/api/` | `npm run test:api` |

> API tests require a running server (`npm run dev`) before execution.
