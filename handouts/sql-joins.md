---
publish: true
title: SQL Joins
section: SQL
order: 5
---

# SQL Joins

A **join** puts rows from two tables side by side, matching them on a key. This page shows what each kind of join gives back, with two tiny tables whose rows all fit on the screen.

The examples run on the `join_demo` database: run [join-demo-setup.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/joins/join-demo-setup.sql) once to make it (the whole file: the blue **⚡ Run** button).

## 1. Two tables

**`customers`**

| customer_id | name |
|---|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Carol |

**`orders`**

| order_id | customer_id | item |
|---|---|---|
| 201 | 1 | Book |
| 202 | 1 | Pen |
| 203 | 4 | Keyboard |

Look closely: Alice has **two** orders. Bob and Carol have **none**. Order 203 is for customer **4**, who isn't in `customers`. (A real database would stop that with a foreign key. Here it shows what each join does.)

## 2. INNER JOIN: only the rows that match

```sql
SELECT order_id, item, orders.customer_id, name
FROM orders
INNER JOIN customers
    ON orders.customer_id = customers.customer_id;
```

| order_id | item | customer_id | name |
|---|---|---|---|
| 201 | Book | 1 | Alice |
| 202 | Pen | 1 | Alice |

- **Start `FROM` the table your rows are about.** Each row here is an **order**, with its customer's name, so `orders` comes first. The workbook does the same: `FROM employee JOIN pay_grade` (p. 77), `FROM order JOIN customer` (p. 78).
- **`ON`** says which rows match: an order's `customer_id` equals a customer's ID.
- **Alice appears twice**: one row per order. A join can repeat a row.
- **Order 203 is left out**: its customer 4 doesn't exist. **Bob and Carol** are left out too: they have no orders.

> [!TIP] Name the table when a column is in both
> `customer_id` is in both tables, so the `SELECT` says `orders.customer_id`. Plain `customer_id` gives `Error Code: 1052 ... is ambiguous`.

## 3. JOIN means INNER JOIN

Leave out the word `INNER` and you get the same join:

```sql
SELECT order_id, item, orders.customer_id, name
FROM orders
JOIN customers
    ON orders.customer_id = customers.customer_id;
```

Same two rows. The workbook writes it both ways.

## 4. LEFT JOIN: every row from the left table

The **left** table is the one after `FROM`. Every one of its rows comes back, matched or not. "Every order, with its customer if there is one":

```sql
SELECT order_id, item, orders.customer_id, name
FROM orders
LEFT JOIN customers
    ON orders.customer_id = customers.customer_id;
```

| order_id | item | customer_id | name |
|---|---|---|---|
| 201 | Book | 1 | Alice |
| 202 | Pen | 1 | Alice |
| 203 | Keyboard | 4 | NULL |

Order 203 is back. Its customer 4 doesn't exist, so `name` is **NULL** (no value). It's the workbook's p. 81 example: every order, even the ones with no customer.

> [!TIP] Which table goes first?
> The one your question is about: **every order** → `FROM orders`. **Every customer** → `FROM customers` (see [section 6](#_6-using-a-left-join-to-find-what-s-missing)). With a LEFT JOIN, that first table is the one that keeps all its rows.

## 5. The defaults

| You write | It means |
|---|---|
| `JOIN` | `INNER JOIN` |
| `LEFT JOIN` | `LEFT OUTER JOIN` |

- **SQL assumes inner.** You only get a LEFT join if you write `LEFT`.
- **The word `OUTER` is optional;** it changes nothing.
- **`FULL OUTER JOIN`** (every row from both tables) exists in other databases, but **MySQL doesn't have it**.

> [!NOTE] What about RIGHT JOIN?
> You'll see it on p. 80 and in the DataLemur picture. It keeps every row of the **second** table instead of the first. You never need it: swap the two tables and write a LEFT JOIN. We only use LEFT.

## 6. Using a LEFT JOIN to find what's missing

"Which customers have never ordered?" This question is about **customers**, so customers go first. Keep every customer with a LEFT JOIN, then keep only the rows where the order side is NULL:

```sql
SELECT customers.customer_id, name
FROM customers
LEFT JOIN orders
    ON customers.customer_id = orders.customer_id
WHERE orders.order_id IS NULL;
```

| customer_id | name |
|---|---|
| 2 | Bob |
| 3 | Carol |

The same idea works on Northwind: which customers have no orders, which products were never ordered.

## 7. More than two tables

Add one `JOIN ... ON` per table. Each product with its category and its supplier, on Northwind:

```sql
SELECT ProductName, CategoryName, suppliers.CompanyName
FROM products
JOIN categories
    ON products.CategoryID = categories.CategoryID
JOIN suppliers
    ON products.SupplierID = suppliers.SupplierID
ORDER BY ProductName;
```

Find the connecting columns on the [Northwind diagram](/handouts/mysql-workbench#the-northwind-tables): each line goes from a primary key to a foreign key.

## Stuck?

| Problem | Fix |
|---|---|
| `Column '...' in field list is ambiguous` | That column is in both tables. Put the table name in front: `orders.customer_id`. |
| Way too many rows (thousands) | The `ON` is missing or wrong, so every row matched every row. Check it joins a primary key to its foreign key. |
| Fewer rows than you expected | An inner join drops rows with no match. Need them? Use a LEFT JOIN. |
| `` `order details` `` gives an error | It has a space: wrap it in backticks. |
| Joining orders to shippers finds nothing | The columns are named differently: `orders.ShipVia = shippers.ShipperID`. |

## More

- [A Visual Explanation of SQL Joins](https://blog.codinghorror.com/a-visual-explanation-of-sql-joins/) (Coding Horror)
- [SQL Joins Explained](https://www.acuitytraining.co.uk/news-tips/introduction-sql-joins/) (Acuity Training)
- [SQL Joins infographic](https://datalemur.com/blog/sql-joins-infographics) (DataLemur, from the workbook, p. 83)
