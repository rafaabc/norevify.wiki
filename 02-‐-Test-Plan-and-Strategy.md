# Adapted Test Plan and Strategy  
Based on ISO 29119-3

---

## 1. Epic and Overall Test Effort Estimation

**N/A**  
**Effort:** Medium

---

## 2. User Stories and Test Effort Estimation

| Code | Description                                      | Effort |
|------|--------------------------------------------------|--------|
| US-01 | User Registration                               | Low    |
| US-02 | User Login                                      | Low    |
| US-03 | Register and manage vehicle expenses            | Medium |
| US-04 | Expense summary by period                       | Medium |
| US-05 | Change password                                 | Low    |
| US-06 | Password recovery via email                     | Medium |

---

## 3. Test Conditions and Layers

### US-01: User Registration

| ID        | Test Condition                                                                 | Type       |
|-----------|---------------------------------------------------------------------------------|------------|
| TC-01-01  | Registration with valid username, email, and password succeeds                 | Functional |
| TC-01-02  | Registration with an already taken username is rejected                        | Functional |
| TC-01-03  | Proper message is shown when username is unavailable                           | Functional |
| TC-01-04  | Registration without username is rejected                                      | Functional |
| TC-01-05  | Registration without password is rejected                                      | Functional |
| TC-01-06  | Duplicate username is rejected regardless of password                          | Functional |
| TC-01-07  | Password with fewer than 8 characters is rejected                              | Functional |
| TC-01-08  | Password with exactly 8 characters is accepted                                 | Functional |
| TC-01-09  | Username with fewer than 3 characters is rejected                              | Functional |
| TC-01-10  | Username with exactly 3 characters is accepted                                 | Functional |
| TC-01-11  | Username containing spaces is rejected                                         | Functional |
| TC-01-12  | Username with invalid special characters is rejected                           | Functional |
| TC-01-13  | Username with letters, numbers, and underscores is accepted                    | Functional |
| TC-01-14  | Username exceeding 50 characters is rejected                                   | Functional |
| TC-01-15  | Username with exactly 50 characters is accepted                                | Functional |
| TC-01-16  | Password exceeding 20 characters is rejected                                   | Functional |
| TC-01-17  | Password with exactly 20 characters is accepted                                | Functional |
| TC-01-18  | Registration with a duplicate email is rejected                                | Functional |
| TC-01-19  | Registration without email is rejected                                         | Functional |
| TC-01-20  | Registration with an invalid email format is rejected                          | Functional |

---

### US-02: User Login

| ID        | Test Condition                                                                 | Type       |
|-----------|---------------------------------------------------------------------------------|------------|
| TC-02-01  | Login with valid credentials succeeds and returns a token                      | Functional |
| TC-02-02  | Login with invalid password is rejected                                        | Functional |
| TC-02-03  | Login with non-existent username is rejected                                   | Functional |
| TC-02-04  | Returned token is in JWT format                                                | Functional |
| TC-02-05  | JWT token expires after 1 hour                                                 | Functional |
| TC-02-06  | Expired token cannot access protected resources                                | Functional |
| TC-02-07  | Missing token cannot access protected resources                                | Functional |
| TC-02-08  | No account lockout after multiple failed attempts                              | Functional |

---

### US-03: Register and Manage Vehicle Expenses

| ID        | Test Condition                                                                 | Type       |
|-----------|---------------------------------------------------------------------------------|------------|
| TC-03-01  | Valid expense is created successfully                                          | Functional |
| TC-03-02  | Created expense is retrievable                                                 | Functional |
| TC-03-03  | All predefined categories are accepted                                         | Functional |
| TC-03-04  | Invalid category is rejected                                                   | Functional |
| TC-03-05  | Duplicate expenses are accepted                                                | Functional |
| TC-03-06  | Fuel expense auto-calculates total correctly                                   | Functional |
| TC-03-07  | Fuel expense without price per litre is rejected                               | Functional |
| TC-03-08  | Fuel expense without litres is rejected                                        | Functional |
| TC-03-09  | Future date is rejected                                                        | Functional |
| TC-03-10  | Today's date is accepted                                                       | Functional |
| TC-03-11  | Zero amount is rejected                                                        | Functional |
| TC-03-12  | Negative amount is rejected                                                    | Functional |
| TC-03-13  | Existing expense can be updated                                                | Functional |
| TC-03-14  | Updating non-existent expense returns error                                    | Functional |
| TC-03-15  | Existing expense can be deleted                                                | Functional |
| TC-03-16  | Deleting non-existent expense returns error                                    | Functional |
| TC-03-17  | User cannot access another user's expenses                                     | Functional |
| TC-03-18  | Monetary values are returned without formatting                                | Functional |

