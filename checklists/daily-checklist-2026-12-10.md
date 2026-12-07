---
publish: true
title: Thu 12/10
section: Daily Checklists
---

# Thursday 12/10: Today's Checklist

**Today (short day):** finish **NorthwindTraders Part 4** in the morning and set up **MangoMusic** before lunch. After lunch, you fix real bugs in someone else's JDBC app: a wrong column name, a SQL injection, and a mixed-up parameter.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## Morning: finish NorthwindTraders Part 4 (45 min)

- [ ] **NorthwindTraders Part 4** (p. 130) runs: list the categories, ask for an id, show that category's products with a **PreparedStatement**
- [ ] All three of p. 130's test inputs: none crashes the program or shows the wrong products
- [ ] **Find in Files** for your password: **no results**. Then commit and push.
- [ ] Any SQL exercise not pushed yet (`basic-queries.sql`, `aggregates-and-grouping.sql`, `joins.sql`, `insert-update-delete.sql`)? Finish and push it with Git commands.

> [!TIP] Done already?
> NorthwindTraders Part 2 or Part 3, Joins question 4, or a game from the [Week 9 stretch goals](/java-academy-docs/stretch-goals/week-9-stretch-goals){target="_blank"}.

## Before lunch: MangoMusic setup (25 min)

Follow **Setup** on the [MangoMusic: 2-Hour Version](/java-academy-docs/handouts/mangomusic-workshop){target="_blank"} page.

- [ ] Unzip `mangomusic-cli-broken.zip` into `workbook-7` and open the folder in IntelliJ
- [ ] Create the `mangomusic` database from `db/mangomusic_dbdump.sql` (it's big: give it a few minutes)
- [ ] Change one line in `DatabaseConfig` to `System.getenv("DB_PASSWORD")`, and set `DB_PASSWORD` in `Main`'s run configuration
- [ ] Run `Main`: the home menu appears, with no connection error
- [ ] **Share Project on GitHub** (public) and link it on the class GitHub sheet

## After lunch: MangoMusic bugs (Workshop 7w, 2 hours)

After your **instructor's MangoMusic kickoff**, work the tickets in this order. Read the ticket, make the bug happen, fix it, make it happen again, and **commit once per bug**.

- [ ] **Bug #2**: View Artist Albums (p. 6)
- [ ] **Bug #5**: Find Albums by Genre, the SQL injection (p. 7). Use a `?` and a setter, like Wednesday's demo.
- [ ] **Bug #3**: User Search (p. 6)
- [ ] Push. The repo's commit list shows one commit per bug.

> [!NOTE] Not this week
> **Features #2–#4 and the Bonus tickets: skip them.** Bugs #4, #1 and #6, then Feature #1, are optional, in that order.

## Check-in and wrap-up (1 hour)

- [ ] Check-in: one volunteer shows Bug #5 before and after
- [ ] Catch up on anything above that isn't pushed yet

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **The database script takes forever, or Workbench freezes?** Use the command line instead ([MangoMusic: Setup](/java-academy-docs/handouts/mangomusic-workshop#setup-before-lunch-about-25-minutes){target="_blank"}).
- **`Access denied ... (using password: NO)`?** `DB_PASSWORD` isn't set in **`Main`**'s run configuration, or `DatabaseConfig` still reads `db.password`.
- **A `SQLException` you don't understand?** Read its message out loud, then compare the column names in the Java with the real table in Workbench.

## End of day

- [ ] `northwind-traders` (Parts 1 and 4) is pushed, with no password in the code
- [ ] `mangomusic` is on GitHub, linked on the sheet, with Bugs #2, #5 and #3 fixed and pushed
- [ ] Every `sql-exercises` file is pushed
