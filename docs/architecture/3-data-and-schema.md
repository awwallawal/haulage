## 4. Data Models & Schema

Core models include `User`, `ManufacturerProfile`, `VehicleType`, `Vehicle`, `Payment`, and `Penalty`. The design uses separate profile models for different user types and soft-deletion (`Archived` status) for `Vehicle` and `ManufacturerProfile` records to maintain data integrity.

### Database Schema (MongoDB)

Defined as a set of MongoDB collections (`users`, `vehicles`, etc.) with critical indexes specified for performance (e.g., unique index on `users.email` and `vehicles.licensePlate`).