---

### US-04: Expense Summary by Period

| ID        | Test Condition                                                                 | Type       |
|-----------|---------------------------------------------------------------------------------|------------|
| TC-04-01  | Summary by year returns totals per category                                    | Functional |
| TC-04-02  | Summary by year and month returns totals                                       | Functional |
| TC-04-03  | Summary includes overall total                                                 | Functional |
| TC-04-04  | Empty categories are returned with zero                                        | Functional |
| TC-04-05  | Filter by category returns correct result                                      | Functional |
| TC-04-07  | No filter returns all categories                                               | Functional |
| TC-04-08  | Missing year is rejected                                                       | Functional |
| TC-04-09  | Invalid month is rejected                                                      | Functional |
| TC-04-10  | Future year is rejected                                                        | Functional |
| TC-04-11  | Values returned without formatting                                             | Functional |

---

### US-05: Change Password

| ID        | Test Condition                                                                 | Type       |
|-----------|---------------------------------------------------------------------------------|------------|
| TC-05-01  | Password change with valid auth token and correct current password succeeds    | Functional |
| TC-05-02  | Password change without authentication token is rejected                       | Functional |
| TC-05-03  | Password change with incorrect current password is rejected                    | Functional |
| TC-05-04  | Password change with too-short new password is rejected                        | Functional |
| TC-05-05  | Password change without required fields is rejected                            | Functional |

---

### US-06: Password Recovery via Email

| ID        | Test Condition                                                                 | Type       |
|-----------|---------------------------------------------------------------------------------|------------|
| TC-06-01  | Forgot-password with a registered email triggers a reset email                 | Functional |
| TC-06-02  | Forgot-password with an unregistered email returns the same message (no enumeration) | Functional |
| TC-06-03  | Reset email is not sent when the email is not registered                       | Functional |
| TC-06-04  | Reset link contains a JWT with `purpose=reset` claim                           | Functional |
| TC-06-05  | Password reset with a valid token succeeds                                     | Functional |
| TC-06-06  | Login with the new password succeeds after a successful reset                  | Functional |
| TC-06-07  | Login with the old password fails after a successful reset                     | Functional |
| TC-06-08  | Reset with an expired token is rejected                                        | Functional |
| TC-06-09  | Reset with a token carrying the wrong purpose is rejected                      | Functional |
| TC-06-10  | Reset with a malformed token is rejected                                       | Functional |
| TC-06-11  | Reset without the new password field is rejected                               | Functional |
| TC-06-12  | New password shorter than 8 characters is rejected                             | Functional |
| TC-06-13  | New password longer than 20 characters is rejected                             | Functional |

---

### US-UI: Mobile Responsiveness

| ID        | Test Condition                                                                 | Type       |
|-----------|---------------------------------------------------------------------------------|------------|
| TC-UI-01  | Sidebar collapses to icon-only strip (≤52 px) on mobile viewport (390×844)     | Functional |
| TC-UI-02  | Navigation links remain accessible as icons on mobile                          | Functional |
| TC-UI-03  | Navigating between pages via icon links works correctly on mobile              | Functional |
| TC-UI-04  | Page does not produce horizontal overflow on mobile viewport                   | Functional |
| TC-UI-05  | Full sidebar with text labels is shown on desktop viewport (≥1280 px)          | Functional |

---

## 4. Exploratory Testing Missions

### 4.1. Explore the User Isolation functionality  
Using the "Follow the Data" heuristic  
To discover whether a user can access, edit, or delete another user's expenses  

