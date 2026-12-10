---
publish: true
title: Week 9
section: Stretch Goals
---

# Week 9 Stretch Goals

For when you've **finished the required exercises** and want more. Stretch work never replaces the required exercises; do those first.

**Pick what interests you.** You don't need to do them all. **Level Up** goes a bit further; **Challenge** pushes harder.

## What "done" means for stretch work

- [ ] SQL: each query has a comment saying what it answers, and you checked the result makes sense (spot-check a row by hand)
- [ ] Java: it runs, and it handles weird input without crashing
- [ ] **You can explain every line** to your instructor. That's the rule even if AI helped you understand something.
- [ ] Committed and pushed. Tell your instructor what you tried; they'll review it with you.

## Monday: SELECT, ORDER BY, WHERE (Workbook 7a §1–§2)

- **Level Up:** the W3Schools practice on p. 48 (SELECT, ORDER BY, WHERE).
- **Level Up:** [SQL Island](https://sql-island.informatik.uni-kl.de/): a game where every move is a `SELECT` (switch the language to English at the top).
- **Challenge:** write five questions of your own about Sakila's `film` table, then the queries that answer them, in a `sakila-questions.sql` file in `sql-exercises`.

## Tuesday: aggregates, grouping, joins (Workbook 7a §3–§4)

- **Level Up:** **Nested Queries** (p. 71): a query inside a query. Read pp. 68–70 first.
- **Level Up:** [SQLBolt](https://sqlbolt.com/), through lesson 12 (grouping and joins).
- **Challenge:** [SQL Murder Mystery](https://mystery.knightlab.com/): solve a crime with joins and `WHERE`. Keep your queries in a `murder-mystery.sql` file.

## Wednesday–Thursday: changing data, JDBC, PreparedStatement (Workbook 7a §5–§6)

- **Level Up:** NorthwindTraders Part 2 (formatting) and Part 3 (the menu), pp. 124–125.
- **Level Up:** AI for test data (pp. 99–101): write a `CREATE TABLE` for something you know (games, songs, recipes; p. 97 shows how), ask an AI for 10 `INSERT` statements, **read every one** before you run it, and fix anything wrong by hand. Write in a comment what you had to fix.
- **Challenge:** NorthwindTraders: add a menu option that searches products by part of their name, with `LIKE ?` and `setString(1, "%" + text + "%")` (p. 120).
- **Challenge:** [Lost at SQL](https://lost-at-sql.therobinlord.com/), the [DataLemur SQL game](https://datalemur.com/sql-game), or [Pokémon SQL Academy](https://www.skills4-it.nl/online-leeromgeving/pokemon-sql-academy/).

## Optional: MangoMusic (Workshop 7w)

- **Level Up:** set it up and fix Bugs #2, #5 and #3 ([MangoMusic page](/java-academy-docs/handouts/mangomusic-workshop){target="_blank"}), then #4, #1 and #6, in that order.
- **Challenge:** Feature #1, the Album Performance Leaderboard (p. 8). Write and check the SQL in Workbench first, then add it to `ReportsDao`.

## More practice

- [SQL Police Department](https://sqlpd.com/): solve cases with SQL.
- Workbook 7a, Module 7 (pp. 131–135): more SQL features and a practice repository.

---

## Career tracks: shape your stretch work around an internship area

Pick the area you're most interested in and give your stretch work that flavor:

| Internship area | Flavor this week |
|---|---|
| **Software Testing & Automation / Quality Assurance Analysis** | Testers query databases all the time to check what an app saved. After each MangoMusic fix, write the SQL that proves the data the app showed was right. |
| **Application Development** | Sketch the tables you'd need for your Capstone 2 shop (orders, items, toppings), with primary and foreign keys, like the Northwind diagram. |
| **Production Support** | Keep a `debugging-notes.md`: every SQL error code you hit this week (1046, 1054, 1064, 1175...), what caused it, and the fix. |
| **Software Project Management** | Turn MangoMusic's tickets into cards on a board, with a priority and an estimate each. Afterwards, compare the estimates with what happened. |
| **DevOps / Automation** | Run a SQL script from the command line: `mysql -u root -p < file.sql`. Why would a deploy script do it this way instead of with Workbench? |
| **Server/Cloud or Mobile App Development** | Notice MangoMusic's layers: screens call DAOs, DAOs talk to the database. Next week's Spring Boot apps use the same layers. |
