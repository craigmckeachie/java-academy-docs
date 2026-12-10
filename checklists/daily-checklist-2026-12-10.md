---
publish: true
title: Thu 12/10
section: Daily Checklists
---

# Thursday 12/10: Today's Checklist

**Today (short day):** your **Java program** runs SQL for the first time (JDBC), and after lunch you learn the one rule that keeps it safe: the **PreparedStatement**.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] **JDBC Setup** from yesterday is pushed: `northwind-traders` has both dependencies, and `App` prints **`DB_PASSWORD is set`**. Not yet? Do it first ([yesterday's checklist](/java-academy-docs/checklists/daily-checklist-2026-12-09#after-lunch-jdbc-setup-workbook-7a-§6-1-40-min){target="_blank"}).

## Morning: your first query (Workbook 7a §6-2, 1 hour 10 min)

**Instructor demo: JDBC.** Watch first; the finished code is [FirstQueryDemo.java](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook7a/jdbc/solutions/FirstQueryDemo.java){target="_blank"}. Then read pp. 107–116.

**NorthwindTraders Part 1, steps 3–5** (p. 117), in `northwind-traders`:

- [ ] Connect to Northwind (`jdbc:mysql://localhost:3306/northwind`), with `dataSource.setPassword(System.getenv("DB_PASSWORD"))`
- [ ] Select all products and print each product's name. Your password check can go once this works.
- [ ] **Before you push:** **Find in Files** for your password. **No results.**
- [ ] Commit and push

> [!NOTE] Part 2 is optional
> Part 2 (p. 124) formats the product list. Part 4 shows the same four columns, so you'll practice it there.

## After lunch: PreparedStatement and SQL injection (Workbook 7a §6-3 and §6-4, 1 hour 40 min)

**Instructor demo: PreparedStatement.** Watch first; the finished code is [SafeSearchDemo.java](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook7a/preparedstatements/solutions/SafeSearchDemo.java){target="_blank"}, and the unsafe one it replaces, [UnsafeSearchDemo.java](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook7a/preparedstatements/solutions/UnsafeSearchDemo.java){target="_blank"}. Then read pp. 119–129.

- [ ] **NorthwindTraders Part 4** (p. 130), in `northwind-traders`. **Skip Part 3's menu**: list the categories, then ask for a category id.
- [ ] Show that category's products (id, name, price, stock) with a **PreparedStatement**: `WHERE CategoryID = ?`
- [ ] Try all three of p. 130's test inputs. None may crash the program or show the wrong products.
- [ ] **Find in Files** for your password: **no results**. Then commit and push.

> [!TIP] Remember
> **Anything a user types goes into SQL through a `?`, never with `+`.** Put a `?` in the SQL, then `setInt(1, ...)` or `setString(1, ...)` before `executeQuery()`. The first `?` is number **1**.

## Catch-up (1 hour 15 min)

- [ ] **Check Insomnia (5 min):** open it and sign in with your GitHub account ([Check Insomnia Setup](/java-academy-docs/handouts/insomnia-setup){target="_blank"}). We use it from tomorrow on. Not installed? The page shows where the install steps are.
- [ ] **Read your exercise feedback (10 min):** your instructor sent you a **new link** in a Teams message. It's your private feedback page for this period, with the newest exercise on top. Fix anything it asks you to, then commit and push.
- [ ] Finish Part 4
- [ ] Any SQL exercise not pushed yet (`basic-queries.sql`, `aggregates-and-grouping.sql`, `joins.sql`, `insert-update-delete.sql`)? Finish and push it with Git commands.

> [!TIP] Done already?
> NorthwindTraders Part 2 or Part 3, Joins question 4, the optional [MangoMusic workshop](/java-academy-docs/handouts/mangomusic-workshop){target="_blank"}, or a game from the [Week 9 stretch goals](/java-academy-docs/stretch-goals/week-9-stretch-goals){target="_blank"}.

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **`Access denied ... (using password: NO)`?** `DB_PASSWORD` isn't set for **this** program's run configuration. [Database Passwords: Stuck?](/java-academy-docs/handouts/database-passwords#stuck){target="_blank"}
- **`BasicDataSource` or `org.apache.commons` is red?** The dependency isn't in `pom.xml`, or Maven wasn't reloaded (the Maven icon, top right of the pom).
- **`Unknown database 'northwind'`?** The URL's database name, or Northwind isn't installed: check Workbench.
- **Part 4 crashes on `1 OR 1=1`?** `Integer.parseInt` throws a `NumberFormatException` on text that isn't a number. Catch it (Week 3's `try`/`catch`) and ask again.
## End of day

- [ ] `northwind-traders` (Parts 1 and 4) is pushed, with no password in the code
- [ ] Every `sql-exercises` file is pushed
- [ ] Insomnia opens, and you're signed in
