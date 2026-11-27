# Inventory & Sales Management API

A planned backend API for two small retail stores that share a product catalog while tracking physical stock separately. The design prioritizes simplicity, maintainability, data integrity, and iterative development.

## Current status

This project is in the design phase. No application features have been implemented. These documents describe requirements and proposed designs; there is no runnable application or setup procedure yet.

## Scope

The MVP will support a shared product catalog with optional barcodes, separate listings for active and soft-deleted products, and explicit product reactivation. Stock is tracked per store and can be replenished or set to a specified quantity. A missing stock row represents zero stock. Manual stock adjustments do not affect revenue.

Multi-product sales may draw stock from either store and use the catalog price or an optional unit price override per line. Only active products can be sold. Full and partial refunds use the original charged price and restore stock at the receiving store, including for soft-deleted products. Reactivation is a separate user action.

Historical sales and refunds will be preserved. Sales, refunds, and stock changes must be atomic and concurrency-safe. Sales and revenue reporting are a later milestone.

Authentication, authorization, payment processing, fiscal receipt integration, a frontend, formal inter-store transfers, and Docker are outside the MVP. The planned unauthenticated API is intended for a controlled demo, not production deployment.

## Planned technology stack and architecture

- C# and ASP.NET Core Web API on .NET 10 LTS.
- Entity Framework Core with Npgsql and PostgreSQL.
- OpenAPI/Swagger for API documentation.
- xUnit for automated tests; Git/GitHub for version control.
- Docker may be considered after the MVP.

Proposed initial request flow:

```text
Client -> Controller -> Service -> EF Core -> PostgreSQL
```

Controllers will handle HTTP concerns, services will enforce business rules and coordinate operations, and EF Core will provide persistence. Add abstractions only when a concrete need emerges. Microservices, CQRS, and Kubernetes are outside the initial architecture.

## Design documents

- [Requirements](docs/requirements.md): functional scope, business rules, and nonfunctional requirements.
- [Domain model](docs/domain-model.md): conceptual responsibilities and relationships.
- [Database design](docs/database-design.md): proposed relational schema, constraints, consistency risks, and open decisions.

## Roadmap

| Milestone | Planned outcome |
| --- | --- |
| 1. Requirements and design | Review requirements, domain model, database design, and unresolved decisions. Current phase. |
| 2. Persistence and basic endpoints | Scaffold the project, configure EF Core and PostgreSQL, and implement catalog lifecycle, replenishment, and manual stock adjustment with concurrency safeguards. |
| 3. Sales and refunds | Implement sales, refunds, atomic transactions, and concurrency control. |
| 4. Validation and demo | Add automated tests, refactor, complete API documentation, and prepare a demo. Add reporting if time permits. |

Implementation details and operational setup will be documented when they exist.
