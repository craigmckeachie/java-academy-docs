---
publish: true
title: SQL Joins
section: SQL
order: 3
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
SELECT customers.customer_id, name, order_id, item
FROM customers
INNER JOIN orders
    ON customers.customer_id = orders.customer_id;
```

| customer_id | name | order_id | item |
|---|---|---|---|
| 1 | Alice | 201 | Book |
| 1 | Alice | 202 | Pen |

- **`ON`** says which rows match: a customer's ID equals an order's `customer_id`.
- **Alice appears twice**: one row per match. A join can repeat a row.
- **Bob, Carol and order 203 are left out**: nothing matches them.

> [!TIP] Name the table when a column is in both
> `customer_id` is in both tables, so the `SELECT` says `customers.customer_id`. Plain `customer_id` gives `Error Code: 1052 ... is ambiguous`.

## 3. JOIN means INNER JOIN

Leave out the word `INNER` and you get the same join:

```sql
SELECT customers.customer_id, name, order_id, item
FROM customers
JOIN orders
    ON customers.customer_id = orders.customer_id;
```

Same two rows. The workbook writes it both ways.

## 4. LEFT JOIN: every row from the left table

The **left** table is the one after `FROM`. Every one of its rows comes back, matched or not.

```sql
SELECT customers.customer_id, name, order_id, item
FROM customers
LEFT JOIN orders
    ON customers.customer_id = orders.customer_id;
```

| customer_id | name | order_id | item |
|---|---|---|---|
| 1 | Alice | 201 | Book |
| 1 | Alice | 202 | Pen |
| 2 | Bob | NULL | NULL |
| 3 | Carol | NULL | NULL |

Bob and Carol are back. They have no orders, so the order columns are **NULL** (no value).

## 5. RIGHT JOIN: every row from the right table

```sql
SELECT customers.customer_id, name, order_id, item
FROM customers
RIGHT JOIN orders
    ON customers.customer_id = orders.customer_id;
```

| customer_id | name | order_id | item |
|---|---|---|---|
| 1 | Alice | 201 | Book |
| 1 | Alice | 202 | Pen |
| NULL | NULL | 203 | Keyboard |

Every order is here, including 203. Its customer doesn't exist, so the customer columns are NULL.

Most people write LEFT joins: put the table you want every row of first. A RIGHT join is the same LEFT join with the tables swapped.

## 6. The defaults

| You write | It means |
|---|---|
| `JOIN` | `INNER JOIN` |
| `LEFT JOIN` | `LEFT OUTER JOIN` |
| `RIGHT JOIN` | `RIGHT OUTER JOIN` |

- **SQL assumes inner.** You only get LEFT or RIGHT if you write `LEFT` or `RIGHT`.
- **LEFT and RIGHT are outer joins.** The word `OUTER` is optional; it changes nothing.
- **`FULL OUTER JOIN`** (every row from both tables) exists in other databases, but **MySQL doesn't have it**.

## 7. Using a LEFT JOIN to find what's missing

"Which customers have never ordered?" Keep every customer with a LEFT JOIN, then keep only the rows where the order side is NULL:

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

## 8. More than two tables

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
| `Column '...' in field list is ambiguous` | That column is in both tables. Put the table name in front: `customers.customer_id`. |
| Way too many rows (thousands) | The `ON` is missing or wrong, so every row matched every row. Check it joins a primary key to its foreign key. |
| Fewer rows than you expected | An inner join drops rows with no match. Need them? Use a LEFT JOIN. |
| `` `order details` `` gives an error | It has a space: wrap it in backticks. |
| Joining orders to shippers finds nothing | The columns are named differently: `orders.ShipVia = shippers.ShipperID`. |

## More

- [A Visual Explanation of SQL Joins](https://blog.codinghorror.com/a-visual-explanation-of-sql-joins/) (Coding Horror)
- [SQL Joins Explained](https://www.acuitytraining.co.uk/news-tips/introduction-sql-joins/) (Acuity Training)
- [SQL Joins infographic](https://datalemur.com/blog/sql-joins-infographics) (DataLemur, from the workbook, p. 83)
