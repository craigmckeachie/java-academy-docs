---
publish: true
title: Thu 12/17
section: Daily Checklists
---

# Thursday 12/17: Today's Checklist

**Today:** in the morning, you add a **new endpoint** to `demo-backend`. After lunch comes **`@ManyToOne`**, which turns a foreign key number into a real object. Then you open **StagePass**, an app with five bugs to find and fix. StagePass continues tomorrow.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

> [!NOTE] One checkbox per exercise
> The steps are on the exercise's page. At the bottom of that page, **Are you done?** lists what to check before you check it off here.

## Morning: add an endpoint (1 hour 15 min)

- [ ] **Instructor demo: Add an Endpoint** (20 min): a new search by company. Code: [demo-backend-3-add-endpoint](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-3-add-endpoint){target="_blank"}
- [ ] **Exercise: [Demo Backend: Add an Endpoint](/java-academy-docs/handouts/demo-backend-add-endpoint){target="_blank"}** (50 min). Read Workbook 8a pp. 92–93 first.

## After lunch: one relationship, then StagePass (3 hours)

- [ ] **Instructor demo: @ManyToOne** (25 min): a city gets a whole `Country` instead of a `countryId`, and a search that follows it. Code: [sakila-api-7-many-to-one](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-7-many-to-one){target="_blank"}
- [ ] **Instructor kickoff: StagePass** (20 min): set it up with `${DB_PASSWORD}`, tour its layers, and reproduce BUG-01 together.
- [ ] **Exercise: [StagePass](/java-academy-docs/handouts/stagepass){target="_blank"}**, Steps 1–3, then **BUG-01 to BUG-03** (2 hours 15 min). Read Workbook 8w pp. 2–10 as you go. Further along? Keep going: most of tomorrow is for StagePass too.

**Optional: One Repository Test** (25 min demo, right after the kickoff). Want to see how to test a repository? Stay in the main room. Everyone else: start StagePass. You can skip this, and the code is there to read later.

- **Instructor demo: One Repository Test:** `@DataJpaTest` on an empty in-memory database; arrange, act, assert; a red test on purpose. Code: [sakila-api-6-repository-test](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-6-repository-test){target="_blank"}
- **Its exercise: [Northwind API: Part 5](/java-academy-docs/handouts/northwind-api-part-5){target="_blank"}** (55 min), when your StagePass bugs are done

> [!TIP] Branch, reproduce, find, fix, test, commit, merge
> For each bug: make a branch from `main` (`bug-01`), then see the wrong answer in Insomnia. Put a breakpoint in the layer the ticket names, start with **Debug**, and step until a value is wrong. Fix it, restart, send the request again, and commit on the branch. Then check out `main`, merge the branch into it, and push. The steps are on the StagePass page (Step 4).

## Finished early?

- All five StagePass bugs done? The bonus features, starting with FEAT-01 (8w p. 12)
- The optional [Northwind API: Part 5](/java-academy-docs/handouts/northwind-api-part-5){target="_blank"}: one repository test
- Add an Endpoint's **Finished early?** list, with the workbook's Insomnia exercises (8a pp. 76–79)

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Add an Endpoint's [Stuck? table](/java-academy-docs/handouts/demo-backend-add-endpoint#stuck){target="_blank"}:** a 404 on the new URL, a search that ignores the name.
- **StagePass's [Stuck? table](/java-academy-docs/handouts/stagepass#stuck){target="_blank"}:** port 8080 in use, `Unknown database`, a POST that gives 400, data that disappeared.

## End of day

- [ ] Every exercise above is checked off, and its last commit is on GitHub
