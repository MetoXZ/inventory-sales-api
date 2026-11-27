# Requirements

Status: proposed requirements for a system in the design phase. No functionality is implemented.

## Functional requirements

| ID | Requirement |
| --- | --- |
| FR-01 | Create, update, and soft-delete products in a shared catalog. Support products without barcodes. |
| FR-02 | List active products and search them by barcode or name. Support recording a sale without scanning a barcode. |
| FR-03 | Track and replenish each product's physical stock separately for each store. |
| FR-04 | Display stock availability in both stores and derive combined availability. |
| FR-05 | Record a sale containing multiple product lines at a recording store. |
| FR-06 | Allow each sale line to draw physical stock from a store different from the recording store. |
| FR-07 | Reject a sale containing a soft-deleted product or requesting more than is available at any selected source store. |
| FR-08 | Support full and partial refunds, including multiple refunds against the same sale. |
| FR-09 | Calculate refunds using the actual unit price charged on the original sale line. |
| FR-10 | Reject refund quantities that exceed the remaining refundable quantity of an original sale line. |
| FR-11 | Accept refunds at either store and increase physical stock at the receiving store, including for soft-deleted products. Such refunds leave the product's deletion state unchanged. |
| FR-12 | Preserve historical sales and refunds, including original sale prices. |
| FR-13 | Provide sales and revenue reporting in a later milestone, if time permits. Report definitions remain open. |
| FR-14 | Provide a separate way to list soft-deleted products and explicitly reactivate them, independently of refunds. |
| FR-15 | Allow a manual stock adjustment to set a product's physical quantity at a selected store. Reject negative quantities. |
| FR-16 | Accept an optional unit price override per sale line. Use the current catalog unit price when an override is omitted. |

## Business rules

1. Products belong to one shared catalog; stock belongs to a specific product and store pair.
2. Barcodes are optional strings, preserving leading zeros and nonnumeric characters. Store a missing barcode as NULL and reject empty strings as barcode values. Non-null barcodes must be unique. Multiple products may have no barcode. Barcode reuse after soft deletion remains open.
3. Product prices and stock quantities must be nonnegative. Sale and refund line quantities must be positive integers.
4. Proposed decision: each sale line has exactly one physical source store. Separate lines may represent the same product supplied by different stores.
5. Recording a sale reduces stock at its source stores, not automatically at its recording store. Requests for the same product/source pair must be evaluated together so splitting a quantity across lines cannot bypass availability checks.
6. Each refund belongs to one original sale. Every refund line must reference an original line from that sale.
7. Cumulative refunds for an original sale line must not exceed its purchased quantity, including concurrent requests and repeated lines within one request.
8. A refund restores stock at its receiving store, which may differ from both the recording store and original source store. Create the stock row within the refund transaction if it is missing. Soft deletion does not affect refund eligibility, and refunds never reactivate products.
9. The product price is the default catalog unit price. The backend validates the actual unit price, whether taken from the current catalog price or supplied as an override, including the nonnegative price rule. Store that actual charged price on the sale line and keep it immutable. An override leaves the catalog price unchanged.
10. Derive sale totals as the sum of quantity multiplied by original unit price. Derive refund totals using refund quantities and the referenced original prices. Derive remaining refundable quantities by subtracting all refunded quantities from each purchased quantity.
11. Derive total stock by summing store quantities. Do not persist redundant totals or remaining refundable quantities.
12. A sale and all its stock reductions must succeed or fail together. A refund and all its stock increases must succeed or fail together. Failed operations must leave no partial records or stock changes.
13. Soft deletion retains the product and its historical references, excludes it from normal listings and search, and prevents new sales. A user can explicitly reactivate the product independently of any refund. Preserve historical sales and refunds without physical or cascading deletion.
14. A missing stock row represents zero available stock. Create rows as needed for replenishment, refunds, or manual adjustments. Retain existing rows at zero quantity.
15. A manual stock adjustment sets the quantity to a nonnegative integer. Apply transaction and concurrency safeguards shared with other stock operations. It creates no sales or refunds and contributes nothing to revenue.
16. A product record must keep the same product identity. Name corrections are allowed. Historical name and barcode snapshots are outside the current schema and may be reconsidered later.

## Nonfunctional requirements

- **Integrity:** combine backend validation with database constraints; enforce references, uniqueness, valid quantities, and valid prices.
- **Concurrency:** coordinate sales, refunds, replenishments, and manual adjustments so competing requests cannot silently overwrite stock changes, oversell, or exceed refundable quantities. Apply safeguards from the first stock writes and extend them to sales and refunds.
- **Maintainability:** use the proposed Controller -> Service -> EF Core -> PostgreSQL flow, with clear responsibilities and minimal abstractions.
- **Money and time:** use decimal arithmetic for money and timestamps representing unambiguous instants. Currency, rounding, and local reporting boundaries require review.
- **Validation and errors:** provide consistent API validation and failure responses. Exact HTTP contracts and conflict responses will be designed during implementation.
- **Verification:** use xUnit to verify business rules and database-backed tests where transaction and concurrency behavior matters.
- **Documentation:** provide OpenAPI/Swagger documentation as endpoints are implemented; keep design documents aligned with accepted decisions.
- **Deployment scope:** the unauthenticated MVP is suitable only for a controlled demo. Production deployment requires a separate security and operational scope.

## Outside the MVP

- Authentication and authorization.
- Payment processing and fiscal receipt integration.
- Frontend development and mandatory barcode scanner integration.
- Formal inter-store transfer workflows.
- Docker setup; it remains optional after the MVP.
- Microservices, CQRS, Kubernetes, and speculative infrastructure.
- Stock movement and manual adjustment history, which may be considered later.

Reporting is deferred, rather than a prerequisite for the core MVP. Decisions still needing review are collected in the [database design](database-design.md#unresolved-decisions).
