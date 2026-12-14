---
publish: true
title: Thu 12/17
section: Daily Checklists
---

# Thursday 12/17: Today's Checklist

**Today:** two new ideas in the morning. A **test** that checks your repository for you, and **`@ManyToOne`**, which turns a foreign key number into a real object. You write one test for your Northwind API, then open **StagePass**, an app with five bugs to find and fix. StagePass continues tomorrow.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## Morning: one test, one relationship (1 hour 15 min)

- [ ] **Instructor demo: One Repository Test** (25 min): `@DataJpaTest` on an empty in-memory database; arrange, act, assert; a red test on purpose. Code: [sakila-api-6-repository-test](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-6-repository-test){target="_blank"}
- [ ] **Instructor demo: @ManyToOne** (25 min): a city gets a whole `Country` instead of a `countryId`, and a search that follows it. Code: [sakila-api-7-many-to-one](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-7-many-to-one){target="_blank"}

**[Northwind API: Part 5](/java-academy-docs/handouts/northwind-api-part-5){target="_blank"}** (25 min now, 30 more after lunch). Read Workbook 8a p. 118 first.

- [ ] The two test dependencies are in `pom.xml`, and Maven is reloaded
- [ ] `ProductRepositoryTest` arranges three products, two in category 1

## After lunch: finish the test, then StagePass (3 hours)

**Northwind API: Part 5, continued** (30 min):

- [ ] `ProductRepositoryTest` is **green**. You saw it go red (`expected: <3> but was: <2>`) and back to green
- [ ] Commit and push

- [ ] **Instructor kickoff: StagePass** (20 min): set it up with `${DB_PASSWORD}`, tour its layers, and reproduce BUG-01 together.

**[StagePass](/java-academy-docs/handouts/stagepass){target="_blank"}** (2 hours 10 min today, more tomorrow). Read Workbook 8w pp. 2–10 as you go.

- [ ] Stop your other Spring apps first: StagePass also uses port 8080
- [ ] `stagepass` runs, with `${DB_PASSWORD}` in `application.properties`, **not** your password
- [ ] A `.gitignore` with `target/` and `.idea/`, **before** you share it
- [ ] On GitHub as a **public** repo, `stagepass`, and linked on the class GitHub sheet
- [ ] **BUG-01** fixed on branch `bug-01`, merged into `main`, pushed
- [ ] **BUG-02** fixed on branch `bug-02`, merged into `main`, pushed
- [ ] **BUG-03** fixed on branch `bug-03`, merged into `main`, pushed
- [ ] BUG-04 and BUG-05: as far as you get; most of tomorrow is for StagePass too

> [!TIP] Branch, reproduce, find, fix, test, commit, merge
> For each bug: make a branch from `main` (`bug-01`), then see the wrong answer in Insomnia. Put a breakpoint in the layer the ticket names, start with **Debug**, and step until a value is wrong. Fix it, restart, send the request again, and commit on the branch. Then check out `main`, merge the branch into it, and push. The steps are on the StagePass page (Step 4).

## Finished early?

- [ ] Part 5's **Finished early?** list: a second test, then Product → Category with `@ManyToOne`
- [ ] All five StagePass bugs done? The bonus features, starting with FEAT-01 (8w p. 12)

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Part 5's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-5#stuck){target="_blank"}:** a red `DataJpaTest`, `Table "PRODUCTS" not found`, `Access denied` from Spring's own test.
- **StagePass's [Stuck? table](/java-academy-docs/handouts/stagepass#stuck){target="_blank"}:** port 8080 in use, `Unknown database`, a POST that gives 400, data that disappeared.

## End of day

- [ ] `northwind-api` Part 5's test is green and pushed
- [ ] `stagepass` is public on GitHub and linked on the sheet
- [ ] At least BUG-01 to BUG-03 fixed, each on its own branch, merged into `main`, pushed
