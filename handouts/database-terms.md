---
publish: true
title: Database Words
section: SQL
order: 1
---

<!-- Instructor: built from the "Delicious (Database Name)" Google Sheet used in Monday's Relational Databases talk (Workbook 7a §1-1). Customer 2 is a made-up person here, in place of the sheet's row, so the public page has no real name or address. -->

# Database Words: A Spreadsheet You Already Know

A database has a lot of new words, but you already know most of the ideas from spreadsheets. This page shows one small spreadsheet, **Delicious**, and names every part of it the way a database does.

## 1. The spreadsheet

The file is called **Delicious** and has two tabs: **Customers** and **Orders**.

<div class="viz"><div class="viz-board">
<p class="db-file">📄 <b>Delicious</b> <span class="db-tag db-t1">1 database</span></p>
<div class="db-tabs"><span class="db-tab db-on">Customers <span class="db-tag db-t2">2 table</span></span><span class="db-tab">Orders <span class="db-tag db-t2">2 table</span></span></div>
<table class="db-grid">
<thead><tr><th class="db-pk">CustomerId</th><th>FirstName</th><th>LastName</th><th>Address Line 1</th><th>City</th><th>State</th><th>Zip</th></tr></thead>
<tbody>
<tr class="db-row"><td class="db-pk">1</td><td>Romell</td><td>Davis</td><td>234 Bantry Drive</td><td>Snellville</td><td>GA</td><td>34534</td></tr>
<tr><td class="db-pk">2</td><td>Maya</td><td>Chen</td><td>51 Orchard Lane</td><td>Austin</td><td>TX</td><td>73301</td></tr>
<tr><td class="db-pk">3</td><td>Jada</td><td>Pinkett</td><td class="db-null">NULL</td><td class="db-null">NULL</td><td class="db-null">NULL</td><td class="db-null">NULL</td></tr>
<tr><td class="db-pk">4</td><td>Ajith</td><td>Mahele</td><td class="db-null">NULL</td><td class="db-null">NULL</td><td class="db-null">NULL</td><td class="db-null">NULL</td></tr>
</tbody>
</table>
<p class="db-note"><span class="db-tag db-t3">3 column names</span> the first row. <span class="db-tag db-t4">4 row</span> one customer (Romell, shaded). <span class="db-tag db-t6">6 NULL</span> an empty cell.</p>
<p class="db-note"><span class="db-tag db-t5">5 primary key</span> the <code>CustomerId</code> column (blue edge): every customer has their own number.</p>
<div class="db-tabs"><span class="db-tab">Customers</span><span class="db-tab db-on">Orders</span></div>
<table class="db-grid">
<thead><tr><th class="db-pk">OrderId</th><th>Total</th><th>OrderDate</th><th class="db-fk">CustomerId</th></tr></thead>
<tbody>
<tr><td class="db-pk">4</td><td>434.00</td><td>2025-10-20</td><td class="db-fk">3 → Jada Pinkett</td></tr>
</tbody>
</table>
<p class="db-note"><span class="db-tag db-t7">7 foreign key</span> <code>CustomerId</code> in <b>Orders</b> (purple edge) holds a number from the <b>Customers</b> table. Order 4 belongs to customer 3, Jada.</p>
</div></div>

## 2. The words

| # | Spreadsheet | Database word | In Delicious |
|---|---|---|---|
| | Google Sheets or Excel, the **program** | **DBMS** (database management system). Ours is **MySQL**. | |
| 1 | the **file** | a **database**. MySQL Workbench also calls it a **schema**. | `Delicious` |
| 2 | a **tab** | a **table** | `Customers`, `Orders` |
| 3 | a **column**, with a name in the first row | a **column** (sometimes called a field) | `FirstName`, `City` |
| 4 | a **row** | a **row**, or a **record**: one customer | `1, Romell, Davis, ...` |
| 5 | an ID column where no number repeats | the **primary key**: the column that picks out exactly one row | `CustomerId` in `Customers` |
| 6 | an empty cell | **NULL**: "no value here" (not zero, not a blank space) | Jada's address |
| 7 | a column that holds an ID from another tab | a **foreign key**: how one table points at another | `CustomerId` in `Orders` |
| | sorting, filtering, finding rows | a **query**, written in **SQL** | "Which customers live in GA?" |

