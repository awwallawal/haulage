### Story 1.4: User Deactivation (Super Admin)

**Status:** Approved

---

### Story

**As a** Super Admin,
**I want** to deactivate a Manufacturer account,
**so that** I can revoke their access while preserving their data for auditing.

---

### Acceptance Criteria

1.  A user management dashboard is available to users with the 'Super Admin' role.
2.  The dashboard lists Manufacturer accounts and their current status (e.g., 'Active', 'Inactive').
3.  The Super Admin can initiate a "deactivate" action for any active Manufacturer.
4.  A confirmation dialog is shown to prevent accidental deactivation.
5.  Upon confirmation, the user's record in the database is updated to an 'inactive' status (this is a soft delete).
6.  The user's data (profile, vehicles, payments, etc.) is NOT deleted from the system.
7.  A user with an 'inactive' status is prevented from logging into the application.
8.  The user management dashboard reflects the updated 'Inactive' status after the action is complete.

---

### Tasks / Subtasks

-   [ ] **Task 1: Create Admin User Management UI (AC: #1, #2, #3)**
    -   [ ] Subtask 1.1: Create a new page component for the user management dashboard, accessible only to the 'Super Admin' role.
    -   [ ] Subtask 1.2: Implement an API call to fetch and display a list of all manufacturers and their statuses.
    -   [ ] Subtask 1.3: Add a "Deactivate" button next to each active manufacturer.
-   [ ] **Task 2: Implement Backend Deactivation Logic (AC: #5, #6)**
    -   [ ] Subtask 2.1: Create a new API endpoint: `PUT /api/admin/users/{userId}/status`.
    -   [ ] Subtask 2.2: Secure the endpoint so it is only accessible by users with the 'Super Admin' role.
    -   [ ] Subtask 2.3: The endpoint should accept a new status (e.g., 'inactive') in the request body.
    -   [ ] Subtask 2.4: Implement the logic to update the target user's status field in the database.
-   [ ] **Task 3: Connect UI to Backend (AC: #4, #8)**
    -   [ ] Subtask 3.1: On "Deactivate" button click, display a confirmation modal.
    -   [ ] Subtask 3.2: On confirmation, call the API endpoint from Subtask 2.1.
    -   [ ] Subtask 3.3: On a successful API response, refresh the user list in the UI to show the new status.
-   [ ] **Task 4: Enforce Inactive Status (AC: #7)**
    -   [ ] Subtask 4.1: Modify the `POST /api/auth/login` endpoint to check for the user's status and reject login attempts if the status is 'inactive'.

---

### Dev Notes

-   **Soft Delete Pattern:** This is a critical requirement. Deactivation must be a "soft delete" by changing a `status` column on the `User` model. No data should be permanently deleted. This is for compliance and auditing.
-   **Authorization:** This story introduces the first `Super Admin` protected feature. The RBAC mechanisms (frontend route guards and backend middleware) established in Story 1.3 must be used to secure both the UI and the API.
-   **API Endpoint Design:** A `PUT` or `PATCH` request to a resource that updates its state is RESTful. For example: `PUT /api/admin/users/{userId}/status` with a body of `{ "status": "inactive" }`.

#### Testing

-   **Unit Tests:**
    -   Test that the deactivation API endpoint is correctly protected by the Super Admin role guard.
    -   Test that the login endpoint correctly rejects users with an 'inactive' status.
-   **E2E Tests:**
    -   Log in as a non-admin user and verify they cannot access the user management page.
    -   Log in as a Super Admin, deactivate a user, and confirm the UI updates.
    -   Attempt to log in as the newly deactivated user and assert that login fails.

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