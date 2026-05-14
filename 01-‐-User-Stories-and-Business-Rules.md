Welcome to the drive-ledger wiki!

# User Stories — Vehicle Expense Manager

---

### US-01: User Registration

**As a** vehicle owner,
**I want to** create an account in the application,
**So that** I can securely store and manage my personal vehicle expense data.

**Acceptance Criteria:**
- [ ] AC1: The user can register by providing a username, email, and password
- [ ] AC2: An error message is returned if the username is already taken
- [ ] AC3: An error message is returned if the email is already registered
- [ ] AC4: An error message is returned if the email format is invalid
- [ ] AC5: An error message is returned if any required field is missing
- [ ] AC6: A success response is returned after successful registration

**Business Rules:**
- BR1: Each username must be unique — duplicate accounts are not allowed
- BR2: Each email must be unique — duplicate email addresses are not allowed
- BR3: Email must be in a valid format (must contain @ and a valid domain)
- BR4: Password must contain at least 8 characters
- BR5: Username must contain at least 3 characters
- BR6: Username must not contain spaces or special characters — only letters, numbers, and underscores are allowed
- BR7: Username must not exceed 50 characters

---

### US-02: User Login

**As a** vehicle owner,
**I want to** log in to the application using my username and password,
**So that** I can securely access my vehicle expense records.

**Acceptance Criteria:**
- [ ] AC1: The user can log in using a registered username and password
- [ ] AC2: An error message is returned when credentials are invalid
- [ ] AC3: A success response with an access token is returned after a successful login
- [ ] AC4: The token must be included in subsequent authenticated requests

---

### US-03: Register and Manage a Vehicle Expense

**As a** vehicle owner,
**I want to** register, update, and delete expenses related to my vehicle,
**So that** I can maintain an accurate and up-to-date record of all costs associated with vehicle usage and maintenance.

**Acceptance Criteria:**
- [ ] AC1: The user can register an expense by providing a date, category, and amount
- [ ] AC2: The system accepts the following expense categories: Fuel, Maintenance, Insurance, Parking, Toll, Tax, Other
- [ ] AC3: For expenses in the Fuel category, the user can optionally provide the number of litres fuelled and the price per litre — when both are provided, the total amount is calculated automatically as litres × price per litre
- [ ] AC4: The system accepts duplicate expense records — two entries with the same date, category, and amount are allowed
- [ ] AC5: The user can update a previously created expense — a success response is returned when the update is applied successfully, and an error response is returned if the expense is not found
- [ ] AC6: The user can delete a previously created expense — a success response is returned when the deletion is applied successfully, and an error response is returned if the expense is not found
- [ ] AC7: A success response is returned after the expense is saved
- [ ] AC8: The registered expense is retrievable after creation

**Business Rules:**
- BR1: The expense amount must be a positive numeric value greater than zero
- BR2: The expense date cannot be set in the future
- BR3: Category must be one of the predefined values — free-text categories are not allowed
- BR4: When litres fuelled and price per litre are both provided for a Fuel expense, the amount field must equal litres × price per litre — manual override is not allowed
- BR5: The API does not perform currency conversion — monetary values are returned as stored, and any formatting or conversion is a client-side responsibility

---

### US-04: List Expenses Summary by Period

**As a** vehicle owner,
**I want to** retrieve a summary of my vehicle expenses broken down by category for a given period,
**So that** I can see how much I spent per expense type — whether I'm looking at a single month or a full year.

**Acceptance Criteria:**
- [ ] AC1: The user can request a summary by providing a year, or a year and month combination
- [ ] AC2: The response includes the total amount spent per category for the requested period
- [ ] AC3: The response includes the overall total for the requested period
- [ ] AC4: Categories with no expenses in the period are returned with a zero value — no category is omitted
- [ ] AC5: The response can optionally be filtered by one or more categories
- [ ] AC6: When no filter is applied, all categories are returned

**Business Rules:**
- BR1: At minimum, the year must be provided — month is optional
- BR2: The API does not perform currency conversion — monetary values are returned as stored, and any formatting or conversion is a client-side responsibility

---

### US-05: Change Password

**As a** registered user,
**I want to** change my account password,
**So that** I can keep my account secure if I suspect it has been compromised or wish to update my credentials.

**Acceptance Criteria:**
- [ ] AC1: The user can change their password by providing their current password and a new password
- [ ] AC2: An error message is returned if the current password is incorrect
- [ ] AC3: An error message is returned if any required field is missing
- [ ] AC4: A success response is returned after the password is successfully changed

**Business Rules:**
- BR1: The current password must be verified before the new password is accepted — the endpoint does not allow password reset without proof of the existing credential
- BR2: The new password must meet the same complexity rules as registration — minimum 8 characters, maximum 20 characters
- BR3: The endpoint requires authentication — a valid Bearer token must be present

---

### US-06: Password Recovery via Email

**As a** registered user,
**I want to** recover access to my account via a password-reset email,
**So that** I can regain access even if I forgot my password, without exposing whether an email is registered.

**Acceptance Criteria:**
- [ ] AC1: The user can request a reset link by providing their email address
- [ ] AC2: The system always returns the same response regardless of whether the email is registered (enumeration prevention)
- [ ] AC3: If the email exists, a time-limited reset link is sent to that address
- [ ] AC4: The reset link contains a signed JWT with `purpose=reset`
- [ ] AC5: The user can reset their password by submitting the token from the email and a new password
- [ ] AC6: Login with the new password succeeds after a successful reset
- [ ] AC7: Login with the old password fails after a successful reset
- [ ] AC8: An error is returned if the reset token is expired or malformed
- [ ] AC9: An error is returned if the reset token has the wrong purpose

**Business Rules:**
- BR1: Reset tokens expire after 15 minutes by default (`RESET_PASSWORD_EXPIRES_IN`)
- BR2: The forgot-password endpoint never reveals whether an email is registered
- BR3: New password must meet the same complexity rules — minimum 8, maximum 20 characters
- BR4: The reset token is a one-use JWT; because JWTs are stateless, a second reset requires a new forgot-password request
- BR5: The reset email is sent via [Resend](https://resend.com) — `RESEND_API_KEY` must be set