## 3. The same idea in Java

You already know these from Capstone 2. A table is a lot like a class you'd write for it:

| Java (you know) | Database |
|---|---|
| a class, `Customer` | a table, `Customers` |
| a field, `firstName` | a column, `FirstName` |
| an object, one customer | a row |
| an `ArrayList<Customer>` | the whole table |

When you make a table, you name each column and give it a **type**, like declaring fields.

## 4. Where a database is stricter than a spreadsheet

A spreadsheet lets you type anything anywhere. A database doesn't, and that's what keeps the data trustworthy.

| In a spreadsheet you can... | In a database... |
|---|---|
| type a word in the `Zip` column | every value in a column has the **same type**, set when the table is made (like `int zip;`) |
| give two customers the number 2 | a **primary key never repeats** |
| put an order for customer 99, who doesn't exist | a **foreign key must match** a real row in the other table |
| add titles, notes and merged cells | a table holds **only** column names and rows |
| copy a customer's name into every order | you store it **once** and point at it with the ID (that's called **normalization**) |

## 5. One customer, many orders

Jada (customer 3) can place many orders. Each order has exactly one customer. This is a **one-to-many** relationship: **one** customer, **many** orders. The foreign key always goes on the "many" side, in `Orders`.

You'll see the same pattern all week in Northwind: one category, many products; one customer, many orders. Open the [Northwind diagram](/java-academy-docs/diagrams/northwind.svg){target="_blank"} to find more.

<style>
.db-file { margin: 0 0 10px; font-size: 16px; }
.db-tabs { display: flex; gap: 4px; margin: 6px 0 0; flex-wrap: wrap; }
.db-tab { font-size: 13px; padding: 4px 12px; border: 1px solid var(--vp-c-divider); border-bottom: none; border-radius: 6px 6px 0 0; color: var(--vp-c-text-2); background: var(--vp-c-bg); }
.db-tab.db-on { font-weight: 700; color: var(--vp-c-text-1); border-top: 3px solid var(--viz-2); }
.viz-board table.db-grid { display: table; width: 100%; margin: 0; border-collapse: collapse; font-size: 13px; }
.viz-board table.db-grid th, .viz-board table.db-grid td { padding: 5px 8px; white-space: nowrap; border: 1px solid var(--vp-c-divider); background: var(--vp-c-bg); }
.viz-board table.db-grid th { background: var(--viz-3-bg); color: var(--viz-3); }
.viz-board table.db-grid tr.db-row td { background: var(--viz-4-bg); }
.viz-board table.db-grid .db-pk { font-weight: 700; box-shadow: inset 3px 0 0 var(--viz-5); }
.viz-board table.db-grid .db-fk { font-weight: 700; box-shadow: inset 3px 0 0 var(--viz-1); }
.viz-board table.db-grid td.db-null { color: var(--vp-c-text-3); font-style: italic; }
.db-note { margin: 6px 0 14px; font-size: 14px; }
.db-tag { display: inline-block; font-size: 12px; font-weight: 700; padding: 1px 8px; border-radius: 999px; white-space: nowrap; }
.db-t1, .db-t2 { background: var(--viz-2-bg); color: var(--viz-2); }
.db-t3 { background: var(--viz-3-bg); color: var(--viz-3); }
.db-t4 { background: var(--viz-4-bg); color: var(--viz-4); }
.db-t5 { background: var(--viz-5-bg); color: var(--viz-5); }
.db-t6 { background: var(--vp-c-default-soft); color: var(--vp-c-text-2); }
.db-t7 { background: var(--viz-1-bg); color: var(--viz-1); }
</style>
