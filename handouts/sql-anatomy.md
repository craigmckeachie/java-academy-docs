---
publish: true
title: SQL Anatomy
section: SQL
order: 3
---

# Anatomy of a SQL Statement

Every `SELECT` is built from the same parts, called **clauses**. Each one starts with a keyword. Learn to spot them, and any query becomes readable. (Workbook 7a §2-1 to §5-1)

How to lay the parts out (capitals, line breaks, quotes) is on [SQL Conventions](/handouts/sql-conventions).

## 1. The parts of a SELECT

This query uses every clause. Most queries use only a few: **`SELECT` and `FROM` are the only required ones.**

<div class="viz"><div class="viz-board"><div class="viz-code" style="overflow-x:auto">
<div class="viz-line"><span class="viz-chip viz-p1"><b>1</b><span>SELECT CategoryName, COUNT(*)</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p3"><b>2</b><span>FROM products</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p4"><b>3</b><span>JOIN categories</span></span></div>
<div class="viz-line" style="padding-left:2em;flex-wrap:nowrap"><span class="viz-chip viz-p4"><b>3</b><span>ON products.CategoryID = categories.CategoryID</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p5"><b>4</b><span>WHERE UnitsInStock &gt; 0</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p7"><b>5</b><span>GROUP BY CategoryName</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p6"><b>6</b><span>HAVING COUNT(*) &gt;= 10</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p2"><b>7</b><span>ORDER BY CategoryName;</span></span></div>
</div>
<div class="viz-legend">
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-1)">1</span><code>SELECT</code>: which columns</div>The columns you want back, separated by commas. <code>*</code> means every column. Can also hold calculations and functions like <code>COUNT(*)</code>. <strong>Required.</strong></div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-3)">2</span><code>FROM</code>: which table</div>The table the rows come from. <strong>Required.</strong></div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-4)">3</span><code>JOIN ... ON</code>: another table</div>Adds a second table's columns, matching rows on a key. One <code>JOIN</code> and one <code>ON</code> per extra table. (§4-1, <a href="/java-academy-docs/handouts/sql-joins">SQL Joins</a>)</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-5)">4</span><code>WHERE</code>: which rows</div>Keeps only the rows where the condition is true. Works on <strong>rows</strong>, before any grouping. (§2-1)</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-7)">5</span><code>GROUP BY</code>: make piles</div>Sorts the rows into groups, one per value. Functions like <code>COUNT(*)</code> then run once per group. (§3-2)</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-6)">6</span><code>HAVING</code>: which groups</div>Like <code>WHERE</code>, but for <strong>groups</strong>, after they're made. Only with <code>GROUP BY</code>. (§3-2)</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-2)">7</span><code>ORDER BY</code>: sort</div>Sorts the results. Smallest first; add <code>DESC</code> for biggest first. The <code>;</code> ends the statement. (§2-1)</div>
</div>
</div></div>

> [!IMPORTANT] The order is fixed
> Clauses always go in this order: **SELECT, FROM, JOIN, WHERE, GROUP BY, HAVING, ORDER BY.** Skip the ones you don't need, but never swap two. `ORDER BY` before `WHERE` is an error.

## 2. The order you write vs. the order it runs

You **write** `SELECT` first, but the database **runs** it almost last. Knowing the run order explains two common errors.

<div class="viz"><div class="viz-board"><div class="viz-steps">
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-3)">1</span><code>FROM</code> and <code>JOIN</code></div>Get the table's rows, and match up the joined table.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-5)">2</span><code>WHERE</code></div>Throw away the rows that don't match.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-7)">3</span><code>GROUP BY</code></div>Put the rows that are left into piles.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-6)">4</span><code>HAVING</code></div>Throw away the piles that don't match.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-1)">5</span><code>SELECT</code></div>Pick the columns, and work out <code>COUNT(*)</code> and the other functions.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-2)">6</span><code>ORDER BY</code></div>Sort what's left.</div>
</div></div></div>

- **Why can't `WHERE` use `COUNT(*)`?** `WHERE` runs (step 2) before there are any groups to count (step 3). Use `HAVING`.
- **Why can `ORDER BY` use a name from `AS`?** It runs last (step 6), after `SELECT` has named the column: `ORDER BY avg_rate` works.

**The same order, as one picture** (handy before Assessment 3). Its example uses short **table aliases** (`employees e`), so `e.status` means the `status` column of `employees`.

![The SQL SELECT statement cheat sheet. One query with SELECT, FROM, JOIN, WHERE, GROUP BY, HAVING and ORDER BY, then a panel per clause. Order of events, how SQL runs it: 1 FROM and JOIN build the dataset, 2 WHERE filters rows, 3 GROUP BY groups the rows, 4 HAVING filters groups, 5 SELECT picks the columns, 6 ORDER BY sorts the results. A cooking version of the same order, and a mnemonic, F W G H S O.](/images/sql/sql-select-cheat-sheet.webp){style="max-width:520px;width:100%"}

## 3. Same parts, different shapes

Most queries use only a few clauses. The highlighted part is what each one adds.

