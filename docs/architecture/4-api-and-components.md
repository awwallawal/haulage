## 5. API Specification

A versioned REST API (`/api/v1`) specified with OpenAPI 3.0. All protected routes require a JWT Bearer Token. The spec defines all resources, endpoints, and request/response schemas.

## 6. Components

The system is broken into logical components:
*   **Frontend Application:** The React SPA.
*   **Backend Services:** `Auth Service`, `Fleet Service`, `Payment Service`, and `Compliance Service`, each with a single responsibility.

## 7. External APIs

The primary external integration is with the chosen **Payment Gateway (Paystack or Flutterwave)** for secure payment processing.