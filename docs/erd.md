# Proposed entity relationship diagram

This planning diagram uses the entities and fields named in the ShopBook brief. It is a Week 1 design artifact; implementation and schema migrations are not part of this week's scope.

```mermaid
erDiagram
    USERS {
        bigint id PK
        string name
        string email UK
        string password
        string role
    }
    CATEGORIES {
        bigint id PK
        string name UK
    }
    PRODUCTS {
        bigint id PK
        bigint category_id FK
        string code UK
        string name
        string unit
        decimal buy_price
        decimal sell_price
        decimal min_stock
    }
    CUSTOMERS {
        bigint id PK
        string name
        string phone
    }
    PURCHASES {
        bigint id PK
        bigint user_id FK
        string supplier
        date purchase_date
    }
    PURCHASE_ITEMS {
        bigint id PK
        bigint purchase_id FK
        bigint product_id FK
        decimal quantity
        decimal unit_cost
    }
    SALES {
        bigint id PK
        bigint user_id FK
        bigint customer_id FK
        date sale_date
    }
    SALE_ITEMS {
        bigint id PK
        bigint sale_id FK
        bigint product_id FK
        decimal quantity
        decimal unit_price
    }
    PAYMENTS {
        bigint id PK
        bigint customer_id FK
        bigint user_id FK
        decimal amount
        date payment_date
    }
    STOCK_MOVEMENTS {
        bigint id PK
        bigint product_id FK
        bigint user_id FK
        decimal change_quantity
        string reason
        datetime created_at
    }

    USERS ||--o{ PURCHASES : records
    CATEGORIES ||--o{ PRODUCTS : groups
    PURCHASES ||--|{ PURCHASE_ITEMS : contains
    PRODUCTS ||--o{ PURCHASE_ITEMS : received_as
    USERS ||--o{ SALES : records
    CUSTOMERS o|--o{ SALES : buys_on_credit
    SALES ||--|{ SALE_ITEMS : contains
    PRODUCTS ||--o{ SALE_ITEMS : sold_as
    CUSTOMERS ||--o{ PAYMENTS : makes
    USERS ||--o{ PAYMENTS : records
    PRODUCTS ||--o{ STOCK_MOVEMENTS : has
    USERS ||--o{ STOCK_MOVEMENTS : records
```

## Design notes

- Monetary values use `DECIMAL`, as required by the brief; they should not use floating-point columns.
- Sale item `unit_price` is a snapshot of the price at sale time, preserving historical receipts.
- Customer credit balance is derived from credit sales minus payments. A stored balance, if later introduced, must remain consistent with that calculation.
- Purchase and sale item rows associate a document with its products and quantities. Stock movement rows provide an auditable history of quantity changes.
- The brief does not specify supplier contacts, payment allocation, or sale payment details. Those details need supervisor clarification before they are added to the schema.
