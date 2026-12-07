---
publish: true
title: MySQL Workbench
section: SQL
order: 2
---

<!--
Instructor note (Sun 12/6): updated for Workbench 26 from the instructor's Mac screenshots and answers.
Confirmed in 26: the Run button and its menu (Run Script Cmd+Enter, Run Current Statement Shift+Cmd+Enter),
Run ignores a highlight and runs the whole tab, + → New Script / Open Script…, SCHEMAS panel with a refresh icon
on hover, right-click a schema → Set as current database schema, Output and Result tabs, the Sakila scripts.
Still to check:
  [ ] Windows shortcuts are Ctrl+Enter and Ctrl+Shift+Enter
  [x] Northwind.MySQL8.sql in a tab FREEZES Workbench 26 (12/6; so did world.sql). Thousands of
      one-row statements are too many for the editor. Northwind is loaded from the command line instead.
      Versioned comments (/*!...*/) do run in 26 (SELECT 1 /*!40000 + 1 */ returned 2).
  [ ] Mac path /usr/local/mysql/bin/mysql works with Server 26; Windows glob path works in Git Bash
  [ ] right-click a table: is there a "Select Rows" style option? (section 6)
  [ ] saving a tab as a .sql file: Cmd/Ctrl+S? (section 8)
  [ ] error 1175 (Safe Updates) still happens (section 7)
  [ ] where the zip files are in Brightspace (section "Get the scripts")
-->

# MySQL Workbench

**MySQL Workbench** is the program you use to talk to MySQL: you type SQL, run it, and see the results. This page covers the things you'll do every day: running the scripts that create a database, running one query at a time, and fixing the most common mix-ups.

First time? Make sure Workbench can connect: [Check Your MySQL Setup](/handouts/mysql-setup).

> [!WARNING] Your Workbench doesn't match the workbook
> The workbook's pictures and shortcuts are from **MySQL Workbench 8.0**. You have **Workbench 26**, which was rebuilt and works differently in places, **including the run shortcuts**. When the workbook and this page disagree, follow this page.

## 1. The parts of the screen

After you pick your connection, Workbench opens a **script** tab:

| Part | Where | What it's for |
|---|---|---|
| **SCHEMAS** | left | Lists your databases. MySQL calls a database a **schema**; the two words mean the same thing here. |
| **Script tab** | middle | Where you type SQL. Each tab is one script. A dot on the tab means it isn't saved. |
| **Run** button | top right | The blue **⚡ Run** button, and the **⌄** next to it for the other ways to run (section 3). |
| **+** button | top right, next to Run | **New Script** and **Open Script…** (ignore the Notebook options). |
| **Output** and **Result** tabs | bottom | **Result #1** shows the rows your query returned. **Output** shows each statement you ran, and any error. |
| **AUTO-COMMIT ON** | top, by the connection | Each change is saved the moment it runs (section 9 shows how to try a change first). |

## 2. Create the Sakila and Northwind databases

