---
publish: true
title: SQL Joins
section: SQL
order: 5
---

# SQL Joins

A **join** puts rows from two tables side by side, matching them on a key. This page shows what each kind of join gives back, with two tiny tables whose rows all fit on the screen.

The examples run on a tiny database called `shop`: run [shop-setup.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/joins/shop-setup.sql) once to make it (the whole file: the blue **⚡ Run** button). Start your own file with `USE shop;` and the queries below work as written.

> [!NOTE] One database per file
> Start every `.sql` file with `USE` and the database it works on (`USE shop;` or `USE northwind;`). Then you write just the table names. The dot in `orders.customer_id` means "the `customer_id` column of the `orders` table". It has nothing to do with the database.

## 1. Two tables

<div class="viz"><div class="viz-board"><svg class="vz-svg" viewBox="0 0 640 212" role="img" aria-label="The orders table and the customers table, linked by customer_id" xmlns="http://www.w3.org/2000/svg"><defs><marker id="vz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="vz-arrowhead"/></marker></defs><text x="20" y="56" class="vz-tname vz-b">orders</text><rect x="20" y="64" width="280" height="114" rx="6" class="vz-grid"/><rect x="20" y="64" width="280" height="30" rx="6" class="vz-hd-b"/><text x="62.0" y="84" text-anchor="middle" class="vz-mono vz-hdt vz-b">order_id</text><rect x="104" y="64" width="104" height="114" class="vz-key"/><text x="156.0" y="84" text-anchor="middle" class="vz-mono vz-hdt vz-b vz-keyt">customer_id</text><line x1="104" y1="64" x2="104" y2="178" class="vz-rule"/><text x="254.0" y="84" text-anchor="middle" class="vz-mono vz-hdt vz-b">item</text><line x1="208" y1="64" x2="208" y2="178" class="vz-rule"/><line x1="20" y1="94" x2="300" y2="94" class="vz-rule"/><text x="62.0" y="113" text-anchor="middle" class="vz-mono">201</text><text x="156.0" y="113" text-anchor="middle" class="vz-mono vz-keyt">1</text><text x="254.0" y="113" text-anchor="middle" class="vz-mono">Book</text><line x1="20" y1="122" x2="300" y2="122" class="vz-rule"/><text x="62.0" y="141" text-anchor="middle" class="vz-mono">202</text><text x="156.0" y="141" text-anchor="middle" class="vz-mono vz-keyt">1</text><text x="254.0" y="141" text-anchor="middle" class="vz-mono">Pen</text><line x1="20" y1="150" x2="300" y2="150" class="vz-rule"/><text x="62.0" y="169" text-anchor="middle" class="vz-mono">203</text><text x="156.0" y="169" text-anchor="middle" class="vz-mono vz-keyt">4</text><text x="254.0" y="169" text-anchor="middle" class="vz-mono">Keyboard</text><text x="624" y="56" text-anchor="end" class="vz-tname vz-a">customers</text><rect x="440" y="64" width="184" height="114" rx="6" class="vz-grid"/><rect x="440" y="64" width="184" height="30" rx="6" class="vz-hd-a"/><rect x="440" y="64" width="104" height="114" class="vz-key"/><text x="492.0" y="84" text-anchor="middle" class="vz-mono vz-hdt vz-a vz-keyt">customer_id</text><text x="584.0" y="84" text-anchor="middle" class="vz-mono vz-hdt vz-a">name</text><line x1="544" y1="64" x2="544" y2="178" class="vz-rule"/><line x1="440" y1="94" x2="624" y2="94" class="vz-rule"/><text x="492.0" y="113" text-anchor="middle" class="vz-mono vz-keyt">1</text><text x="584.0" y="113" text-anchor="middle" class="vz-mono">Alice</text><line x1="440" y1="122" x2="624" y2="122" class="vz-rule"/><text x="492.0" y="141" text-anchor="middle" class="vz-mono vz-keyt">2</text><text x="584.0" y="141" text-anchor="middle" class="vz-mono">Bob</text><line x1="440" y1="150" x2="624" y2="150" class="vz-rule"/><text x="492.0" y="169" text-anchor="middle" class="vz-mono vz-keyt">3</text><text x="584.0" y="169" text-anchor="middle" class="vz-mono">Carol</text><path d="M156,64 C156,20 492,20 492,62" class="vz-link" marker-end="url(#vz-arrow)"/><text x="324.0" y="18" text-anchor="middle" class="vz-mono vz-keyt">orders.customer_id = customers.customer_id</text><text x="20" y="200" class="vz-note">foreign key: which customer placed the order</text><text x="440" y="200" class="vz-note">primary key: one per customer</text></svg><div class="vz-caption">The two tables share <code>customer_id</code>. In <code>orders</code> it says which customer placed the order; in <code>customers</code> it is each customer's ID. The <code>ON</code> line matches the two.</div></div></div>

Look closely: Alice has **two** orders. Bob and Carol have **none**. Order 203 is for customer **4**, who isn't in `customers`. (A real database would stop that with a foreign key. Here it shows what each join does.)

## 2. INNER JOIN: only the rows that match

Every join fills in the same pattern (workbook p. 75):

```sql
SELECT column1, column2, ...
FROM table1
INNER JOIN table2
    ON table1.column-name = table2.column-name;
```

| Blank | What goes there | Here |
|---|---|---|
| `table1` | the table your rows are about | `orders` |
| `table2` | the table with the extra columns you want | `customers` |
| `column-name` | the column the two tables share | `customer_id` |

Fill in the blanks, and `table1.column-name = table2.column-name` becomes `orders.customer_id = customers.customer_id`:

```sql
SELECT order_id, item, orders.customer_id, name
FROM orders
INNER JOIN customers
    ON orders.customer_id = customers.customer_id;
```

<div class="viz"><div class="viz-board"><svg class="vz-svg" viewBox="0 0 640 188" role="img" aria-label="Orders 201 and 202 match customer 1, Alice. Order 203 matches no customer. Bob and Carol match no order." xmlns="http://www.w3.org/2000/svg"><defs><marker id="vz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="vz-arrowhead"/></marker></defs><text x="20" y="32" class="vz-tname vz-b">orders</text><rect x="20" y="40" width="280" height="114" rx="6" class="vz-grid"/><rect x="20" y="40" width="280" height="30" rx="6" class="vz-hd-b"/><text x="62.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b">order_id</text><rect x="104" y="40" width="104" height="114" class="vz-key"/><text x="156.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b vz-keyt">customer_id</text><line x1="104" y1="40" x2="104" y2="154" class="vz-rule"/><text x="254.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b">item</text><line x1="208" y1="40" x2="208" y2="154" class="vz-rule"/><line x1="20" y1="70" x2="300" y2="70" class="vz-rule"/><text x="62.0" y="89" text-anchor="middle" class="vz-mono">201</text><text x="156.0" y="89" text-anchor="middle" class="vz-mono vz-keyt">1</text><text x="254.0" y="89" text-anchor="middle" class="vz-mono">Book</text><line x1="20" y1="98" x2="300" y2="98" class="vz-rule"/><text x="62.0" y="117" text-anchor="middle" class="vz-mono">202</text><text x="156.0" y="117" text-anchor="middle" class="vz-mono vz-keyt">1</text><text x="254.0" y="117" text-anchor="middle" class="vz-mono">Pen</text><line x1="20" y1="126" x2="300" y2="126" class="vz-rule"/><text x="62.0" y="145" text-anchor="middle" class="vz-mono">203</text><text x="156.0" y="145" text-anchor="middle" class="vz-mono vz-keyt">4</text><text x="254.0" y="145" text-anchor="middle" class="vz-mono">Keyboard</text><text x="624" y="32" text-anchor="end" class="vz-tname vz-a">customers</text><rect x="440" y="40" width="184" height="114" rx="6" class="vz-grid"/><rect x="440" y="40" width="184" height="30" rx="6" class="vz-hd-a"/><rect x="440" y="40" width="104" height="114" class="vz-key"/><text x="492.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-a vz-keyt">customer_id</text><text x="584.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-a">name</text><line x1="544" y1="40" x2="544" y2="154" class="vz-rule"/><line x1="440" y1="70" x2="624" y2="70" class="vz-rule"/><text x="492.0" y="89" text-anchor="middle" class="vz-mono vz-keyt">1</text><text x="584.0" y="89" text-anchor="middle" class="vz-mono">Alice</text><line x1="440" y1="98" x2="624" y2="98" class="vz-rule"/><text x="492.0" y="117" text-anchor="middle" class="vz-mono vz-fade">2</text><text x="584.0" y="117" text-anchor="middle" class="vz-mono vz-fade">Bob</text><line x1="440" y1="126" x2="624" y2="126" class="vz-rule"/><text x="492.0" y="145" text-anchor="middle" class="vz-mono vz-fade">3</text><text x="584.0" y="145" text-anchor="middle" class="vz-mono vz-fade">Carol</text><line x1="304" y1="84.0" x2="434" y2="84.0" class="vz-link" marker-end="url(#vz-arrow)"/><line x1="304" y1="112.0" x2="434" y2="84.0" class="vz-link" marker-end="url(#vz-arrow)"/><line x1="304" y1="140.0" x2="395" y2="140.0" class="vz-miss"/><text x="408" y="146.0" text-anchor="middle" class="vz-misst vz-big">✕</text><text x="20" y="176" class="vz-note vz-misst">203: no customer 4, no match</text><text x="440" y="176" class="vz-note">Bob and Carol: no orders</text></svg><svg class="vz-svg" viewBox="0 0 640 278" role="img" aria-label="INNER JOIN keeps only the overlap: orders that match a customer" xmlns="http://www.w3.org/2000/svg"><defs><marker id="vz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="vz-arrowhead"/></marker></defs><defs><clipPath id="vz-clip-inner"><circle cx="262" cy="122" r="112"/></clipPath></defs><circle cx="378" cy="122" r="112" clip-path="url(#vz-clip-inner)" class="vz-vfill"/><circle cx="262" cy="122" r="112" class="vz-vb"/><circle cx="378" cy="122" r="112" class="vz-va"/><text x="200" y="116" text-anchor="middle" class="vz-b vz-bold">orders</text><text x="200" y="138" text-anchor="middle" class="vz-note">203</text><text x="440" y="116" text-anchor="middle" class="vz-a vz-bold">customers</text><text x="440" y="138" text-anchor="middle" class="vz-note">Bob, Carol</text><text x="320.0" y="108" text-anchor="middle" class="vz-note">match on</text><text x="320.0" y="126" text-anchor="middle" class="vz-note vz-mono">customer_id</text><text x="320.0" y="148" text-anchor="middle" class="vz-note">201, 202</text><text x="320" y="264" text-anchor="middle" class="vz-bold">INNER JOIN: only the overlap</text></svg><svg class="vz-svg" viewBox="0 0 640 140" role="img" aria-label="Result rows: 201, Book, 1, Alice; 202, Pen, 1, Alice" xmlns="http://www.w3.org/2000/svg"><defs><marker id="vz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="vz-arrowhead"/></marker></defs><text x="70" y="16" class="vz-note"><tspan class="vz-b vz-bold">blue</tspan> columns come from orders, <tspan class="vz-a vz-bold">purple</tspan> from customers</text><rect x="70" y="40" width="416" height="86" rx="6" class="vz-grid"/><rect x="70" y="40" width="96" height="30" class="vz-hd-b"/><text x="118.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b">order_id</text><rect x="166" y="40" width="104" height="30" class="vz-hd-b"/><text x="218.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b">item</text><line x1="166" y1="40" x2="166" y2="126" class="vz-rule"/><rect x="270" y="40" width="120" height="30" class="vz-hd-b"/><text x="330.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b">customer_id</text><line x1="270" y1="40" x2="270" y2="126" class="vz-rule"/><rect x="390" y="40" width="96" height="30" class="vz-hd-a"/><text x="438.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-a">name</text><line x1="390" y1="40" x2="390" y2="126" class="vz-rule"/><line x1="70" y1="70" x2="486" y2="70" class="vz-rule"/><text x="118.0" y="89" text-anchor="middle" class="vz-mono">201</text><text x="218.0" y="89" text-anchor="middle" class="vz-mono">Book</text><text x="330.0" y="89" text-anchor="middle" class="vz-mono">1</text><text x="438.0" y="89" text-anchor="middle" class="vz-mono">Alice</text><line x1="70" y1="98" x2="486" y2="98" class="vz-rule"/><text x="118.0" y="117" text-anchor="middle" class="vz-mono">202</text><text x="218.0" y="117" text-anchor="middle" class="vz-mono">Pen</text><text x="330.0" y="117" text-anchor="middle" class="vz-mono">1</text><text x="438.0" y="117" text-anchor="middle" class="vz-mono">Alice</text></svg><div class="vz-caption">Each order follows its <code>customer_id</code> to a customer. Only rows with a match on both sides come back.</div></div></div>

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

<div class="viz"><div class="viz-board"><svg class="vz-svg" viewBox="0 0 640 278" role="img" aria-label="LEFT JOIN keeps the whole left circle: every order, matched or not" xmlns="http://www.w3.org/2000/svg"><defs><marker id="vz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="vz-arrowhead"/></marker></defs><defs><clipPath id="vz-clip-left"><circle cx="262" cy="122" r="112"/></clipPath></defs><circle cx="262" cy="122" r="112" class="vz-vfill"/><circle cx="262" cy="122" r="112" class="vz-vb"/><circle cx="378" cy="122" r="112" class="vz-va"/><text x="200" y="116" text-anchor="middle" class="vz-b vz-bold">orders</text><text x="200" y="138" text-anchor="middle" class="vz-note">203</text><text x="440" y="116" text-anchor="middle" class="vz-a vz-bold">customers</text><text x="440" y="138" text-anchor="middle" class="vz-note">Bob, Carol</text><text x="320.0" y="108" text-anchor="middle" class="vz-note">match on</text><text x="320.0" y="126" text-anchor="middle" class="vz-note vz-mono">customer_id</text><text x="320.0" y="148" text-anchor="middle" class="vz-note">201, 202</text><text x="320" y="264" text-anchor="middle" class="vz-bold">LEFT JOIN: all of orders, plus matches</text></svg><svg class="vz-svg" viewBox="0 0 640 168" role="img" aria-label="Result rows: 201, Book, 1, Alice; 202, Pen, 1, Alice; 203, Keyboard, 4, NULL" xmlns="http://www.w3.org/2000/svg"><defs><marker id="vz-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="vz-arrowhead"/></marker></defs><text x="70" y="16" class="vz-note"><tspan class="vz-b vz-bold">blue</tspan> columns come from orders, <tspan class="vz-a vz-bold">purple</tspan> from customers</text><rect x="70" y="40" width="416" height="114" rx="6" class="vz-grid"/><rect x="70" y="40" width="96" height="30" class="vz-hd-b"/><text x="118.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b">order_id</text><rect x="166" y="40" width="104" height="30" class="vz-hd-b"/><text x="218.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b">item</text><line x1="166" y1="40" x2="166" y2="154" class="vz-rule"/><rect x="270" y="40" width="120" height="30" class="vz-hd-b"/><text x="330.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-b">customer_id</text><line x1="270" y1="40" x2="270" y2="154" class="vz-rule"/><rect x="390" y="40" width="96" height="30" class="vz-hd-a"/><text x="438.0" y="60" text-anchor="middle" class="vz-mono vz-hdt vz-a">name</text><line x1="390" y1="40" x2="390" y2="154" class="vz-rule"/><line x1="70" y1="70" x2="486" y2="70" class="vz-rule"/><text x="118.0" y="89" text-anchor="middle" class="vz-mono">201</text><text x="218.0" y="89" text-anchor="middle" class="vz-mono">Book</text><text x="330.0" y="89" text-anchor="middle" class="vz-mono">1</text><text x="438.0" y="89" text-anchor="middle" class="vz-mono">Alice</text><line x1="70" y1="98" x2="486" y2="98" class="vz-rule"/><text x="118.0" y="117" text-anchor="middle" class="vz-mono">202</text><text x="218.0" y="117" text-anchor="middle" class="vz-mono">Pen</text><text x="330.0" y="117" text-anchor="middle" class="vz-mono">1</text><text x="438.0" y="117" text-anchor="middle" class="vz-mono">Alice</text><line x1="70" y1="126" x2="486" y2="126" class="vz-rule"/><text x="118.0" y="145" text-anchor="middle" class="vz-mono">203</text><text x="218.0" y="145" text-anchor="middle" class="vz-mono">Keyboard</text><text x="330.0" y="145" text-anchor="middle" class="vz-mono">4</text><text x="438.0" y="145" text-anchor="middle" class="vz-mono vz-misst vz-bold">NULL</text><text x="496" y="145.0" class="vz-note vz-misst">← no customer 4</text></svg><div class="vz-caption">Every order comes back. Order 203 has no customer, so its <code>name</code> is <code>NULL</code>.</div></div></div>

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

Add one `JOIN ... ON` per table. Each product with its category and its supplier, on Northwind (in a file that starts with `USE northwind;`):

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
