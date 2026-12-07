---
publish: true
title: MySQL Workbench
section: SQL
order: 2
---

<!--
Instructor note (Sun 12/6): written from Workbench 8.0's labels. Students have Workbench 26, a rebuilt app whose
manual isn't published yet. Before deploying, open 26 and check each item, then fix the page:
  [ ] File → Open SQL Script (name and Cmd/Ctrl+Shift+O)
  [ ] the two run buttons: icons, tooltips, and the shortcuts Cmd/Ctrl+Shift+Enter and Cmd/Ctrl+Enter
  [ ] running with part of a query selected runs only the selection
  [ ] Navigator: Schemas tab, right-click → Refresh All, double-click a schema to make it the default (bold)
  [ ] right-click a table → Select Rows - Limit 1000
  [ ] Output panel → Action Output shows errors
  [ ] File → Save Script As
  [ ] Northwind.MySQL8.sql and sakila-schema.sql (both have DELIMITER blocks) run with the "run everything" button
  [ ] where the zip files are in Brightspace (section "Get the scripts")
-->

# MySQL Workbench

**MySQL Workbench** is the program you use to talk to MySQL: you type SQL, run it, and see the results. This page covers the things you'll do every day: running the scripts that create a database, running one query at a time, and fixing the most common mix-ups.

First time? Make sure Workbench can connect: [Check Your MySQL Setup](/handouts/mysql-setup).

> [!NOTE] Your Workbench may not match the workbook
> The workbook's pictures are from **MySQL Workbench 8.0**. You installed the newest version (26), which was rebuilt and looks different in places. The ideas are the same. When a button isn't where the workbook shows it, use this page.

## 1. The parts of the screen

After you click your connection on the home screen, Workbench opens a **SQL editor** tab:

| Part | Where | What it's for |
|---|---|---|
| **Navigator** (Schemas) | left | Lists your databases. MySQL calls a database a **schema**; the two words mean the same thing here. |
| **Query area** | middle | Where you type SQL. Each tab is one script. |
| **Result grid** | under the query area | The rows your query returned. |
| **Output** | bottom | One line per statement you ran: a green check, or a red ✕ with the error message. |

## 2. Create the Sakila and Northwind databases

