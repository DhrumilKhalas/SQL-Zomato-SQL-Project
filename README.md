# Zomato Customer Analysis with SQL (PostgreSQL)

**12 SQL case-study questions** on a small Zomato-style food delivery dataset in **PostgreSQL**: customer spending, visit frequency, favorite products, the impact of the **Gold membership** program, loyalty points and transaction rankings, solved with joins, nested subqueries and window functions.

## Data

`Data.sql` creates and fills four tables:

| Table | Contents |
|---|---|
| `users` | 3 customers with their signup dates |
| `goldusers_signup` | 2 customers (1 and 3) with their Gold membership start dates |
| `sales` | 16 orders: customer, order date and product |
| `product` | 3 products (p1, p2, p3) with prices (980, 870 and 330 rs) |

## Questions and results

| # | Question | Result |
|---|---|---|
| 1 | Total amount each customer spent | Customer 1: 5,230 rs, customer 3: 4,570 rs, customer 2: 2,510 rs |
| 2 | Days each customer visited | 7, 4 and 5 days for customers 1, 2 and 3 |
| 3 | First product bought by each customer | p1 for all three customers |
| 4 | Most purchased item and how often each customer bought it | p2, bought 7 times in total (3 by customer 1, 1 by customer 2, 3 by customer 3) |
| 5 | Most popular item for each customer | p2 for customers 1 and 3, p3 for customer 2 |
| 6 | First item bought after joining Gold | p3 for customer 1, p2 for customer 3 |
| 7 | Last item bought before joining Gold | p2 for both members |
| 8 | Orders and spending before joining Gold | Customer 1: 5 orders, 4,030 rs; customer 3: 3 orders, 2,720 rs |
| 9 | Zomato points earned per customer, with a different points rate for each product, and the product that earned the most points | Customer 1 earned the most (1,829 points, worth 4,572.5 rs); p2 contributed the most points (3,045) |
| 10 | Points earned in the first year of Gold (5 points per 10 rs) | Customer 3 earned more: 435 points vs 165 for customer 1 |
| 11 | Rank all transactions for each customer | Transactions numbered by date within each customer |
| 12 | Rank transactions during Gold membership, marking non-Gold transactions as "NA" | Gold-period orders ranked, all others labeled "na" |

## SQL techniques used

- **Joins:** inner joins to combine orders with prices, joins with date conditions to split orders before and after Gold signup, and a `LEFT JOIN` to keep non-member orders
- **Window functions:** `RANK() OVER (PARTITION BY ... ORDER BY ...)` for first, last and most frequent purchases and transaction rankings
- **Nested subqueries** that build multi-step calculations, such as the points system in question 9
- **`CASE` expressions** for product-specific points rates and for labeling non-Gold transactions
- **Date arithmetic** with `INTERVAL '1 year'` to find the first year of membership

## How to run

1. Install [PostgreSQL](https://www.postgresql.org/download/) and a client such as pgAdmin or `psql`.
2. Run `Data.sql` to create and fill the tables.
3. Run the queries in `Queries.sql` one at a time.
