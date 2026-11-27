# Domain model

Status: proposed conceptual model. This document describes business responsibilities and associations; column types, keys, and persistence constraints are in the [database design](database-design.md).

## Concepts and responsibilities

Domain entities and their C# classes use singular PascalCase. PostgreSQL tables use plural snake_case. The relational design lists the full mapping. [Database design](database-design.md#relational-schema)

| Concept | Responsibility |
| --- | --- |
| Product | A stable shared catalog entry with a name, an optional unique barcode, a default catalog unit price, and a soft-deletion state. |
| Store | A physical retail location that can record sales, supply stock, and receive refunds. |
| StockItem | The physical quantity of one product at one store. An absent stock entry represents zero stock. |
| Sale | A recorded purchase at a store, grouping its purchased product lines and recording time. |
| SaleItem | A purchased quantity of a product, the actual charged unit price, and its physical source store. |
| Refund | A return against one original sale, grouped by receiving store and recording time. |
| RefundItem | A returned quantity against a specific original sale line. |

## Relationships and multiplicities

- A product and a store can each have zero or more stock entries. Every stock entry concerns exactly one product and one store.
- A store records zero or more sales; every sale is recorded by exactly one store.
- A completed sale contains one or more sale lines. Every line belongs to exactly one sale and refers to exactly one product and one source store.
- A sale may have zero or more refunds; every refund concerns exactly one sale and is received by exactly one store.
- A completed refund contains one or more refund lines. Every refund line belongs to exactly one refund and refers to exactly one original sale line.
- An original sale line may have zero or more refund lines over time, subject to its purchased quantity.

```mermaid
classDiagram
    class Product {
        name
        optionalBarcode
        defaultCatalogUnitPrice
        isDeleted
    }
    class Store {
        name
    }
    class StockItem {
        quantity
    }
    class Sale {
        recordedAt
    }
    class SaleItem {
        quantity
        chargedUnitPrice
    }
    class Refund {
        recordedAt
    }
    class RefundItem {
        quantity
    }

    Product "1" -- "0..*" StockItem : has stock entries
    Store "1" -- "0..*" StockItem : holds
    Store "1" -- "0..*" Sale : records
    Sale "1" -- "1..*" SaleItem : contains
    Product "1" -- "0..*" SaleItem : identifies purchased product
    Store "1" -- "0..*" SaleItem : supplies
    Sale "1" -- "0..*" Refund : has refunds
    Store "1" -- "0..*" Refund : receives
    Refund "1" -- "1..*" RefundItem : contains
    SaleItem "1" -- "0..*" RefundItem : original line for
```

## Behavioral interpretation

The recording store, physical source store, and refund receiving store have different responsibilities. For example, Store A can record a sale supplied by Store B; a subsequent refund received at Store A increases Store A's stock.

Proposed decision: each sale line has one source store. If a product is supplied by both stores, represent it with separate lines. Refund lines identify those original lines rather than only the product, preserving the relevant purchased quantity and original price.

A sale line uses the current default catalog price unless the user supplies a unit price override. The backend validates and records the actual charged unit price on the line. An override leaves the catalog price unchanged. Refunds use the immutable charged unit price, even after catalog price changes. Multiple refunds are permitted up to the original purchased quantity for each line of the original sale.

Soft-deleted products are excluded from normal listings, search, and new sales. They can be listed separately and explicitly reactivated. Historical sales and refunds retain their product references. Refunds of these products remain valid and restore stock at the receiving store without reactivating the product. A name correction preserves product identity. Repurposing a record for a different product is prohibited, and historical name and barcode snapshots are outside the current model.

Replenishment, refunds, and manual stock adjustments create stock entries as needed. Once created, an entry is retained at zero quantity. A manual adjustment sets the physical quantity at one store independently of sales and refunds. It requires concurrency safeguards and has no effect on revenue.

Sale totals, refund totals, combined stock, and remaining refundable quantities are derived views of these concepts.

The minimum of one line describes a valid completed sale or refund. Services must enforce this rule; relational foreign keys alone cannot require a parent to have children.
