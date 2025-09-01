### Story 1.3: User Login & Role-Based Access

Status: Approved

---

### Story

**As a** registered user,
**I want** to securely log in,
**so that** I can access my role-specific dashboard.

---

### Acceptance Criteria

1.  A login page is available at the `/login` route.
2.  The login form accepts an email and password.
3.  On successful authentication, the backend returns a JSON Web Token (JWT).
4.  The user's role (e.g., 'manufacturer', 'admin') is included as a claim in the JWT payload.
5.  The frontend stores the JWT securely and uses it for subsequent API requests.
6.  The user is redirected to the appropriate dashboard page for their role after login.
7.  If authentication fails, a generic "Invalid email or password" error message is displayed.
8.  A logout mechanism exists that clears the JWT from the client and redirects to a public page.
9.  Protected routes (e.g., `/dashboard`) are inaccessible to unauthenticated users.

---

### Tasks / Subtasks

-   [ ] **Task 1: Create Login UI (AC: #1, #2)**
    -   [ ] Subtask 1.1: Create a page component for the `/login` route.
    -   [ ] Subtask 1.2: Build the login form with email and password fields.
-   [ ] **Task 2: Implement Backend Login Endpoint (AC: #3, #4, #7)**
    -   [ ] Subtask 2.1: Create the API endpoint: `POST /api/auth/login`.
    -   [ ] Subtask 2.2: Implement logic to find the user by email and verify their password hash using bcrypt.
    -   [ ] Subtask 2.3: If valid, generate a JWT containing `userId` and `role` claims.
    -   [ ] Subtask 2.4: Return the JWT in the response body.
-   [ ] **Task 3: Implement Frontend Authentication Flow (AC: #5, #6, #7)**
    -   [ ] Subtask 3.1: Implement the frontend logic to call the login API.
    -   [ ] Subtask 3.2: On success, store the JWT (e.g., in localStorage) and update the application's auth state.
    -   [ ] Subtask 3.3: Redirect the user based on the role claim in the decoded JWT.
-   [ ] **Task 4: Implement Authorization & Logout (AC: #8, #9)**
    -   [ ] Subtask 4.1: Create a protected route mechanism in the frontend that requires a valid JWT.
    -   [ ] Subtask 4.2: Create a logout button that clears the JWT from storage and redirects the user.
    -   [ ] Subtask 4.3: Implement a backend middleware to verify JWTs on all protected API endpoints.

---

### Dev Notes

-   **Authentication:** This story builds on the identity system created in Story 1.2.
-   **Authorization (RBAC):** The user's `role` claim in the JWT is the foundation for Role-Based Access Control. Frontend and backend logic will use this claim to determine what the user is allowed to see and do.
-   **Security:** To prevent user enumeration, the API must return the same generic error message for both "user not found" and "incorrect password".
-   **State Management:** The frontend will require a global state management solution (e.g., React Context) to manage the user's authentication status and profile across the application.

#### Testing

-   **Unit Tests:** Test the API login logic, including correct password verification and JWT generation.
-   **E2E Tests:**
    -   A user can log in successfully and is redirected.
    -   A user with an incorrect password cannot log in.
    -   An unauthenticated user is redirected from a protected route to the login page.
    -   A logged-in user can successfully log out.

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