---

### 4.2. Explore the Authorization functionality (Expenses)  
Using the "Opposite Approach" heuristic  
To discover whether it is possible to access protected endpoints without JWT or with an invalid/expired token  

---

### 4.3. Explore the JWT Authentication functionality  
Using the "Interruptions" heuristic  
To discover the API behavior when the token expires during critical operations (e.g., creating or editing expenses)  

---

### 4.4. Explore expense creation  
Using the "Data Type Attacks" heuristic  
To discover how the system handles invalid values (e.g., negative values, invalid dates, nonexistent categories)  

---

### 4.5. Explore the Summary functionality (`/expenses/summary`)  
Using the "Follow the Data" heuristic  
To discover whether category totals correctly reflect the data after multiple CRUD operations  

---

### 4.6. Explore the Password Recovery flow  
Using the "Follow the Data" heuristic  
To discover whether the reset token correctly scopes access (purpose claim, expiry) and whether the old password is invalidated after a successful reset  

---

## 5. Non-Functional Testing

| Type | Test | Expected Result | Status
|------|------|----------------|--------|
| Performance (backend)| Evaluate whether the user registration process works within the appropriate timeframe when 100 users connect simultaneously with tools like k6 | 95th percentile less than 100 ms| TBD            |
| Performance (frontend)  | Evaluate whether the dashboard page/components render within the appropriate timeframe with tools like Lighthouse| The dashboard renders in a timeframe of <= 3s  |TBD
| Accessibility | Evaluate whether the home page has critical issues regarding WCAG  | No critical issues afte running the axe devtools  |TBD


---

## 6. Test Automation

### Test Summary

| User Story | Functional | Non-Functional | Total |
|------------|------------|----------------|--------|
| US-01      | 20         | 0              | 20     |
| US-02      | 8          | 0              | 8      |
| US-03      | 18         | 0              | 18     |
| US-04      | 10         | 0              | 10     |
| US-05      | 5          | 0              | 5      |
| US-06      | 13         | 0              | 13     |
| US-UI      | 5          | 0              | 5      |
| **Total**  | **79**     | **0**          | **79** |

---

### Test Pyramid Distribution
 
> The 79 test conditions above represent the **design intent** (one condition per behaviour). The diagram below reflects **implemented tests** across all layers — each condition may generate multiple test cases, and lower layers add boundary and edge-case coverage not captured in the conditions table.

```
            ┌─────────┐
            │   E2E   │  30 tests · 7%
      ┌─────┴─────────┴─────┐
      │  Integration + API  │  80 tests · 18%
┌─────┴─────────────────────┴─────┐
│     Unit Backend + Frontend     │  328 tests · 75%
└─────────────────────────────────┘
              Total: 438 tests
```
 
---

## 7. Test Data Mapping

| Data / Scenario                       | Owner  | Status      |
|---------------------------------------|--------|-------------|
| Valid registration cases (multiple)           | Rafael | Implemented |
| Invalid registration cases (validations)      | Rafael | Implemented |
| Valid login flow (primary user)               | Rafael | Implemented |
| Expenses seed data for summary tests          | Rafael | Implemented |
| Valid expense payloads (fuel & non-fuel)      | Rafael | Implemented |
| Invalid expense cases (validations)           | Rafael | Implemented |
| Change password — valid and invalid scenarios | Rafael | Implemented |
| Password recovery — forgot + reset cycle      | Rafael | Implemented |
| Password recovery — forgot + reset cycle      | Rafael | Implemented |

---

## 8. Known Defects

| ID | Description                                                                 | Layer              |
|----|------------------------------------------------------------------------------|--------------------|
| 1  | Success message does not disappear automatically                            | Frontend           |
| 2  | Incorrect error message for invalid password                                | Backend / Frontend |
| 3  | "Create Expense" button enabled without category                            | Frontend           |
| 4  | Session expired banner does not disappear                                   | Frontend           |
| 5  | Expense table columns misaligned                                            | Frontend           | Fixed — overflow-x scroll + mobile column widths (PR #25) |
| 6  | Deprecated "description" column still visible                               | Frontend           |

---
