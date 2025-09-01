# Source Tree and Repository Structure

This document defines the project's repository and source code structure, as outlined in the main architecture document.

## Repository Structure

*   **Structure:** Monorepo, managed with npm workspaces.
*   **Rationale:** Simplifies dependency management and allows for easy code sharing (e.g., types) between the frontend and backend.

## Unified Project Structure

A monorepo managed by npm workspaces will be used with the following high-level structure:

```
/
├── apps/
│   ├── web-app/         # The React frontend application
│   └── api/             # The Express.js backend services
├── packages/
│   ├── shared-types/    # TypeScript types shared between front/backend
│   └── ui-components/   # Shared React components (optional)
└── package.json         # Root package.json for managing workspaces
```

## Frontend Component Structure

*   **Organization:** Components will be organized by feature or domain.
*   **Example:** `/apps/web-app/src/features/fleet/components/VehicleCard.tsx`

## Backend Module Structure

*   **Pattern:** The backend will follow the Controller-Service-Repository pattern.
*   **Example:**
    *   `apps/api/src/features/auth/auth.controller.ts`
    *   `apps/api/src/features/auth/auth.service.ts`
    *   `apps/api/src/features/auth/auth.repository.ts`