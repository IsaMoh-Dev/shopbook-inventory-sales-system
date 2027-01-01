# ShopBook requirements

## Project goal

Build a web system for a small shop to record purchases, sales, and customer credit. Stock should update when purchases and sales are recorded. The owner should be able to review today's sales, profit, low stock, and unpaid credit.

## Roles

| Role | Responsibilities |
| --- | --- |
| Owner | View the business, manage products, prices, staff, and reports. |
| Cashier | Record sales and customer payments. |
| Storekeeper | Record purchases and stock counts. |

## Must-have functional requirements

1. **Sign-in and roles:** provide separate access for owner, cashier, and storekeeper. A cashier must not be able to open owner reports.
2. **Products and categories:** organize products by category and store each product's name, unit, buying price, selling price, and minimum stock. Product codes must be unique.
3. **Purchases:** record goods received from a supplier. A purchase increases stock by the quantity received.
4. **Sales:** sell multiple items in one receipt. Reject a sale if any requested quantity exceeds available stock. Save the sale and its stock changes in one database transaction; both must succeed or both must fail. Copy the sale-time unit price into the sale item so later price changes do not alter old receipts.
5. **Customer credit:** record customers, credit sales, and later payments. A customer's balance must equal credit sales minus payments.
6. **Stock history:** record every stock change with its product, change amount, reason, user, and time. Stock movements must reconcile to current stock.
7. **Owner dashboard:** show today's sales, profit, low stock, and unpaid credit. Dashboard totals must match a hand calculation against demo data.

## Data entities named in the brief

The brief identifies `users`, `products`, `purchases`, `purchase_items`, `sales`, `sale_items`, `customers`, `payments`, and `stock_movements`. A `categories` entity is also included in the proposed model to support the required product categories. The proposed relationships and keys are documented in the [ER diagram](erd.md).

## Main screens

- Sign in
- Dashboard
- Products
- New purchase
- New sale
- Customers and credit
- Reports

## Acceptance checks from the brief

- A cashier who opens reports is denied access.
- Two products cannot share a product code.
- Receiving a purchase increases stock by exactly the received quantity.
- Selling more than available stock is refused.
- Credit balance equals credit sales less payments.
- Stock movement history reconciles to current stock.
- Dashboard figures match a hand calculation using demo data.

## Scope boundaries

Printable receipts, Excel exports, and Amharic/English screens are listed as nice-to-have items. Real payment gateways, tax filing, and several branches are explicitly outside the project. These are recorded here for scope clarity and are not Week 1 implementation tasks.

## Suggested stack

The brief suggests Laravel (PHP), Blade or Vue.js with Tailwind CSS, MySQL or PostgreSQL, and PHPUnit or Pest. The choice should be confirmed with the supervisor before implementation.
