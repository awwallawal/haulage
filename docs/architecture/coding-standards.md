# Coding Standards

This document outlines the coding standards and conventions for the project to ensure code quality, consistency, and maintainability.

## General Principles

*   **Language:** All code will be written in TypeScript.
*   **Clarity:** Code should be clear, concise, and self-documenting where possible. Add comments to explain the *why*, not the *what*.
*   **DRY (Don't Repeat Yourself):** Avoid duplicating code. Use functions, components, and classes to create reusable abstractions.

## Formatting

*   **Tooling:** Prettier will be used for all automatic code formatting. All developers should have the Prettier extension installed in their IDE to format on save.
*   **Configuration:** The `.prettierrc` file in the root of the repository is the single source of truth for formatting rules.

## Linting

*   **Tooling:** ESLint will be used to identify and report on patterns in the code.
*   **Configuration:** The `.eslintrc` file is the source of truth for linting rules. It will be configured with recommended rules for TypeScript, React, and Node.js.
*   **Rule:** Code must have zero ESLint errors before being committed. Warnings should be reviewed and addressed.

## Naming Conventions

*   **Variables & Functions:** Use `camelCase`.
    *   Example: `const userProfile = {};`, `function getUserProfile() {}`
*   **Components (React):** Use `PascalCase`.
    *   Example: `function UserProfileCard() {}`
*   **Files (Components):** Use `PascalCase`.
    *   Example: `UserProfileCard.tsx`
*   **Files (Non-Components):** Use `kebab-case`.
    *   Example: `api-client.ts`, `auth.service.ts`
*   **Interfaces & Types:** Use `PascalCase`.
    *   Example: `interface UserProfile { ... }`

## API Design

*   **Style:** Follow RESTful principles.
*   **Endpoints:** Use plural nouns for resources (e.g., `/users`, `/vehicles`).
*   **Casing:** Use `camelCase` for JSON request and response bodies.

## Testing

*   **Co-location:** Test files should be located next to the file they are testing.
    *   Example: `MyComponent.tsx` and `MyComponent.test.tsx`
*   **Naming:** Test files must end with `.test.ts` or `.test.tsx`.
*   **Structure:** Use the "Arrange, Act, Assert" pattern for structuring tests.