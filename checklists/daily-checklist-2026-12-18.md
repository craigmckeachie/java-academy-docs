---
publish: true
title: Fri 12/18
section: Daily Checklists
---

# Friday 12/18: Today's Checklist

**Today:** most of the day is **StagePass**: finish all five bugs, each on its own branch. Then we review together for **Assessment 3** (Monday at 3:00), and you fill out the Friday survey.

**Today's target:** BUG-01 to BUG-05 fixed and pushed before the Assessment 3 review. The bonus features are extra.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] `stagepass` runs, and your fixes from yesterday are pushed
- [ ] **Assessment 3** is **Monday 12/21 at 3:00**: SQL, JDBC and Spring Boot. Read the [Assessment Policy](/java-academy-docs/handouts/assessment-policy){target="_blank"} if you haven't.
- [ ] The **Friday survey** is this afternoon (the link will be in Teams)

## Morning: StagePass bugs (3 hours 25 min)

**[StagePass](/java-academy-docs/handouts/stagepass){target="_blank"}**: keep going from where you stopped. The tickets are on Workbook 8w pp. 6–10.

- [ ] **BUG-01:** POSTs return **201 Created**
- [ ] **BUG-02:** booking tickets lowers the concert's available seats
- [ ] **BUG-03:** DELETEs return **204 No Content**
- [ ] **BUG-04:** a booking's `totalPrice` is the number of tickets × the ticket price
- [ ] **BUG-05:** `/api/bookings/concert/3` gives only concert 3's bookings
- [ ] Each fix is on its own branch (`bug-04`), committed with the ticket in the message (`Fix BUG-04: ...`), merged into `main`, and `main` is pushed

> [!TIP] Branch, reproduce, find, fix, test, commit, merge
> For each bug: make a branch from `main` (`bug-01`), then see the wrong answer in Insomnia. Put a breakpoint in the layer the ticket names, start with **Debug**, and step until a value is wrong. Fix it, restart, send the request again, and commit on the branch. Then check out `main`, merge the branch into it, and push. The steps are on the StagePass page (Step 4).

## After lunch: finish up (1 hour 30 min)

- [ ] Any bug that's left, then check every row of the StagePass page's [**"After your fix"** table](/java-academy-docs/handouts/stagepass#step-4-fix-the-bugs-one-at-a-time){target="_blank"} one last time. **Restart before each row:** each one expects fresh data, and the rows change each other's data.
- [ ] All five done? The bonus features in **Finished early?** (below)
- [ ] Anything else from this week that isn't pushed yet: Northwind API Parts 1–5 (in the sidebar, under **Exercises & Workshops → Week 10**), `demo-backend`

## Together: Assessment 3 review (45 min)

Practice for Monday with the **[Assessment 3 Review](https://wayground.com/join?gc=05072107){target="_blank"}** on Wayground. If the link asks for a code, go to **joinmyquiz.com** and enter **0507 2107**. Use your real first name. It's open until **Monday 12/21 at 3:00**, with unlimited tries.

**Take it on your own** (about 30 min):

- [ ] **Practice the way you'll take the assessment:** open book, using only the resources on the [Assessment Policy](/java-academy-docs/handouts/assessment-policy){target="_blank"} (your notes, the workbooks, the listed docs sites, code on GitHub, IntelliJ or MySQL Workbench). **No AI chatbots and no search engines.** Notice which topics you had to look up: those go on your list too.
- [ ] After each question, **read the answer**, even when you got it right
- [ ] Write down the topics you missed. Assessment 3 covers:
  - **SQL:** `SELECT`, `WHERE`, `LIKE`, `COUNT`, `GROUP BY`, `JOIN`, `INSERT`, `UPDATE`
  - **JDBC:** connection URLs, `PreparedStatement`, and SQL injection
  - **Spring:** `@RestController`, HTTP verbs and status codes, `ResponseEntity`, `@Entity`, and a JPA repository's CRUD methods

**Questions together** (about 15 min):

- [ ] Bring one question from your list

**Over the weekend:**

- [ ] Look up each missed topic: Workbook 7a for SQL and JDBC; this week's Northwind API pages and Workbook 8a for Spring; or reread that demo's code on GitHub (the links are on this week's checklists)
- [ ] **Take it again** until you score **80% or higher**

## Late afternoon: the Friday survey (30 min)

- [ ] Fill out the **Friday survey** (the link is in Teams). Be honest: it shapes how next week runs.

## Wrap-up (15 min)

- [ ] Everything from this week is committed and pushed, and every repo's link is on the class GitHub sheet

## Finished early?

- [ ] The StagePass bonus features, FEAT-01 to FEAT-05 (8w pp. 11–17), in order, one branch each
- [ ] Northwind API: Part 5's **Finished early?** list: a second test, then Product → Category with `@ManyToOne`
- [ ] Explain the layers out loud: what does the controller, the service and the repository each do in StagePass? Or have an AI quiz you on this week's topics (Flipped Interaction)

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **StagePass's [Stuck? table](/java-academy-docs/handouts/stagepass#stuck){target="_blank"}:** port 8080 in use, `Access denied`, a POST that gives 400, 415 or 500, a DELETE that gives 500, data that disappeared.

## End of day

- [ ] `stagepass`: BUG-01 to BUG-05 fixed, each merged into `main`, pushed
- [ ] Your missed review topics are written down, to look up before Monday
- [ ] The Friday survey is done