You do this **once**. The class uses two practice databases: **Sakila** (a movie rental store, used in the workbook's examples) and **Northwind** (a small food company, used in the exercises). Each comes as a **script**: a `.sql` file full of SQL that builds the tables and fills them with data.

### Get the scripts

1. Download **`sakila-db.zip`** and **`Northwind.MySQL8.sql.zip`** from the Week 9 materials in Brightspace (where you got Workbook 7a).
2. Unzip both. Keep the files somewhere easy to find, like a `workbook-7/databases` folder.

| Zip | Files inside |
|---|---|
| `sakila-db.zip` | `sakila-schema.sql`, `sakila-data.sql` (and `sakila.mwb`, which you can ignore) |
| `Northwind.MySQL8.sql.zip` | `Northwind.MySQL8.sql` |

> [!NOTE] Skip the World database
> The workbook (p. 18) mentions a **world** database, and `world-db.zip` is in the materials. **You don't need it**: no exercise uses it. Leave it zipped.

### Run the Sakila scripts in Workbench

Run each Sakila script the same way:

1. Click **+** (top right) → **Open Script…**, and pick the file. It opens in a new tab.
2. Click the blue **⚡ Run** button (**Cmd+Enter** / **Ctrl+Enter**). It runs **the whole script**.
3. Wait for it to finish, and check the **Output** tab for errors. Sakila's data script takes a minute.

| Order | Script | Why this order |
|---|---|---|
| 1 | `sakila-schema.sql` | Makes the empty `sakila` tables. |
| 2 | `sakila-data.sql` | Fills them. It needs the tables first. |

### Run the Northwind script from the command line

> [!CAUTION] Don't open `Northwind.MySQL8.sql` in Workbench
> It has over 3,000 separate statements, and Workbench 26 **freezes** trying to run them from a tab. If it already froze: force-quit Workbench (Mac: **Cmd+Option+Esc**; Windows: **Ctrl+Shift+Esc**, Task Manager) and use the steps below. The script starts over cleanly, so a half-loaded `northwind` is fine.

The `mysql` command runs the whole file in a few seconds.

1. Open **Terminal** (Mac) or **Git Bash** (Windows).
2. `cd` into the folder that holds `Northwind.MySQL8.sql`, and run `ls` to check that the file is there.
3. Run the command for your computer:

   Mac:
   ```bash
   /usr/local/mysql/bin/mysql -u root -p < Northwind.MySQL8.sql
   ```

   Windows (Git Bash):
   ```bash
   "/c/Program Files/MySQL/MySQL Server "*/bin/mysql.exe -u root -p < Northwind.MySQL8.sql
   ```
   The `*` finds the server folder, whatever its version number.
4. When it asks for a password, type the **MySQL root password**: the one you made when you installed MySQL Server, **not** your computer's login password. Nothing shows as you type. Press **Enter**.
5. Wait for the prompt to come back. **No message means it worked.**

### Check it worked

Hover over the **SCHEMAS** heading: a **refresh** icon appears to its right. Click it. You should see **`sakila`** and **`northwind`** in the list, next to `sys`. Expand `northwind` → **Tables**: you should see `categories`, `customers`, `products` and more.

> [!TIP] Running a script again starts that database over
> Both scripts begin by **deleting** their database (`DROP DATABASE IF EXISTS`) and building it fresh. That's useful: if you change or delete Northwind's data by mistake (Wednesday's exercise), run `Northwind.MySQL8.sql` again (from the command line) and you're back to the original. It also means anything you added is gone.

## 3. Two ways to run SQL

Click the **⌄** next to the Run button to see them. **Which one you use decides how much SQL runs.**

| Menu item | Shortcut (Mac / Windows) | Runs |
|---|---|---|
| **Run Script** (the blue **⚡ Run** button) | **Cmd+Enter** / **Ctrl+Enter** | **Everything in the tab**, every statement, even if you highlighted part of it. |
| **Run Current Statement** | **Cmd+Shift+Enter** / **Ctrl+Shift+Enter** | **Only the statement your cursor is in**. |

**Use Run Current Statement for your exercises.** Your exercise files hold many queries in one file. Click anywhere inside the query you want and press **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**: that one query runs, and its rows show in the Result tab.

Use **Run Script** for **scripts**, like the ones that create Sakila, where you want every statement to run.

> [!IMPORTANT] End every statement with a semicolon
> The semicolon `;` is how Workbench knows where one statement ends and the next begins. Forget it between two queries, and "the statement under the cursor" becomes both queries glued together, which fails.

## 4. The common mix-up: running the whole file

In Workbench 26, **Cmd+Enter** / **Ctrl+Enter** (and the blue Run button) runs **every statement in the tab**. Highlighting part of the file doesn't change that. The workbook (Workbench 8.0) says the opposite, so this catches everyone at least once.

Say your file has three queries, and your cursor is in the second one:

<div class="viz"><div class="viz-board"><div class="viz-cap">Cursor in query 2, and you press Cmd+Enter:</div><div class="viz-result"><div><span class="viz-a">SELECT * FROM categories;</span></div><div><span class="viz-a">SELECT * FROM products WHERE UnitPrice &lt;= 7.50;</span> ← cursor here</div><div><span class="viz-a">SELECT * FROM suppliers;</span></div></div><div class="viz-cap" style="margin-top:12px">What you get: <strong>all three run</strong>, and the Result tabs show three results. Press <strong>Cmd+Shift+Enter</strong> instead, and only query 2 runs.</div></div></div>

| In a file of... | Cmd+Enter / Ctrl+Enter does this |
|---|---|
| `SELECT` queries | Runs them all. Confusing, but harmless: look for the Result tab you wanted. |
| `INSERT`, `UPDATE` or `DELETE` statements | **Runs every change again.** An `INSERT` you already ran fails with `Error Code: 1062. Duplicate entry`, and other changes happen twice. |
| A database script | Exactly what you want. |

**The fix:** for one query, click in it and press **Cmd+Shift+Enter** / **Ctrl+Shift+Enter** (**Run Current Statement**). Changed data by mistake? Run the Northwind script again (section 2).

## 5. Pick which database you're asking

You have several databases, and a query like `SELECT * FROM products;` has to know which one to look in. Three ways:

1. **Start your file with `USE`** (best for exercise files):
   ```sql
   USE northwind;
   ```
   Run that line once (cursor in it, **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**). Put it at the top of every exercise file, so the file works for anyone who opens it.
2. **Right-click the database under SCHEMAS → Set as current database schema.** Your queries use it until you pick another.
3. **Put the database in front of the table:** `SELECT * FROM northwind.products;`

Forgot? You'll see `Error Code: 1046. No database selected`.

## 6. Look at a table without writing SQL

Under **SCHEMAS**, expand a database → **Tables**:

- **Expand a table** to see its columns.
- **Right-click a table** for options that show its data. Or type `SELECT * FROM products;` and run it.
- **Search DB objects** (bottom left) finds a table or column by name.

The [Northwind diagram](#the-northwind-tables) below shows how the tables connect.

## 7. Read the error

When a query fails, look at the **Output** tab at the bottom: it says what went wrong. Read the message before changing anything.

| Error | What it usually means |
|---|---|
| `1046. No database selected` | Pick a database (section 5). |
| `1064. You have an error in your SQL syntax ... near '...'` | A typo, a missing comma, or a missing `;` between two queries. Look just **before** the text it quotes. |
| `1054. Unknown column 'x' in 'field list'` | A column name is misspelled, or it's in a different table. Check the table under SCHEMAS. |
| `1146. Table 'northwind.x' doesn't exist` | The table name is misspelled, or you're in the wrong database. |
| `1175. You are using safe update mode ...` | An `UPDATE` or `DELETE` without a `WHERE` on the table's key. Workbench is stopping you from changing every row. Add a `WHERE` that uses the ID. |
| `1062. Duplicate entry ...` | You ran an `INSERT` again, often by pressing **Cmd+Enter** on the whole file (section 4). |

## 8. Save your queries

Save the tab with **Cmd+S** / **Ctrl+S**: give it a name and pick the folder. The dot on the tab disappears once it's saved. For the exercises, keep **one file per exercise** in your `sql-exercises` folder ([how to set it up](/handouts/sql-exercises-repo)), with a comment above each question:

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

Run each statement on its own: cursor in it, **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**. (**Not** Cmd+Enter: that runs the whole tab, `ROLLBACK` included.) After `ROLLBACK`, run the `SELECT` again: the stock is back where it was. After `COMMIT`, the change is permanent.

| Statement | What it does |
|---|---|
| `START TRANSACTION` | Starts recording changes. They're temporary until you decide. |
| `UPDATE` (or `INSERT`, `DELETE`) | Makes a change, visible only to you for now. |
| `COMMIT` | Keeps every change since `START TRANSACTION`. |
| `ROLLBACK` | Undoes every change since `START TRANSACTION`. |

Without `START TRANSACTION`, each statement is kept the moment it runs (that's what **AUTO-COMMIT ON** means). To undo a mistake then, run the Northwind script again (section 2).

## The Northwind tables

![The Northwind tables: Categories and Suppliers each link to many Products; Products and Orders each link to many Order Details; Customers, Employees and Shippers each link to many Orders](/diagrams/northwind.svg){.screenshot}

A **primary key** (PK) is a column that identifies one row, like `ProductID`. A **foreign key** (FK) is a column that holds another table's primary key, like the `CategoryID` in `products`: it says which category a product belongs to.

Two things to watch for:
- **`Orders.ShipVia`** holds the shipper's ID: it matches **`Shippers.ShipperID`**, even though the names differ.
- **`Order Details`** has a space in its name. Wrap it in backticks: `` `order details` ``.

## Stuck?

| Problem | Fix |
|---|---|
| `sakila` or `northwind` doesn't show up | Hover over **SCHEMAS** and click the refresh icon. Still missing? Check the Output tab for errors, and run the script again. |
| The data script fails with `Table 'sakila.actor' doesn't exist` | Run `sakila-schema.sql` first, then `sakila-data.sql`. |
| A script stops part way | Read the first error in Output. Then run the whole script again: it starts over cleanly. |
| Workbench froze (the spinning wheel, nothing responds) | You probably opened `Northwind.MySQL8.sql` in a tab. Force-quit Workbench and load Northwind from the command line (section 2). |
| `command not found` or `No such file or directory` from `mysql` | Run `ls`: the `.sql` file must be in your current folder. Copy the command exactly, quotes included. |
| Windows: `mysql.exe: No such file or directory`, or a strange error from the command | The `*` in the command didn't find exactly one MySQL folder. List what's there: `ls "/c/Program Files/MySQL/"`. Then put the exact folder name in place of `MySQL Server *`, for example `"/c/Program Files/MySQL/MySQL Server 26.10/bin/mysql.exe"`. Two `MySQL Server` folders? Use the newest. None? Search File Explorer for `mysql.exe`. |
| `Access denied for user 'root'` | Wrong password. It wants your **MySQL** root password (the one Workbench uses), not your computer's. Run the command again. |
| Several results came back, not one | You pressed **Cmd+Enter** (Run Script). Use **Cmd+Shift+Enter** (section 4). |
| `Duplicate entry` after running a change file | Same thing: the whole file ran again. Run the Northwind script to start over. |
| Something else | Screenshot the whole Workbench window, Output tab included, and post it in the class chat or bring it to the [Help Desk](/handouts/help-desk). |
