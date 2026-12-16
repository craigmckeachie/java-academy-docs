---
publish: true
title: Wed 12/16
section: Daily Checklists
---

# Wednesday 12/16: Today's Checklist

**Today:** first you finish **search** in your Northwind API. Then you open **someone else's** Spring Boot app, the workbook's `demo-backend`: you get it running, find its layers, give one of its endpoints a new rule, and add a new endpoint.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

> [!NOTE] New today: one checkbox per exercise
> The steps are on the exercise's page. At the bottom of that page, **Are you done?** lists what to check before you check it off here.

## Morning: finish search (1 hour 30 min)

- [ ] **Review: the finished Search demo** (10 min). Code: [sakila-api-4b-search](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-4b-search){target="_blank"}
- [ ] **Instructor demo: One Request, End to End** (20 min): the debugger follows a GET through the controller, service and repository. Code: [sakila-api-4b-search](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-4b-search){target="_blank"}
- [ ] **Exercise: [Northwind API, Part 4](/java-academy-docs/handouts/northwind-api-part-4#step-5-search-by-name-after-the-search-demo){target="_blank"}, Steps 5 and 6** (1 hour). Keep [Derived Queries](/java-academy-docs/handouts/derived-queries){target="_blank"} open while you work.

> [!TIP] Debug before you ask
> A request gives the wrong answer? Put a breakpoint in the controller method, start the app with **Debug** (the bug icon), send the request, and step down with **Step Into** (F7) and **Step Over** (F8). Find the first line where a variable isn't what you expected: that's your bug. Bring that line to the Help Desk or your instructor.

## Late morning: someone else's app (2 hours)

> [!NOTE] Demo Backend: Setup is a demo and an exercise
> **I do, then you do.** First I set up `demo-backend` while you watch. Then you do the same steps on your computer. Don't follow along during the demo: every step is on the exercise page.

- [ ] **Instructor demo (I do): Open Someone Else's App** (25 min): `demo-backend` running, then its four layers. Code: [demo-backend-1-setup](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-1-setup){target="_blank"}
- [ ] **Exercise (you do): [Demo Backend: Setup](/java-academy-docs/handouts/demo-backend-setup){target="_blank"}** (1 hour 15 min), with **Draw the Architecture**. Read Workbook 8a pp. 33–38 and 55–68 as you go.
- [ ] **Instructor demo: Your Own Exception** (20 min): a rule in the service, a class that `extends RuntimeException`, and a 400. Code: [sakila-api-5-exception](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-5-exception){target="_blank"}

## After lunch: change it, then extend it (3 hours)

- [ ] **Instructor demo: Change an Existing Endpoint** (25 min): a new rule, no duplicate internships, and a 409. Code: [demo-backend-2-change-endpoint](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-2-change-endpoint){target="_blank"}
- [ ] **Exercise: [Demo Backend: Change an Endpoint](/java-academy-docs/handouts/demo-backend-change-endpoint){target="_blank"}** (1 hour 5 min). Read Workbook 8a pp. 82–84 first; skip its exercise.
- [ ] **Instructor demo: Add an Endpoint** (20 min): a new search by company. Code: [demo-backend-3-add-endpoint](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-3-add-endpoint){target="_blank"}
- [ ] **Exercise: [Demo Backend: Add an Endpoint](/java-academy-docs/handouts/demo-backend-add-endpoint){target="_blank"}** (50 min). Read Workbook 8a pp. 92–93 first.

> [!TIP] Which layer?
> **Searches and filters** go in the **repository** (a derived query). **Rules and decisions** go in the **service**. The **controller** turns the answer into a status code.

**Finish up** (20 min): anything from today, or from Northwind API Parts 1–4, that isn't pushed yet.

## Finished early?

- The **Finished early?** lists at the end of Part 4, Change an Endpoint and Add an Endpoint
- The workbook's Insomnia exercises on 8a pp. 76–79: POST, PUT and DELETE candidates in `demo-backend`, **after** Add an Endpoint (they change and delete Jan de Vries)
- Monday's optional [Interview API](/java-academy-docs/handouts/interview-api-lab){target="_blank"}, if you skipped it

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Part 4's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-4#stuck){target="_blank"}:** a 400 on `/search`, `No property ... found`, an empty category list.
- **Demo Backend: Setup's [Stuck? table](/java-academy-docs/handouts/demo-backend-setup#stuck){target="_blank"}:** port 8080 in use, `Access denied`, `Unknown database`, a folder inside a folder.
- **Change an Endpoint's [Stuck? table](/java-academy-docs/handouts/demo-backend-change-endpoint#stuck){target="_blank"}:** a duplicate still saved, a 500 instead of a 409, a derived query name that doesn't match.
- **Add an Endpoint's [Stuck? table](/java-academy-docs/handouts/demo-backend-add-endpoint#stuck){target="_blank"}:** a 404 on the new URL, a search that ignores the name.

## End of day

- [ ] Every exercise above is checked off, and its last commit is on GitHub
