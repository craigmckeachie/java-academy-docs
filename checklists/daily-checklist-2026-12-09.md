---
publish: true
title: Wed 12/9
section: Daily Checklists
---

# Wednesday 12/9: Today's Checklist

**Today:** joins across three tables and **outer joins** in the morning, then **changing data** (`INSERT`, `UPDATE`, `DELETE`). After lunch, your **Java program** runs SQL for the first time (JDBC), and you learn the one rule that keeps it safe: the **PreparedStatement**.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] `basic-queries.sql`, `aggregates-and-grouping.sql` and `joins.sql` (Q1–3) are pushed with Git commands
- [ ] Make the **`shop`** database: on [shop-setup.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/joins/shop-setup.sql){target="_blank"}, click **Copy raw file** (the copy icon above the code), paste it into a new Workbench tab, and run it **all** (the blue **⚡ Run** button). Refresh SCHEMAS: `shop` is there. (It's yesterday's `join_demo` tables with a clearer name. We do this together at the start of class.)

## Morning: three tables and outer joins (Workbook 7a §4-1, 2 hours)

**Instructor demos: Inner Join (a short redo, on `shop`), then Outer Joins.** Watch first; the finished code is [inner-join-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/joins/solutions/inner-join-demo.sql){target="_blank"}, [outer-join-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/joins/solutions/outer-join-demo.sql){target="_blank"} and [northwind-joins-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/joins/solutions/northwind-joins-demo.sql){target="_blank"}. Then read pp. 77–81 and the [SQL Joins](/java-academy-docs/handouts/sql-joins){target="_blank"} page: section 2 (the pattern), then sections 4–7.

- [ ] `joins.sql` starts with `USE northwind;`
- [ ] For each question, fill in the pattern first: `table1`, `table2`, and the column they share
- [ ] **Joins, questions 1–3** (p. 83), if they aren't done yet
- [ ] **Joins, questions 5–6** (p. 83), in `joins.sql`
- [ ] Q5: orders connect to shippers through `orders.ShipVia = shippers.ShipperID` (different names, same ID)
- [ ] Q6: three tables: `orders`, `` `order details` `` (backticks: the name has a space) and `products`
- [ ] Commit and push with Git commands

> [!NOTE] Question 4 is optional
> It needs a query inside a query (Nested Queries, p. 68), which is optional this week.

> [!TIP] Remember
> `JOIN` means `INNER JOIN`: only rows that match. `LEFT JOIN` keeps **every** row of the first table; where nothing matches, the other table's columns are `NULL`.

## Late morning: changing data (Workbook 7a §5-1, 1 hour 25 min)

**Instructor demo: Changing Data.** Watch first; the finished code is [changing-data-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/changingdata/solutions/changing-data-demo.sql){target="_blank"}. Then read pp. 86–92.

