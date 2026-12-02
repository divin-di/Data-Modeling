# Relational Data Modeling

**SQL · Entity relationships · Transactional schema design**

A coffee-shop order management case study covering customers, menus, orders, inventory, customizations and loyalty information.

## Business requirements

Support multiple items per order, drink customizations, customer loyalty points, inventory tracking and sales reporting.

## Intended entity relationships

```mermaid
erDiagram
 CUSTOMER_INFO ||--o{ ORDERS : places
 ORDERS ||--o{ ORDER_ITEMS : contains
 MENU_ITEMS ||--o{ ORDER_ITEMS : references
 MENU_ITEMS ||--o| INVENTORY : tracks
 ORDER_ITEMS ||--o{ ORDER_ITEM_CUSTOMIZATION : has
 CUSTOMIZATIONS ||--o{ ORDER_ITEM_CUSTOMIZATION : defines
```

This diagram represents intended business cardinalities, not all constraints currently enforced by the SQL.

## Design artifacts

- [SQL DDL](CoffeeShop%20Order%20Management/schema.sql)
- [Original ER diagram](CoffeeShop%20Order%20Management/data-model.png)
- [Model export](CoffeeShop%20Order%20Management/data-model-2025-09-16.json)

| Entity | Grain |
|---|---|
| Customer_Info | One customer |
| Orders | One order |
| Order_Items | One order line |
| Menu_Items | One menu item |
| Inventory | One inventory record per menu item |
| Customizations | One customization option |
| Order_item_Customization | Intended one order-line/customization pair |

## Review and validation

The existing DDL contains an extra foreign key from Orders.order_id to Customer_Info.customer_id. The customer_id foreign key is the intended relationship. The customization bridge also declares each key individually UNIQUE, preventing the intended many-to-many relationship. Retain only composite uniqueness in a future revision.

Review decimal precision, quantity constraints, loyalty history and indexes before deployment. Execute the DDL only in a disposable PostgreSQL-compatible database and test multiple orders per customer, multiple lines per order and multiple customizations per line. These tests have not been executed in this review.

## Roadmap

Correct constraints, add synthetic fixtures and sales queries, and extend the model into a separate analytical star schema if needed.
