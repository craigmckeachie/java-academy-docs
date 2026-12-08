---
publish: true
title: Tue 12/8
section: Daily Checklists
---

# Tuesday 12/8: Today's Checklist

**Today:** more ways to filter, then **aggregates** (counting, adding up, averaging) and **grouping**. After lunch you commit with **Git commands** for the first time, and then you **join** two tables.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] **Capstone 2 follow-ups are due now.** Pushed? Tell your instructor if something's still open.
- [ ] `basic-queries.sql` (questions 1–7 at least) is pushed

## Morning: BETWEEN, LIKE, NULL, DISTINCT (Workbook 7a §2-1, 1 hour 20 min)

**Instructor demo: Filtering.** Watch first; the finished code is [filtering-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/filtering/solutions/filtering-demo.sql){target="_blank"}. Then read pp. 39–47.

- [ ] **Basic Queries, questions 8–16** (p. 50), in `basic-queries.sql`
- [ ] Q16 (Tokyo Traders): look up its `SupplierID` in `suppliers` first, then use that number in the products query
- [ ] Save in Workbench. Don't commit yet: after lunch you make the repo with Git commands

> [!TIP] Remember
> `BETWEEN 2000 AND 2500` includes both ends. `LIKE '%manager%'` finds "manager" anywhere (`%` = any characters). For NULL, write `IS NULL` or `IS NOT NULL`: `= NULL` never matches.

## Late morning: aggregates and grouping (Workbook 7a §3-1 and §3-2, 2 hours)

**Instructor demo: Aggregates.** Watch first; the finished code is [aggregates-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/aggregates/solutions/aggregates-demo.sql){target="_blank"}. Then read pp. 53–57.

- [ ] Start a new file, **`aggregates-and-grouping.sql`**, in `sql-exercises`, with `USE northwind;` at the top
- [ ] **Aggregates and Grouping, questions 1–5** (p. 66)
- [ ] **Save it, but don't commit it.** It's your practice file for this afternoon's Git commands.

**Instructor demo: Grouping.** Watch first; the finished code is [grouping-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/grouping/solutions/grouping-demo.sql){target="_blank"}. Then read pp. 59–65.

- [ ] **Questions 6–9**, same file. Q6–Q8 need only `products`. Q9 multiplies two columns and names the result with `AS`.

> [!TIP] Remember
> `GROUP BY` makes one row per group, and the aggregate runs once per group. `WHERE` filters **rows** (before grouping); `HAVING` filters **groups** (after). The order: `SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY`.

## After lunch: Git commands (40 min)

A We Do: [SQL Exercises Repo](/java-academy-docs/handouts/sql-exercises-repo){target="_blank"}, **Part 2**. You make `sql-exercises` a Git repo and put it on GitHub, all with commands.

- [ ] `git init -b main`, then `git status`, `git add` and `git commit -m "..."` for `basic-queries.sql` and `aggregates-and-grouping.sql`
- [ ] A new, empty `sql-exercises` repo on GitHub, then its three lines (`git remote add`, `git branch -M main`, `git push -u origin main`)
- [ ] Your commit is on GitHub, and the repo link is on the class GitHub sheet
- [ ] **From now on, commit `sql-exercises` with commands.** (Java projects stay in IntelliJ.)

## Afternoon: joins (Workbook 7a §4-1, 1 hour 25 min)

**Instructor demo: Inner Join.** Watch first; the finished code is [inner-join-demo.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/joins/solutions/inner-join-demo.sql){target="_blank"}. Then read pp. 74–77 and the [SQL Joins](/java-academy-docs/handouts/sql-joins){target="_blank"} page, sections 1–3.

- [ ] Run [join-demo-setup.sql](https://github.com/craigmckeachie/java-academy-demos/blob/main/sql/workbook7a/joins/join-demo-setup.sql){target="_blank"} once, the whole file (you'll use it again tomorrow)
- [ ] New file **`joins.sql`**: **Joins Exercise 3, questions 1–3** (p. 83)
- [ ] Commit and push with Git commands

> [!TIP] Keep the diagram open
> The [Northwind diagram](/java-academy-docs/handouts/mysql-workbench#the-northwind-tables){target="_blank"} shows which column connects two tables: each line goes from a primary key to a foreign key. `products.CategoryID = categories.CategoryID`.

## Finished early?

- [ ] **Nested Queries** (p. 71), optional: a query inside a query. Read pp. 68–70 first.
- [ ] W3Schools practice (pp. 66, 83): Functions, GROUP BY, JOIN
- [ ] [SQL Murder Mystery](https://mystery.knightlab.com/){target="_blank"}: solve a crime with joins
- [ ] [SQLBolt](https://sqlbolt.com/){target="_blank"}, lessons 1–8

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Several results came back, not one?** **Cmd+Enter** runs the whole tab. Click inside the query and press **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**.
- **`Invalid use of group function`?** An aggregate in `WHERE`. Use `HAVING` for conditions on `COUNT(...)`, `SUM(...)` and so on.
- **`isn't in GROUP BY`?** Every column in the `SELECT` must be in the `GROUP BY` or inside an aggregate.
- **`... is ambiguous`?** The column is in both joined tables: write `table.column`.
- **Git command trouble?** The [Stuck? table](/java-academy-docs/handouts/sql-exercises-repo#stuck){target="_blank"} on the repo page.

## End of day

- [ ] `basic-queries.sql` (all 16), `aggregates-and-grouping.sql` (all 9) and `joins.sql` (Q1–3, or as far as you got) are pushed
