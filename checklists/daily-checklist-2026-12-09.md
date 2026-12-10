---
publish: true
title: Wed 12/9
section: Daily Checklists
---

# Wednesday 12/9: Today's Checklist

**Today:** joins across three tables and **outer joins** in the morning, then **changing data** (`INSERT`, `UPDATE`, `DELETE`). After lunch, you set up your first **JDBC** project: two dependencies and the database password in an environment variable.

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

> [!NOTE] Moved to tomorrow
> Your first query (JDBC) and the PreparedStatement are on **Thursday**. Today ends with JDBC Setup.

## Finished early?

- [ ] Read ahead for tomorrow: pp. 107–116 (your first query)
- [ ] Joins question 4, or Nested Queries (p. 71)
- [ ] [SQL Murder Mystery](https://mystery.knightlab.com/){target="_blank"}, [Lost at SQL](https://lost-at-sql.therobinlord.com/){target="_blank"}

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **`Access denied ... (using password: NO)`?** `DB_PASSWORD` isn't set for **this** program's run configuration. [Database Passwords: Stuck?](/java-academy-docs/handouts/database-passwords#stuck){target="_blank"}
- **`BasicDataSource` or `org.apache.commons` is red?** The dependency isn't in `pom.xml`, or Maven wasn't reloaded (the Maven icon, top right of the pom).
- **`Duplicate entry` (error 1062)?** You pressed **Cmd+Enter**, which ran every statement in the file again. Run one statement at a time with **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**. Data looks wrong? Run `Northwind.MySQL8.sql` again, from the command line.
- **Error 1175 (safe update mode)?** Your `UPDATE` or `DELETE` needs a `WHERE` on the ID.
- **A join gives thousands of rows?** The `ON` is missing or joins the wrong columns. Check the [Northwind diagram](/java-academy-docs/handouts/mysql-workbench#the-northwind-tables){target="_blank"}.

## End of day

- [ ] `sql-exercises` has `joins.sql` and `insert-update-delete.sql`, pushed with Git commands
- [ ] `northwind-traders` (JDBC Setup) is pushed and linked on the class GitHub sheet, with no password in the code
