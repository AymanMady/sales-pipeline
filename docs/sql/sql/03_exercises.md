# `sql/03_exercises.sql`

> SQL practice, easiest first.  
> Open a console with `make psql`, or use Adminer at http://localhost:8081  
> Write your own query before reading the solution below it.  
> LEVEL 1 - select and filter

- **Kind**: SQL query
- **Size**: 137 lines, 14 statement(s)

## Upstream dependencies

- table `core.customers`
- table `core.order_items`
- table `core.orders`
- table `core.products`
- table `core.v_sales`
- table `core.v_sales_by_month`

## Steps (CTEs, in order)

1. `ranked`
2. `customer_orders`
