## 10. Frontend Architecture

*   **Component Structure:** Organized by feature/domain (e.g., `/features/fleet/`).
*   **State Management:** Zustand stores organized by domain (e.g., `useAuthStore`).
*   **Routing:** React Router with protected routes for authenticated users.
*   **Services Layer:** A dedicated layer to abstract all API calls, keeping components clean.

## 11. Backend Architecture

*   **Pattern:** Controller-Service-Repository pattern to separate concerns.
*   **Authentication:** Handled via JWT and RBAC middleware in Express.