You do this **once**. The class uses two practice databases: **Sakila** (a movie rental store, used in the workbook's examples) and **Northwind** (a small food company, used in the exercises). Each comes as a **script**: a `.sql` file full of SQL that builds the tables and fills them with data.

### Get the scripts

1. Download **`sakila-db.zip`** and **`Northwind.MySQL8.sql.zip`** from the Week 9 materials in Brightspace (where you got Workbook 7a).
2. Unzip both. Keep the files somewhere easy to find, like a `workbook-7/databases` folder.

| Zip | Files inside |
|---|---|
| `sakila-db.zip` | `sakila-schema.sql`, `sakila-data.sql` (and `sakila.mwb`, which you can ignore) |
| `Northwind.MySQL8.sql.zip` | `Northwind.MySQL8.sql` |

### Run them, in this order

Run each script the same way:

1. **File → Open SQL Script…** (**Cmd+Shift+O** / **Ctrl+Shift+O**) and pick the file. It opens in a new tab.
2. Click in the script, but **don't select anything**.
3. Click **Execute** (the **plain lightning bolt**: run everything), or press **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**.
4. Wait for it to finish. The **Output** panel fills with green checks. Sakila's data script takes a minute.

| Order | Script | Why this order |
|---|---|---|
| 1 | `sakila-schema.sql` | Makes the empty `sakila` tables. |
| 2 | `sakila-data.sql` | Fills them. It needs the tables first. |
| 3 | `Northwind.MySQL8.sql` | Makes and fills `northwind`, all in one file. |

### Check it worked

In the Navigator, right-click any empty space → **Refresh All**. You should see **`sakila`** and **`northwind`** in the list, next to `sys`. Expand `northwind` → **Tables**: you should see `categories`, `customers`, `products` and more.

> [!TIP] Running a script again starts that database over
> Both scripts begin by **deleting** their database (`DROP DATABASE IF EXISTS`) and building it fresh. That's useful: if you change or delete Northwind's data by mistake (Wednesday's exercise), run `Northwind.MySQL8.sql` again and you're back to the original. It also means anything you added is gone.

## 3. Two ways to run SQL

There are two run buttons. **Which one you click decides how much SQL runs.**

| Button | Shortcut (Mac / Windows) | Runs |
|---|---|---|
| **Plain lightning bolt** | **Cmd+Shift+Enter** / **Ctrl+Shift+Enter** | **The selected text** if you selected some. **Everything in the tab** if you didn't. |
| **Lightning bolt with a cursor** | **Cmd+Enter** / **Ctrl+Enter** | **Only the statement your cursor is in**. Nothing needs to be selected. |

**Use the cursor one for your exercises.** Your exercise files hold many queries in one file. Click anywhere inside the query you want and press **Cmd+Enter** / **Ctrl+Enter**: that one query runs, and its rows show in the result grid.

Use the plain bolt for **scripts**, like the ones that create Sakila and Northwind, where you want every statement to run.

> [!IMPORTANT] End every statement with a semicolon
> The semicolon `;` is how Workbench knows where one statement ends and the next begins. Forget it between two queries, and "the statement under the cursor" becomes both queries glued together, which fails.

## 4. The common mix-up: running part of a query

When some text is **selected** (highlighted), the plain lightning bolt runs **only the highlighted text**. That catches everyone at least once.

Say your file has this query, and you meant to run all of it:

```sql
SELECT ProductName, UnitPrice
FROM products
WHERE UnitPrice <= 7.50;
```

But the first two lines were still highlighted from a copy and paste, and you clicked the plain lightning bolt:

<div class="viz"><div class="viz-board"><div class="viz-cap">Highlighted (this is all that runs):</div><div class="viz-result"><span class="viz-a">SELECT ProductName, UnitPrice</span>
<span class="viz-a">FROM products</span>
WHERE UnitPrice &lt;= 7.50;</div><div class="viz-cap" style="margin-top:12px">What you get: <strong>all 77 products</strong>, not the 5 cheap ones. No error, just the wrong answer.</div></div></div>

The same thing goes wrong in other ways:

| What was highlighted | What happens |
|---|---|
| The first lines, without the `WHERE` | It runs, with **no filter**: too many rows, and no error to warn you. |
| A word or two in the middle | An error: `Error Code: 1064. You have an error in your SQL syntax`. |
| Nothing, with the plain bolt | **Every query in the file runs**, one result tab each. |

**The fix:** click once in the query (so nothing is highlighted) and use the **cursor** lightning bolt, **Cmd+Enter** / **Ctrl+Enter**. Or select the **whole** statement, from `SELECT` to the `;`, before you click the plain bolt.

## 5. Pick which database you're asking

You have several databases, and a query like `SELECT * FROM products;` has to know which one to look in. Three ways, from easiest:

1. **Double-click the database in the Navigator.** Its name turns **bold**: that's the **default schema**, and your queries use it until you pick another.
2. **Start your file with `USE`:**
   ```sql
   USE northwind;
   ```
   Run that line once (cursor in it, **Cmd+Enter** / **Ctrl+Enter**). Put it at the top of every exercise file, so the file works for anyone who opens it.
3. **Put the database in front of the table:** `SELECT * FROM northwind.products;`

Forgot? You'll see `Error Code: 1046. No database selected`.

## 6. Look at a table without writing SQL

In the Navigator, expand a database → **Tables**:

- **Expand a table → Columns** to see its column names. Hover over the table (or click it) and the **Information** panel at the bottom left shows each column's type.
- **Right-click a table → Select Rows - Limit 1000** to see its data. Workbench writes the `SELECT` for you and runs it.
- **Double-click a table or column name** to type it into your query, spelled right.

The [Northwind diagram](#the-northwind-tables) below shows how the tables connect.

## 7. Read the error

When a query fails, look at the **Output** panel at the bottom: the red ✕ row says what went wrong. Read the message before changing anything.

| Error | What it usually means |
|---|---|
| `1046. No database selected` | Pick a database (section 5). |
| `1064. You have an error in your SQL syntax ... near '...'` | A typo, a missing comma, or only part of the query was selected (section 4). Look just **before** the text it quotes. |
| `1054. Unknown column 'x' in 'field list'` | A column name is misspelled, or it's in a different table. Check the Navigator. |
| `1146. Table 'northwind.x' doesn't exist` | The table name is misspelled, or you're in the wrong database. |
| `1175. You are using safe update mode ...` | An `UPDATE` or `DELETE` without a `WHERE` on the table's key. Workbench is stopping you from changing every row. Add a `WHERE` that uses the ID. |

## 8. Save your queries

**File → Save Script As…** saves the tab as a `.sql` file. For the exercises, keep **one file per exercise** in your `sql-exercises` folder ([how to set it up](/handouts/sql-exercises-repo)), with a comment above each question:

```sql
-- Basic Queries (Workbook 7a, p. 50)
USE northwind;

-- 1. What is the name of the table that holds the items Northwind sells?
-- Answer: products

-- 2. The product id, product name and unit price of every product
SELECT ProductID, ProductName, UnitPrice
FROM products;
```

`--` starts a comment (a dash, a dash, then a space). Questions that ask "what is..." can be answered in a comment.

## 9. Try a change safely (Wednesday)

A **transaction** lets you try a change and then keep it or undo it. Everything between `START TRANSACTION` and `COMMIT` or `ROLLBACK` is one unit of work.

```sql
USE northwind;

START TRANSACTION;

UPDATE products
SET UnitsInStock = UnitsInStock - 5
WHERE ProductID = 1;

-- look at the change before you decide
SELECT ProductID, ProductName, UnitsInStock
FROM products
WHERE ProductID = 1;

ROLLBACK;   -- undo it  (or COMMIT; to keep it)
```

Run each statement on its own, cursor in it, **Cmd+Enter** / **Ctrl+Enter**. After `ROLLBACK`, run the `SELECT` again: the stock is back where it was. After `COMMIT`, the change is permanent.

| Statement | What it does |
|---|---|
| `START TRANSACTION` | Starts recording changes. They're temporary until you decide. |
| `UPDATE` (or `INSERT`, `DELETE`) | Makes a change, visible only to you for now. |
| `COMMIT` | Keeps every change since `START TRANSACTION`. |
| `ROLLBACK` | Undoes every change since `START TRANSACTION`. |

Without `START TRANSACTION`, each statement is kept the moment it runs. To undo a mistake then, run the Northwind script again (section 2).

## The Northwind tables

![The Northwind tables: Categories and Suppliers each link to many Products; Products and Orders each link to many Order Details; Customers, Employees and Shippers each link to many Orders](/diagrams/northwind.svg){.screenshot}

A **primary key** (PK) is a column that identifies one row, like `ProductID`. A **foreign key** (FK) is a column that holds another table's primary key, like the `CategoryID` in `products`: it says which category a product belongs to.

Two things to watch for:
- **`Orders.ShipVia`** holds the shipper's ID: it matches **`Shippers.ShipperID`**, even though the names differ.
- **`Order Details`** has a space in its name. Wrap it in backticks: `` `order details` ``.

## Stuck?

| Problem | Fix |
|---|---|
| `sakila` or `northwind` doesn't show up | Right-click in the Navigator → **Refresh All**. Still missing? Check the Output panel for red ✕ rows, and run the script again. |
| The data script fails with `Table 'sakila.actor' doesn't exist` | Run `sakila-schema.sql` first, then `sakila-data.sql`. |
| A script stops part way | Read the first red ✕ in Output. Then run the whole script again: it starts over cleanly. |
| My query shows only some of the rows I expected | Was part of it highlighted? See section 4. |
| The result grid shows only 1,000 rows | Workbench adds a limit to protect you from huge results. Our tables are smaller, except Sakila's `rental` and `payment`. |
| Something else | Screenshot the whole Workbench window, Output panel included, and post it in the class chat or bring it to the [Help Desk](/handouts/help-desk). |
