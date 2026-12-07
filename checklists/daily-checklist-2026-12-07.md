---
publish: true
title: Mon 12/7
section: Daily Checklists
---

# Monday 12/7: Today's Checklist

**This week:** **SQL**, the language for asking a database questions (Workbook 7a). Monday to Wednesday morning you write queries; Wednesday afternoon you run them from Java; Thursday afternoon is a short debugging workshop. Friday starts Spring Boot.

**Today:** what a database is, then you install two practice databases **together with your instructor**, look around one of them in groups, write your first queries, and end with a few command-line basics.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] **Capstone 2 follow-ups:** check **Teams** for a message from your instructor, and your notes from demo day. Anything you were asked to fix or finish is due at the **start of class tomorrow (Tuesday)**.
- [ ] Car Dealership part 2 and TurtlePainter are now **optional**. Nothing to do if you didn't finish them.

## Morning: databases (Workbook 7a §1-1, 20 min)

**Instructor talk: Relational Databases.** No computer work yet: listen, and ask questions in chat. Your instructor starts with a spreadsheet you already know, then the Northwind tables.

To review later: [Database Words](/java-academy-docs/handouts/database-terms){target="_blank"} is the same spreadsheet with every new word labeled, and Workbook 7a pp. 6–13 cover the same ideas. The [Northwind diagram](/java-academy-docs/diagrams/northwind.svg){target="_blank"} shows the real tables.

> [!TIP] Remember
> A **table** is like a spreadsheet tab (or a class), a **column** like a field, a **row** like one object. A **primary key** identifies one row (`ProductID`). A **foreign key** holds another table's primary key (`CategoryID` in `products`), and that's how tables connect.

## Install Sakila and Northwind, together (40 min)

We do this step by step, together. Follow along with the [MySQL Workbench](/java-academy-docs/handouts/mysql-workbench){target="_blank"} page, section 2.

- [ ] Download `sakila-db.zip` and `Northwind.MySQL8.sql.zip` from the Week 9 materials in Brightspace, and unzip them
- [ ] Run `sakila-schema.sql`, then `sakila-data.sql`, in Workbench: **+ → Open Script…**, then the blue **⚡ Run** button
- [ ] Load `Northwind.MySQL8.sql` **from the command line**, not Workbench (it freezes Workbench): [section 2](/java-academy-docs/handouts/mysql-workbench#run-the-northwind-script-from-the-command-line){target="_blank"}
- [ ] Hover over **SCHEMAS** and click its refresh icon: `sakila` and `northwind` are in the list
- [ ] Read [section 3](/java-academy-docs/handouts/mysql-workbench#_3-two-ways-to-run-sql){target="_blank"} (the two ways to run) and [section 4](/java-academy-docs/handouts/mysql-workbench#_4-the-common-mix-up-running-the-whole-file){target="_blank"} (running the whole file by mistake)

> [!IMPORTANT] Run one query at a time
> Click **inside** the query and press **Cmd+Shift+Enter** / **Ctrl+Shift+Enter** (**Run Current Statement**). Plain **Cmd+Enter** / **Ctrl+Enter** runs **every** query in the tab. The workbook says the opposite: it's for an older Workbench.

## Late morning: the Workbench tour (Workbook 7a §1-2, 25 min)

**Instructor demo: Working with Workbench.** Watch first. Afterwards, pp. 15–24 show the same steps (your Workbench 26 looks different from the pictures: the [MySQL Workbench](/java-academy-docs/handouts/mysql-workbench){target="_blank"} page has the new buttons).

## After lunch: Northwind in groups (20 min)

- [ ] In your breakout group: **Northwind Traders, Exercise 1** (p. 25), 15 minutes. Answer the questions by **looking**, not with SQL: expand tables under **SCHEMAS**, and right-click a table to see its rows (or run `SELECT * FROM products;`). Everyone looks in their own Workbench; one person writes the answers on paper or in a text file. **Nothing to turn in.** Be ready to share an answer when we come back, especially question 10.

## Afternoon: your first queries (Workbook 7a §2-1, 1 hour 45 min)

**Instructor demo: SELECT.** Watch first; the finished code is [select-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/select/solutions/select-demo.sql){target="_blank"}. Then read pp. 28–38.

- [ ] Set up your repo: [SQL Exercises Repo](/java-academy-docs/handouts/sql-exercises-repo){target="_blank"}, **Part 1**. You make the `workbook-7/sql-exercises` folder while saving your first file, `basic-queries.sql`, with `USE northwind;` at the top.
- [ ] **Basic Queries, questions 1–7** (p. 50), one comment above each. Questions that ask "what is the name..." can be answered in a comment.
- [ ] Commit and push in **IntelliJ** after every couple of questions (Workbench saves, IntelliJ commits)
- [ ] The repo link is on the class GitHub sheet

> [!NOTE] One file per exercise
> The workbook says to make a file for each question, or a repo for each exercise. We're doing **one file per exercise, in one repo**, with a comment above each question.

> [!TIP] Remember
> `SELECT` the columns, `FROM` the table, `WHERE` to filter, `ORDER BY` to sort (`DESC` for biggest first). Text goes in **single quotes**: `WHERE CategoryName = 'Seafood'`. End each query with `;`.

## End of the day: the command line (40 min)

**Instructor demo: the command line** (short), then the **[Command Line exercise](/java-academy-docs/handouts/command-line-exercise){target="_blank"}**: moving around, and making, copying, renaming and deleting files. No Git today.

- [ ] Steps 1–5 of the exercise
- [ ] Step 6: find your **`sql-exercises`** folder from the command line

## Finished early?

- [ ] Basic Queries questions 8–16 (we'll cover `BETWEEN`, `LIKE` and `DISTINCT` tomorrow morning, so look ahead at pp. 39–47)
- [ ] W3Schools practice (p. 48): SELECT, ORDER BY, WHERE
- [ ] [SQL Island](https://sql-island.informatik.uni-kl.de/){target="_blank"}: a game you play with `SELECT` (switch the language to English at the top)

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Workbench froze?** You probably opened Northwind in a tab. Force-quit it and load Northwind from the command line.
- **A script failed, or `sakila`/`northwind` isn't there?** [MySQL Workbench: Stuck?](/java-academy-docs/handouts/mysql-workbench#stuck){target="_blank"}
- **`Error Code: 1046. No database selected`?** Put `USE northwind;` at the top and run it, or right-click `northwind` under SCHEMAS → **Set as current database schema**.
- **Several results came back, not one?** You pressed **Cmd+Enter**, which runs the whole tab. Click inside the query and press **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**.
- **`Unknown column`?** Check the spelling under SCHEMAS: Northwind's columns are like `ProductName`, `UnitPrice`, `UnitsInStock`.
- **The command line says `No such file or directory`?** Run `pwd` and `ls`: you're probably in a different folder than you think.

## End of day

- [ ] `sql-exercises` is on GitHub with `basic-queries.sql` (questions 1–7 at least), and its link is on the class GitHub sheet
- [ ] Capstone 2 follow-ups are done, or you know what's left for tonight