<div class="viz"><div class="viz-board">
<div class="viz-shape"><div class="viz-code"><div>SELECT *</div><div>FROM film;</div></div><div><strong>The smallest query</strong><br>Every column, every row. Good for a first look at a table.</div></div>
<div class="viz-shape"><div class="viz-code"><div>SELECT title, length</div><div>FROM film</div><div><span class="viz-mark viz-dash viz-b">WHERE rating = 'PG'</span></div><div><span class="viz-mark viz-dash viz-c">ORDER BY length DESC</span>;</div></div><div><strong>Filter, then sort</strong><br>Only the PG films, longest first.</div></div>
<div class="viz-shape"><div class="viz-code"><div>SELECT rating, <span class="viz-mark viz-dash viz-a">COUNT(*)</span></div><div>FROM film</div><div><span class="viz-mark viz-dash viz-b">GROUP BY rating</span>;</div></div><div><strong>Count per group</strong><br>One row per rating, with how many films have it.</div></div>
</div></div>

## 4. INSERT, UPDATE and DELETE

`SELECT` only **reads**. These three **change** data. (§5-1, pp. 87–92)

### INSERT: add a row

<div class="viz"><div class="viz-board"><div class="viz-code">
<div class="viz-line"><span class="viz-chip viz-p1"><b>1</b><span>INSERT INTO country</span></span><span class="viz-plain"> </span><span class="viz-chip viz-p3"><b>2</b><span>(country_id, country, last_update)</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p4"><b>3</b><span>VALUES (110, 'Zimbabwe', NOW());</span></span></div>
</div>
<div class="viz-legend">
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-1)">1</span><code>INSERT INTO</code>: which table</div>The table the new row goes into.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-3)">2</span>Column list</div>The columns you're filling in, in parentheses.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-4)">3</span><code>VALUES</code></div>One value per column, <strong>in the same order</strong>. Text in single quotes.</div>
</div>
</div></div>

### UPDATE: change rows

<div class="viz"><div class="viz-board"><div class="viz-code">
<div class="viz-line"><span class="viz-chip viz-p1"><b>1</b><span>UPDATE customer</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p3"><b>2</b><span>SET first_name = 'PATTY', last_name = 'JOHNSTON'</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p6"><b>3</b><span>WHERE customer_id = 2;</span></span></div>
</div>
<div class="viz-legend">
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-1)">1</span><code>UPDATE</code>: which table</div>The table whose rows change.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-3)">2</span><code>SET</code>: the new values</div><code>column = new value</code>, separated by commas.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-6)">3</span><code>WHERE</code>: which rows</div>Usually the primary key, so exactly one row changes. <strong>Leave it off and every row changes.</strong></div>
</div>
</div></div>

### DELETE: remove rows

<div class="viz"><div class="viz-board"><div class="viz-code">
<div class="viz-line"><span class="viz-chip viz-p1"><b>1</b><span>DELETE FROM payment</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p6"><b>2</b><span>WHERE payment_id = 100;</span></span></div>
</div>
<div class="viz-legend">
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-1)">1</span><code>DELETE FROM</code>: which table</div>No column list: a delete removes whole rows.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-6)">2</span><code>WHERE</code>: which rows</div>Usually the primary key. <strong>Leave it off and every row is deleted.</strong></div>
</div>
</div></div>

> [!WARNING] Always write the WHERE first
> For `UPDATE` and `DELETE`, run a `SELECT` with the same `WHERE` first. The rows it shows are the rows that will change. Workbench's **Safe Updates** setting stops an `UPDATE` or `DELETE` whose `WHERE` doesn't use the key (error 1175). Leave it on.

## 5. Try it: label the query

Name each numbered clause. Use the word bank (two words are extras).

<div class="viz"><div class="viz-board"><div class="viz-code">
<div class="viz-line"><span class="viz-chip viz-p2"><b>1</b><span>SELECT SupplierID, COUNT(*)</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p2"><b>2</b><span>FROM products</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p2"><b>3</b><span>WHERE UnitPrice &gt; 20</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p2"><b>4</b><span>GROUP BY SupplierID</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p2"><b>5</b><span>HAVING COUNT(*) &gt;= 2</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p2"><b>6</b><span>ORDER BY SupplierID;</span></span></div>
</div></div></div>

**Word bank:** which columns · which table · which rows · make piles · which groups · sort · join another table · the new values

::: details Check your answers
1. which columns (`SELECT`)
2. which table (`FROM`)
3. which rows (`WHERE`)
4. make piles (`GROUP BY`)
5. which groups (`HAVING`)
6. sort (`ORDER BY`)

The extras are **join another table** (`JOIN ... ON`) and **the new values** (`SET`, in an `UPDATE`).
:::

**Challenge:** in words, what does the query above find? Then put these clauses in the right order: `ORDER BY ProductName` · `FROM products` · `WHERE CategoryID = 1` · `SELECT ProductName, UnitPrice`.

::: details Answers
The query finds the suppliers with **at least two products over $20**, and how many each one has, in supplier order. (`WHERE` drops the cheap products first, then `GROUP BY` and `HAVING` count what's left.)

```sql
SELECT ProductName, UnitPrice
FROM products
WHERE CategoryID = 1
ORDER BY ProductName;
```
:::
