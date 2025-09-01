### Story 1.6: Basic Dashboard Shell

Status: Approved

---

### Story

**As a** logged-in user,
**I want** to see a basic dashboard shell with navigation,
**so that** I have a consistent interface for accessing features.

---

### Acceptance Criteria

1.  A protected route exists at `/dashboard` which is the default page after logging in.
2.  The dashboard has a persistent layout, including a header and a main navigation element (e.g., a sidebar).
3.  The header displays the application logo and a "Logout" button that successfully logs the user out.
4.  The navigation element displays a list of placeholder links relevant to the user's role (e.g., a Manufacturer sees "Dashboard", "Vehicles", "Payments").
5.  The main content area of the dashboard displays a simple "Welcome, [User Name]!" message.
6.  The layout is responsive, and the navigation collapses gracefully on mobile devices (e.g., into a hamburger menu).
7.  Unauthenticated users are redirected to the login page if they attempt to access `/dashboard`.

---

### Tasks / Subtasks

-   [ ] **Task 1: Create Core Layout Components (AC: #2, #3)**
    -   [ ] Subtask 1.1: Create a `DashboardLayout` component that defines the persistent structure (header, sidebar, content area).
    -   [ ] Subtask 1.2: Create a `Header` component containing the logo and a functional Logout button.
    -   [ ] Subtask 1.3: Create a `Sidebar` or `Nav` component.
-   [ ] **Task 2: Implement Dashboard Page and Routing (AC: #1, #5, #7)**
    -   [ ] Subtask 2.1: Create a `DashboardHome` page component to display the welcome message.
    -   [ ] Subtask 2.2: Configure the `/dashboard` route to be protected by the auth guard and render the `DashboardHome` component inside the `DashboardLayout`.
    -   [ ] Subtask 2.3: Fetch the user's name from the auth state to display in the welcome message.
-   [ ] **Task 3: Implement Role-Based Navigation (AC: #4)**
    -   [ ] Subtask 3.1: Define a configuration object or array for navigation links based on user roles.
    -   [ ] Subtask 3.2: The `Sidebar`/`Nav` component should read the user's role from the auth state and render only the appropriate links.
-   [ ] **Task 4: Ensure Responsiveness (AC: #6)**
    -   [ ] Subtask 4.1: Use Tailwind CSS to make the dashboard layout responsive.
    -   [ ] Subtask 4.2: Implement the logic to toggle the visibility of the mobile navigation menu.

---

### Dev Notes

-   **Layout Foundation:** This story creates the primary layout for the entire authenticated user experience. It should be built with composition in mind, allowing different page components to be rendered within the main content area.
-   **State Management:** The user's details (name, role) should be accessed from the global auth state created in previous stories.
-   **Role-Based UI:** This story establishes the fundamental pattern for rendering UI elements based on a user's role, which will be reused extensively.

#### Testing

-   **Component Tests:** Write rendering tests for the `DashboardLayout`, `Header`, and `Sidebar` components.
-   **E2E Tests:**
    -   Verify an unauthenticated user is redirected from `/dashboard` to `/login`.
    -   Log in as a Manufacturer and verify the dashboard loads with the correct welcome message and navigation for that role.
    -   Verify the Logout button in the header works correctly.
    -   Verify the dashboard layout adapts correctly to a mobile viewport.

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