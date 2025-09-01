# Haulage Fee Collection Fullstack Architecture Document

**Version: 1.0**

## 1. Introduction

This document outlines the complete fullstack architecture for the Haulage Fee Collection Modernization project. It serves as the single source of truth for development, ensuring consistency across the entire technology stack.

*   **Starter Template:** N/A - This is a greenfield project.

### Change Log

| Date       | Version | Description                |
| :--------- | :------ | :------------------------- |
| 2025-08-31 | 1.0     | Initial Architecture Draft |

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

## 3. Tech Stack

| Category         | Technology               | Rationale                                       |
| :--------------- | :----------------------- | :---------------------------------------------- |
| Frontend         | React, TypeScript, MUI   | Modern, type-safe, and efficient UI development.  |
| State Management | Zustand                  | Simple and powerful global state management.      |
| Backend          | Node.js, Express, TypeScript | High-performance, type-safe API development.      |
| Database         | MongoDB                  | Flexible NoSQL database that pairs well with TS.  |
| Payments         | Paystack or Flutterwave  | Reliable, secure payment processing for the region. |
| Testing          | Jest, RTL, Supertest, Playwright | Comprehensive testing across the entire stack.    |
| Build & Deploy   | Vite, Vercel, Render, GitHub Actions | Fast development and automated, safe deployments.  |

## 4. Data Models

Core models include `User`, `ManufacturerProfile`, `VehicleType`, `Vehicle`, `Payment`, and `Penalty`. The design uses separate profile models for different user types and soft-deletion (`Archived` status) for `Vehicle` and `ManufacturerProfile` records to maintain data integrity.

## 5. API Specification

A versioned REST API (`/api/v1`) specified with OpenAPI 3.0. All protected routes require a JWT Bearer Token. The spec defines all resources, endpoints, and request/response schemas.

## 6. Components

The system is broken into logical components:
*   **Frontend Application:** The React SPA.
*   **Backend Services:** `Auth Service`, `Fleet Service`, `Payment Service`, and `Compliance Service`, each with a single responsibility.

## 7. External APIs

The primary external integration is with the chosen **Payment Gateway (Paystack or Flutterwave)** for secure payment processing.

## 8. Core Workflows

Sequence diagrams define key interactions, such as the **Successful Online Payment** flow and the **Verification and Penalty** flow, showing clear separation of concerns between components.

## 9. Database Schema

Defined as a set of MongoDB collections (`users`, `vehicles`, etc.) with critical indexes specified for performance (e.g., unique index on `users.email` and `vehicles.licensePlate`).

## 10. Frontend Architecture

*   **Component Structure:** Organized by feature/domain (e.g., `/features/fleet/`).
*   **State Management:** Zustand stores organized by domain (e.g., `useAuthStore`).
*   **Routing:** React Router with protected routes for authenticated users.
*   **Services Layer:** A dedicated layer to abstract all API calls, keeping components clean.

## 11. Backend Architecture

*   **Pattern:** Controller-Service-Repository pattern to separate concerns.
*   **Authentication:** Handled via JWT and RBAC middleware in Express.

## 12. Unified Project Structure

A monorepo managed by npm workspaces with a clear `apps` and `packages` structure to facilitate code sharing, especially for `shared-types`.

## 13. Development Workflow

A streamlined local setup (`npm install`, `npm run dev`) and clearly defined environment variables for frontend and backend.

## 14. Deployment Architecture

Automated CI/CD using GitHub Actions. The pipeline will lint, test, and build the code before deploying the frontend to Vercel and the backend to Render. The `staging` branch deploys to a testing environment, and the `main` branch deploys to production.