- [ ] New file **`insert-update-delete.sql`**: **Insert, Update and Delete Exercise 2** (p. 93), on Northwind
- [ ] Run `DESCRIBE suppliers;` first: `SupplierID` is `auto_increment`, so leave it out of your `INSERT` and let MySQL pick it
- [ ] Right after the `INSERT`, `SELECT LAST_INSERT_ID();` gives your new `SupplierID`: use that ID in your `WHERE`s
- [ ] Commit and push with Git commands
- [ ] Northwind looks wrong afterwards? Run `Northwind.MySQL8.sql` again from the command line: it starts the database over ([how](/java-academy-docs/handouts/mysql-workbench#run-the-northwind-script-from-the-command-line){target="_blank"})

> [!WARNING] UPDATE and DELETE need a WHERE
> Without one, **every row** changes. Workbench's Safe Updates stops most of these (error 1175): add a `WHERE` that uses the ID. Want to try a change you can undo? [Try a change safely](/java-academy-docs/handouts/mysql-workbench#_9-try-a-change-safely-wednesday){target="_blank"}.

## After lunch: JDBC setup (Workbook 7a §6-1, 40 min)

**Instructor demo: JDBC Setup.** Watch first: adding two **dependencies** to `pom.xml`, and the database password in an **environment variable**. The finished code is [EnvironmentVariablesDemo.java](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook7a/jdbc/solutions/EnvironmentVariablesDemo.java){target="_blank"}. Then read pp. 104–106 and the [Database Passwords](/java-academy-docs/handouts/database-passwords){target="_blank"} page.

**JDBC Setup** (NorthwindTraders Part 1, steps 1–2, p. 117, plus a password check):

- [ ] A new Maven project, **`northwind-traders`**, in `workbook-7`, GroupId `com.pluralsight`, with a main class named `App`
- [ ] Add the two dependencies to `pom.xml`, below `</properties>`. Copy them from here (copying from the PDF can break the XML):

  ```xml
  <dependencies>
      <dependency>
          <groupId>com.mysql</groupId>
          <artifactId>mysql-connector-j</artifactId>
          <version>8.4.0</version>
      </dependency>
      <dependency>
          <groupId>org.apache.commons</groupId>
          <artifactId>commons-dbcp2</artifactId>
          <version>2.12.0</version>
      </dependency>
  </dependencies>
  ```
- [ ] Click **Load Maven Changes** (the Maven icon, top right of the pom). Both jars show up under **External Libraries**.
- [ ] In `App`, read the password with **`System.getenv("DB_PASSWORD")`** and print whether it's set and how many characters it has, like the demo. **Never print the password itself.**
- [ ] Run it: **`DB_PASSWORD is not set`**. Then set `DB_PASSWORD` in `App`'s run configuration ([how](/java-academy-docs/handouts/database-passwords#set-the-variable-in-intellij){target="_blank"}), and run again: **set**, with the right number of characters.
- [ ] Commit, push (IntelliJ is fine for Java projects), and link `northwind-traders` on the class GitHub sheet

> [!TIP] Finished early?
> In the Run/Debug Configurations window, **Edit configuration templates…** sets `DB_PASSWORD` once for every **new** run configuration. Make a second class with a `main` and check it gets the variable.

## After lunch: your first query (Workbook 7a §6-2, 45 min)

**Instructor demo: JDBC.** Watch first; the finished code is [FirstQueryDemo.java](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook7a/jdbc/solutions/FirstQueryDemo.java){target="_blank"}. Then read pp. 107–116.

**NorthwindTraders Part 1, steps 3–5** (p. 117), in `northwind-traders`:

- [ ] Connect to Northwind (`jdbc:mysql://localhost:3306/northwind`), with `dataSource.setPassword(System.getenv("DB_PASSWORD"))`
- [ ] Select all products and print each product's name. Your password check can go once this works.
- [ ] **Before you push:** **Find in Files** for your password. **No results.**
- [ ] Commit and push

> [!NOTE] Part 2 is optional
> Part 2 (p. 124) formats the product list. Part 4 shows the same four columns, so you'll practice it there.

## Afternoon: PreparedStatement and SQL injection (Workbook 7a §6-3 and §6-4, 1 hour 25 min)

**Instructor demo: PreparedStatement.** Watch first; the finished code is [SafeSearchDemo.java](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook7a/preparedstatements/solutions/SafeSearchDemo.java){target="_blank"}, and the unsafe one it replaces, [UnsafeSearchDemo.java](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook7a/preparedstatements/solutions/UnsafeSearchDemo.java){target="_blank"}. Then read pp. 119–129.

- [ ] **NorthwindTraders Part 4** (p. 130), in `northwind-traders`. **Skip Part 3's menu**: list the categories, then ask for a category id.
- [ ] Show that category's products (id, name, price, stock) with a **PreparedStatement**: `WHERE CategoryID = ?`
- [ ] Try all three of p. 130's test inputs. None may crash the program or show the wrong products.
- [ ] Commit and push. Not finished? It's first thing tomorrow.

> [!TIP] Remember
> **Anything a user types goes into SQL through a `?`, never with `+`.** Put a `?` in the SQL, then `setInt(1, ...)` or `setString(1, ...)` before `executeQuery()`. The first `?` is number **1**.

## Finished early?

- [ ] NorthwindTraders Part 2 (formatting) and Part 3 (the menu)
- [ ] Joins question 4, or Nested Queries (p. 71)
- [ ] [SQL Murder Mystery](https://mystery.knightlab.com/){target="_blank"}, [Lost at SQL](https://lost-at-sql.therobinlord.com/){target="_blank"}

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **`Access denied ... (using password: NO)`?** `DB_PASSWORD` isn't set for **this** program's run configuration. [Database Passwords: Stuck?](/java-academy-docs/handouts/database-passwords#stuck){target="_blank"}
- **`BasicDataSource` or `org.apache.commons` is red?** The dependency isn't in `pom.xml`, or Maven wasn't reloaded (the Maven icon, top right of the pom).
- **`Unknown database 'northwind'`?** The URL's database name, or Northwind isn't installed: check Workbench.
- **Part 4 crashes on `1 OR 1=1`?** `Integer.parseInt` throws a `NumberFormatException` on text that isn't a number. Catch it (Week 3's `try`/`catch`) and ask again.
- **`Duplicate entry` (error 1062)?** You pressed **Cmd+Enter**, which ran every statement in the file again. Run one statement at a time with **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**. Data looks wrong? Run `Northwind.MySQL8.sql` again, from the command line.
- **Error 1175 (safe update mode)?** Your `UPDATE` or `DELETE` needs a `WHERE` on the ID.
- **A join gives thousands of rows?** The `ON` is missing or joins the wrong columns. Check the [Northwind diagram](/java-academy-docs/handouts/mysql-workbench#the-northwind-tables){target="_blank"}.

## End of day

- [ ] `sql-exercises` has `joins.sql` and `insert-update-delete.sql`, pushed with Git commands
- [ ] `northwind-traders` (Part 1, and Part 4 or as far as you got) is pushed and linked on the class GitHub sheet, with no password in the code
