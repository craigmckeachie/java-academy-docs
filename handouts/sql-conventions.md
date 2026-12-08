---
publish: true
title: SQL Conventions
section: SQL
order: 4
---

# SQL Conventions

SQL doesn't care about capitals or line breaks. These two queries give the same answer:

```sql
select productname,unitprice from products where categoryid=1 order by unitprice desc;
```

```sql
SELECT ProductName, UnitPrice
FROM products
WHERE CategoryID = 1
ORDER BY UnitPrice DESC;
```

**People** care. The second one shows its parts at a glance: you can see which columns, which table, which rows and what order without reading every word. Write all your SQL that way. (The names of the parts are on [SQL Anatomy](/handouts/sql-anatomy).)

## At a glance

| What | Style | Example |
|---|---|---|
| **Keywords** | UPPERCASE | `SELECT`, `FROM`, `WHERE`, `AND`, `ORDER BY`, `DESC` |
| **Functions** | UPPERCASE | `COUNT(*)`, `SUM(length)`, `NOW()` |
| **Clauses** | one per line, at the left edge | `SELECT ...` on one line, `FROM ...` on the next |
| **`ON`** | its own line, under its `JOIN`, indented 4 spaces | see [Joins](#joins) |
| **Table names** | lowercase, like the workbook | `products`, `categories`, `film` |
| **Column names** | exactly as the database spells them | Northwind: `ProductName`. Sakila: `rental_rate` |
| **Text values** | single quotes | `WHERE CategoryName = 'Seafood'` |
| **Numbers** | no quotes | `WHERE CategoryID = 1` |
| **End of a statement** | `;` at the end of its last line | `ORDER BY ProductName;` |
| **Names you make with `AS`** | lowercase snake_case | `AVG(rental_rate) AS avg_rate` |
| **Spaces** | after commas, around `=` and other operators | `SELECT ProductName, UnitPrice` · `UnitPrice > 20` |
| **Between queries** | one blank line | |
| **Files** | kebab-case, `.sql`, one per exercise | `basic-queries.sql`, `joins.sql` |

## Keywords in capitals

Every SQL word (`SELECT`, `FROM`, `WHERE`, `AND`, `OR`, `NOT`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`, `AS`, `DISTINCT`, `JOIN`, `ON`, `ASC`, `DESC`) and every function (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `NOW`) goes in capitals. Names from the database don't.

That's the whole point: **capitals are SQL, everything else is your data.** In `SELECT title FROM film`, you can tell at a glance that `title` and `film` are names you could change, and `SELECT` and `FROM` aren't.

## One clause per line

Start each clause on a new line, at the left edge, in the [fixed order](/handouts/sql-anatomy#_1-the-parts-of-a-select): `SELECT`, `FROM`, `JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`.

A very short query can fit on one line, like `SELECT * FROM film;` when you're just looking at a table. Anything you save in an exercise file gets one clause per line.

### Long column lists

If the `SELECT` line gets long (wider than your screen, or more than about five columns), put each column on its own line, indented 4 spaces. The comma goes at the end of the line.

```sql
SELECT
    ProductID,
    ProductName,
    UnitPrice,
    UnitsInStock,
    Discontinued
FROM products;
```

### Long conditions

Put each `AND` or `OR` on its own line, indented 4 spaces.

```sql
SELECT ProductName, UnitPrice
FROM products
WHERE UnitPrice > 20
    AND UnitsInStock > 0
    AND CategoryID = 1;
```

### Joins

`JOIN` starts at the left edge like any clause. Its `ON` goes on the next line, indented 4 spaces, so each join reads as one unit.

```sql
SELECT ProductName, CategoryName, suppliers.CompanyName
FROM products
JOIN categories
    ON products.CategoryID = categories.CategoryID
JOIN suppliers
    ON products.SupplierID = suppliers.SupplierID
ORDER BY ProductName;
```

**`table.column`:** in a join, write the table name in front of the `ON` columns, and in front of any column that's in both tables (`suppliers.CompanyName`: suppliers, customers and shippers all have a `CompanyName`). Leave it off the rest. If you forget one, MySQL tells you: `Column 'CompanyName' in field list is ambiguous`.

> [!NOTE] Table aliases: not in this course
> Online and from AI, you'll see short names for tables: `FROM products p JOIN categories c ON p.CategoryID = c.CategoryID`. Those are **aliases**. They save typing, but you have to remember what `p` and `c` stand for. The workbook mentions them (p. 62) but never uses them, and neither do we: write the full table name. If AI gives you aliases, ask it to "use full table names, no aliases."

## Names: match the database

You didn't choose these names; whoever made the database did, and each database has its own style. Check the spelling under **SCHEMAS** in Workbench.

| Database | Tables: write them | Columns: spelled like this |
|---|---|---|
| Northwind | `products`, `categories`, `` `order details` `` | PascalCase: `ProductName`, `UnitPrice`, `CategoryID` |
| Sakila | `film`, `customer`, `film_actor` | snake_case: `first_name`, `rental_rate` |

**Tables in lowercase.** Northwind's script makes its tables with capitals (`Products`), so on a Mac, SCHEMAS may show `Products`; on Windows it shows `products`. On both, either spelling works. Write them lowercase, like the workbook, so everyone's files look the same.

**Database names** are lowercase: `USE northwind;`, `USE sakila;`.

**Backticks** (`` ` ``, top-left of the keyboard) go around a name with a space in it: `` FROM `order details` ``. That's the only time you need them. (Better: never put a space in a name you make.)

**`AS` names:** when you name a calculated column, use lowercase snake_case, like the workbook (p. 63):

```sql
SELECT rating, AVG(rental_rate) AS avg_rate
FROM film
GROUP BY rating
ORDER BY avg_rate;
```

## Quotes

- **Text** goes in **single quotes**: `'Seafood'`, `'Theory%'`, `'2025-01-31'`.
- **Numbers** don't: `CategoryID = 1`, `UnitPrice > 20.50`.
- **Not double quotes.** The workbook writes `"Seafood"`. MySQL accepts it, but most other databases read double quotes as a *name*, not text. Single quotes work everywhere, and they fit inside a Java string on Wednesday: `"SELECT * FROM products WHERE ProductName = 'Chai'"`.

## Capitals: what MySQL cares about

| What | Does case matter? | So... |
|---|---|---|
| Keywords | No: `select` works | Write them in capitals anyway |
| Column names | No | Spell them like the database anyway |
| Table and database names | **Depends on the computer.** No on Mac and Windows; **yes** on Linux, where most real databases run | Lowercase in this course. At a job, follow the team's database |
| Text values | **No, in MySQL**: `WHERE CategoryName = 'seafood'` finds `Seafood` | Write the value the way it's stored. Other databases (and Java's `equals`) do care |

## Comments and files

One file per exercise, named in kebab-case: `basic-queries.sql`. Start with what the file is and which database it uses, then put the question as a comment above each query, with a blank line between queries:

```sql
-- Practice Queries (Workbook 7a)
USE northwind;

-- 1. Every product's ID, name and price
SELECT ProductID, ProductName, UnitPrice
FROM products;

-- 2. Which products cost more than $50?
SELECT ProductName, UnitPrice
FROM products
WHERE UnitPrice > 50;
```

- `--` and a **space**, then the comment, to the end of the line. (`--1` without the space is an error in MySQL.)
- `/* ... */` for a comment over several lines.
- A question that asks for a *name* ("What is the name of..."): answer it in a comment under the query: `-- Answer: Côte de Blaye`.

## Good to know

- **`SELECT *` is for looking.** In an exercise answer, list the columns the question asks for. In Java code (Wednesday), always list them.
- **Run one statement at a time** with **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**. Every statement ending in `;` is what makes that work.
- **Asking AI for SQL?** Say which database and which style: "MySQL, the Northwind database, keywords in capitals, one clause per line, full table names, no aliases." Then check every table and column name against SCHEMAS.
