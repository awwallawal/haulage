## 2. High Level Architecture

### Technical Summary

The architecture is for a modern PWA. The frontend is a React SPA served by Vercel. The backend consists of Node.js/Express services on Render, using a MongoDB database. Communication is via a REST API. The architecture is designed for scalability, security, and an efficient development workflow.

### Platform and Infrastructure

*   **Platform:** Vercel (Frontend) & Render (Backend).
*   **Rationale:** This combination offers an exceptional developer experience, seamless CI/CD, automatic scaling, and managed infrastructure, reducing operational overhead.
*   **Key Services:** Vercel (Frontend, CDN), Render (Backend Services, Managed MongoDB).

### Repository Structure

*   **Structure:** Monorepo, managed with npm workspaces.
*   **Rationale:** Simplifies dependency management and allows for easy code sharing (e.g., types) between the frontend and backend.

### Architecture Diagram

```mermaid
graph TD
    subgraph User
        U[User's Browser]
    end

    subgraph Internet
        U -- HTTPS --> Vercel[Vercel CDN/Edge];
        Vercel -- Serves React App --> U;
        U -- API Calls --> API[Render API Gateway];
    end

    subgraph Render Cloud
        API --> B_Auth[Auth Service];
        API --> B_Payment[Payment Service];
        API -- Reads/Writes --> DB[(MongoDB Database)];
        B_Payment -- Calls --> Ext_PG[Payment Gateway API];
    end

    subgraph External Services
        Ext_PG;
    end
```

### Architectural Patterns

*   **Component-Based UI:** Reusable React components with MUI.
*   **Serverless/Managed Platform:** Using Vercel and Render to abstract away infrastructure management.
*   **API Gateway:** A single, unified entry point for all backend services.
*   **Repository Pattern (Backend):** Decouples business logic from data access logic.