### Story 1.2: User Registration (Manufacturer)

Status: Approved

---

### Story

**As a** new Manufacturer,
**I want** to register my company,
**so that** I can create an account and access the portal.

---

### Acceptance Criteria

1.  A public registration page is available at the `/register` route.
2.  The registration form includes fields for: Company Name, Contact Person Name, Email Address, and Password.
3.  The email address provided must be validated for format and be unique within the system.
4.  The password must enforce complexity rules (e.g., minimum 8 characters, includes uppercase, lowercase, and a number).
5.  On successful submission, a new `User` record and a linked `ManufacturerProfile` record are created in the database.
6.  The new user is automatically logged in and redirected to the main dashboard view.
7.  If registration fails (e.g., email already exists), a clear and user-friendly error message is displayed on the form.
8.  After registration, the user must verify their email address by clicking a link sent to them before they can log in.
8.  After registration, the user must verify their email address by clicking a link sent to them before they can log in.

---

### Tasks / Subtasks

-   [ ] **Task 1: Create Registration UI Components (AC: #1, #2)**
    -   [ ] Subtask 1.1: Create a new page component for the `/register` route.
    -   [ ] Subtask 1.2: Build the registration form using reusable input components.
    -   [ ] Subtask 1.3: Implement client-side validation for input format and password complexity feedback.
-   [ ] **Task 2: Implement Backend Registration Endpoint (AC: #3, #4, #5)**
    -   [ ] Subtask 2.1: Create a new API endpoint: `POST /api/auth/register`.
    -   [ ] Subtask 2.2: Implement backend validation logic for all inputs (especially unique email).
    -   [ ] Subtask 2.3: Use a strong hashing algorithm (e.g., bcrypt) to hash the password before saving.
    -   [ ] Subtask 2.4: Create the `User` and `ManufacturerProfile` records in a single transaction.
-   [ ] **Task 3: Connect Frontend and Backend (AC: #6, #7)**
    -   [ ] Subtask 3.1: Implement the frontend logic to call the registration API on form submission.
    -   [ ] Subtask 3.2: Upon receiving a successful response, store the returned authentication token (JWT) and redirect the user.
    -   [ ] Subtask 3.3: Upon receiving an error response, display the relevant error message near the appropriate form field.
-   [ ] **Task 4: Implement Email Verification (AC: #8)**
    -   [ ] Subtask 4.1: Integrate an email sending service (e.g., SendGrid, Mailgun).
    -   [ ] Subtask 4.2: On successful registration, generate a unique verification token and send a verification email to the user.
    -   [ ] Subtask 4.3: Create a new page and API endpoint to handle the verification link click, activate the user's account, and log them in.
-   [ ] **Task 4: Implement Email Verification (AC: #8)**
    -   [ ] Subtask 4.1: Integrate an email sending service (e.g., SendGrid, Mailgun).
    -   [ ] Subtask 4.2: On successful registration, generate a unique verification token and send a verification email to the user.
    -   [ ] Subtask 4.3: Create a new page and API endpoint to handle the verification link click, activate the user's account, and log them in.

---

### Dev Notes

-   **API Design:** The endpoint `POST /api/auth/register` should accept a JSON body and return a JWT upon success.
-   **Data Models:** This story requires the creation of two linked models as defined in the architecture: `User` (for authentication credentials) and `ManufacturerProfile` (for company-specific data).
-   **Authentication:** The JWT returned upon successful registration will be used as the Bearer token for all subsequent authenticated API calls.
-   **Security:** All user-provided data must be validated on the backend. Passwords must NEVER be stored in plain text.

#### Testing

-   **Unit Tests:** Add unit tests for the backend registration logic, including validation rules and password hashing.
-   **Integration Test:** Write a test to verify that the frontend form correctly calls the backend API and handles both success and error responses.
-   **E2E Test:** Create a Playwright test to simulate a user successfully completing the registration form and landing on the dashboard.

---

### Change Log

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2025-09-01 | 1.0 | Initial draft | Bob (Scrum Master) |

---

### Dev Agent Record
*(This section to be filled by the Dev Agent)*

---

### QA Results
*(This section to be filled by the QA Agent)*