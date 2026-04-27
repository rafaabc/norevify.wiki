# Test Conditions — Vehicle Expense Manager
 
> Generated from User Stories US-01 to US-04.
> Includes clarifications collected during sprint refinement.
 
---
 
## US-01: User Registration
 
| # | Test Condition | Type | Layer |
|---|---|---|---|
| TC-01-01 | Registration with valid username and password succeeds | Functional | Integration |
| TC-01-02 | Registration with an already taken username is rejected | Functional | Unit |
| TC-01-03 | Registration with an already taken username displays a message indicating the username is unavailable | Functional | Integration |
| TC-01-04 | Registration without username is rejected | Functional | Unit |
| TC-01-05 | Registration without password is rejected | Functional | Unit |
| ~~TC-01-06~~ | ~~Duplicate username is rejected regardless of password value~~ | Functional | ~~Eliminated — duplicate of TC-01-02~~ |
| TC-01-07 | Password with fewer than 8 characters is rejected | Functional | Unit |
| TC-01-08 | Password with exactly 8 characters is accepted | Functional | Unit |
| TC-01-09 | Username with fewer than 3 characters is rejected | Functional | Unit |
| TC-01-10 | Username with exactly 3 characters is accepted | Functional | Unit |
| TC-01-11 | Username containing spaces is rejected | Functional | Unit |
| TC-01-12 | Username containing special characters (except underscore) is rejected | Functional | Unit |
| TC-01-13 | Username containing only letters, numbers, and underscores is accepted | Functional | Unit |
| TC-01-14 | Username exceeding 50 characters is rejected | Functional | Unit |
| TC-01-15 | Username with exactly 50 characters is accepted | Functional | Unit |
| TC-01-16 | Password exceeding 20 characters is rejected | Functional | Unit |
| TC-01-17 | Password with exactly 20 characters is accepted | Functional | Unit |
 
---
 
## US-02: User Login
 
| # | Test Condition | Type | Layer |
|---|---|---|---|
| TC-02-01 | Login with valid credentials succeeds and returns an access token | Functional | Integration |
| TC-02-02 | Login with invalid password is rejected with an error | Functional | Unit |
| TC-02-03 | Login with a non-existent username is rejected with an error | Functional | Unit |
| TC-02-04 | Access token returned upon login is in JWT format | Functional | Integration |
| TC-02-05 | JWT token expires after 1 hour | Functional | Unit |
| TC-02-06 | Accessing protected resources with an expired token is rejected | Functional | Integration |
| TC-02-07 | Accessing protected resources without a token is rejected | Functional | Integration |
| TC-02-08 | No account lockout occurs after multiple failed login attempts | Functional | Integration |
 
---
 
## US-03: Register and Manage a Vehicle Expense
 
| # | Test Condition | Type | Layer |
|---|---|---|---|
| TC-03-01 | Expense with valid date, category, and amount is created successfully | Functional | Integration |
| TC-03-02 | Created expense is retrievable after registration | Functional | Integration |
| TC-03-03 | Each predefined category (Fuel, Maintenance, Insurance, Parking, Toll, Tax, Other) is accepted | Functional | Unit |
| TC-03-04 | A category outside the predefined list is rejected | Functional | Unit |
| TC-03-05 | Two expenses with the same date, category, and amount are both accepted | Functional | Unit |
| TC-03-06 | Fuel expense with both litres and price per litre calculates total automatically, rounded to 2 decimal places | Functional | Unit |
| TC-03-07 | Fuel expense submitted without price per litre is rejected | Functional | Unit |
| TC-03-08 | Fuel expense submitted without litres fuelled is rejected | Functional | Unit |
| TC-03-09 | Expense with a future date is rejected | Functional | Unit |
| TC-03-10 | Expense with today's date is accepted | Functional | Unit |
| TC-03-11 | Expense with amount equal to zero is rejected | Functional | Unit |
| TC-03-12 | Expense with a negative amount is rejected | Functional | Unit |
| TC-03-13 | Existing expense can be updated successfully | Functional | Integration |
| TC-03-14 | Updating a non-existent expense returns an error | Functional | Integration |
| TC-03-15 | Existing expense can be deleted successfully | Functional | Integration |
| TC-03-16 | Deleting a non-existent expense returns an error | Functional | Integration |
| TC-03-17 | A user cannot access, update, or delete an expense belonging to another user | Functional | E2E |
| TC-03-18 | Monetary values are returned as stored, without any conversion or formatting | Functional | Unit |
 
---
 
## US-04: List Expenses Summary by Period
 
| # | Test Condition | Type | Layer |
|---|---|---|---|
| TC-04-01 | Summary requested with year only returns totals per category | Functional | Integration |
| TC-04-02 | Summary requested with year and month returns totals per category | Functional | Integration |
| TC-04-03 | Summary includes the overall total for the requested period | Functional | Integration |
| TC-04-04 | Categories with no expenses in the period are included with a zero value | Functional | Unit |
| TC-04-05 | Summary filtered by a single category returns only that category's total | Functional | Integration |
| TC-04-06 | Summary filtered by multiple categories returns only those categories | Functional | E2E (future — pending UI implementation) |
| TC-04-07 | Summary with no filter returns all categories | Functional | Integration |
| TC-04-08 | Summary request without a year is rejected | Functional | Unit |
| TC-04-09 | Summary request with an invalid month value is rejected | Functional | Unit |
| TC-04-10 | Summary request with a future year is rejected | Functional | Unit |
| TC-04-11 | Monetary values in the summary are returned as stored, without any conversion or formatting | Functional | Unit |
 
---
 
## Summary
 
| User Story | Functional | Non-functional | Total |
|---|---|---|---|
| US-01: User Registration | 17 | 0 | 17 |
| US-02: User Login | 8 | 0 | 8 |
| US-03: Register and Manage a Vehicle Expense | 18 | 0 | 18 |
| US-04: List Expenses Summary by Period | 11 | 0 | 11 |
| **Total** | **54** | **0** | **54** |
 
### Test Pyramid Distribution
 
> The 54 test conditions above represent the **design intent** (one condition per behaviour). The table below reflects **implemented tests** across all layers — each condition may generate multiple test cases, and lower layers add boundary and edge-case coverage not captured in the conditions table.
 
| Layer | Implemented tests | % |
|---|---|---|
| Unit — backend | 100 | 34% |
| Unit — frontend | 109 | 37% |
| Integration | 19 | 6% |
| API | 40 | 14% |
| E2E | 26 | 9% |
| E2E (skipped — pending UI) | 1 | — |
| **Total** | **295** | |
 
---
