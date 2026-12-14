---
publish: true
title: Mon 12/21
section: Daily Checklists
---

# Monday 12/21: Today's Checklist

**Today:** your products bring their category along, in **one** database query instead of nine. Then you build a full API for Northwind's **orders** on your own, which is good practice for **Assessment 3** at 3:00.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] **Assessment 3** is **today at 3:00**: SQL, JDBC and Spring Boot. It's open book: only the resources on the [Assessment Policy](/java-academy-docs/handouts/assessment-policy){target="_blank"}.
- [ ] Your `northwind-api` runs, and Part 5's test is green (not yet? Finish it first: Part 6's Step 6 builds on it)

## Morning: one query, then orders (3 hours 25 min)

- [ ] **Instructor demo: Lazy Loading and the Fetch Join** (25 min): 600 cities cost 110 queries; a `LEFT JOIN FETCH` makes it one. Code: [sakila-api-8-fetch-join](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-8-fetch-join){target="_blank"}

**[Northwind API: Part 6](/java-academy-docs/handouts/northwind-api-part-6){target="_blank"}** (1 hour 30 min)

- [ ] A `Category` entity, and `Product` has a lazy `@ManyToOne` to it
- [ ] You counted **9** selects for `GET /api/products` before the fetch join, and **1** after
- [ ] `GET /api/products/1` shows Chai's category, with no `hibernateLazyInitializer`
- [ ] `ProductRepositoryTest` is green again (it saves the categories first)
- [ ] Commit and push

**[Northwind API: Part 7](/java-academy-docs/handouts/northwind-api-part-7){target="_blank"}** (1 hour 30 min now, more after lunch). Orders, on your own, with your product code as the model.

- [ ] The `Order` entity, all 14 columns
- [ ] `OrderRepository` and `OrderService`
- [ ] Commit and push after each one that works

> [!TIP] Copy the pattern, not the code
> Open each `Product` class next to the `Order` one you're writing. Write each method yourself, reading the product version line by line. If you just copy, paste and rename, you won't remember it at 3:00.

## After lunch: finish orders (1 hour 30 min)

- [ ] `OrderController`, with all seven endpoints
- [ ] Part 7's eight Insomnia requests give the expected results
- [ ] Commit and push
- [ ] **Optional, if Part 7 is done:** anything left of StagePass (BUG-01 to BUG-05), each on its own branch, merged into `main`

## Assessment 3 review (30 min)

The **[Assessment 3 Review](https://wayground.com/join?gc=05072107){target="_blank"}** one more time (code **0507 2107** at **joinmyquiz.com**). It closes at 3:00.

- [ ] Take it open book, with only the resources on the Assessment Policy (no AI, no search engines)
- [ ] Write down anything you still miss
- [ ] Bring your questions: we go over them together before the assessment

## Assessment 3 (1 hour)

- [ ] Close everything that isn't on the [Assessment Policy](/java-academy-docs/handouts/assessment-policy){target="_blank"}'s **Can reference** list
- [ ] Take **Assessment 3**

## Finished early?

- [ ] Part 6's and Part 7's **Finished early?** lists: a fetch join for the category list, the supplier, unshipped orders, orders by country
- [ ] The StagePass bonus features, FEAT-01 to FEAT-05 (8w pp. 11–17), one branch each

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Part 6's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-6#stuck){target="_blank"}:** `Column 'CategoryID' is duplicated`, `Could not resolve root entity`, the test's `Referential integrity` error.
- **Part 7's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-7#stuck){target="_blank"}:** `Unknown column`, a 400 for `ALFKI`, a foreign key error on POST.

## End of day

- [ ] Part 6 works and is pushed
- [ ] Part 7: as far as you got, committed and pushed (Steps 1–5 and the first five requests is a good day). Tuesday has time to finish it before Part 8
- [ ] Assessment 3 is done
