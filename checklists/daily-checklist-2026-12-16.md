---
publish: true
title: Wed 12/16
section: Daily Checklists
---

# Wednesday 12/16: Today's Checklist

**Today:** you open **someone else's** Spring Boot app, the workbook's `demo-backend`. You get it running, find its layers, give one of its endpoints a new rule, and add a new endpoint. Before lunch there are 45 minutes to finish anything left of your Northwind API.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## Morning: someone else's app (3 hours 30 min)

- [ ] **Instructor demo: One Request, End to End** (20 min): the debugger follows a GET through the controller, service and repository. Code: [sakila-api-4b-search](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-4b-search){target="_blank"}
- [ ] **Instructor demo: Your Own Exception** (20 min): a rule in the service, a class that `extends RuntimeException`, and a 400. Code: [sakila-api-5-exception](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-5-exception){target="_blank"}

> [!TIP] Debug before you ask
> A request gives the wrong answer? Put a breakpoint in the controller method, start the app with **Debug** (the bug icon), send the request, and step down with **Step Into** (F7) and **Step Over** (F8). Find the first line where a variable isn't what you expected: that's your bug. Bring that line to the Help Desk or your instructor.

- [ ] **Instructor demo: Open Someone Else's App** (25 min): `demo-backend` running, then its four layers. Code: [demo-backend-1-setup](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-1-setup){target="_blank"}

**[Demo Backend: Setup](/java-academy-docs/handouts/demo-backend-setup){target="_blank"}** (1 hour 15 min, the drawing included). Read Workbook 8a pp. 33–38 and 55–68 as you go.

- [ ] Stop your `northwind-api` first: both use port 8080
- [ ] `demo-backend` runs, with `${DB_PASSWORD}` in `application.properties`, **not** your password
- [ ] `/api/candidates` gives 3 candidates and `/api/internships` gives 3 internships. Do you know why not 4?
- [ ] On GitHub as a **public** repo, `demo-backend`, and linked on the class GitHub sheet
- [ ] **Draw the Architecture** (8a p. 69): a picture (`architecture.png` or `.jpg`) in the project's top folder, committed and pushed

- [ ] **Instructor demo: Change an Existing Endpoint** (25 min): a new rule, no duplicate internships, and a 409. Code: [demo-backend-2-change-endpoint](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-2-change-endpoint){target="_blank"}

**Catch-up** (45 min, before lunch):

- [ ] Anything left of **Northwind API Parts 1–4** ([Part 1](/java-academy-docs/handouts/northwind-api-part-1){target="_blank"}, [Part 2](/java-academy-docs/handouts/northwind-api-part-2){target="_blank"}, [Part 3](/java-academy-docs/handouts/northwind-api-part-3){target="_blank"}, [Part 4](/java-academy-docs/handouts/northwind-api-part-4){target="_blank"}): working, committed and pushed
- [ ] Anything left of Demo Backend: Setup or the drawing
- [ ] All done? Start **Demo Backend: Change an Endpoint** (below)

## After lunch: change it, then extend it (3 hours)

**[Demo Backend: Change an Endpoint](/java-academy-docs/handouts/demo-backend-change-endpoint){target="_blank"}** (1 hour 5 min). One candidate per email. Read Workbook 8a pp. 82–84 first; skip its exercise.

- [ ] A second POST with a taken email gets **409**, and a new email is still saved
- [ ] Change an Endpoint's six Insomnia requests give the answers in its table
- [ ] `reflection.md` answers the page's three questions
- [ ] Commit and push

> [!TIP] Which layer?
> **Searches and filters** go in the **repository** (a derived query). **Rules and decisions** go in the **service**. The **controller** turns the answer into a status code.

- [ ] **Instructor demo: Add an Endpoint** (20 min): a new search by company. Code: [demo-backend-3-add-endpoint](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-3-add-endpoint){target="_blank"}

**[Demo Backend: Add an Endpoint](/java-academy-docs/handouts/demo-backend-add-endpoint){target="_blank"}** (50 min). Read Workbook 8a pp. 92–93 first.

- [ ] `/api/candidates/search/name/jan` and `/search/name/JAN` both give 2 candidates
- [ ] Your own search by email (Step 5) works
- [ ] Your answers to p. 96's three questions are in `reflection.md`
- [ ] Commit and push

**Finish up** (45 min): anything from today that isn't pushed yet, then the **Finished early?** list.

## Finished early?

- [ ] Change an Endpoint's and Add an Endpoint's **Finished early?** lists: the rule for `PUT`, cleaning the email, and the workbook's stream version to compare
- [ ] The workbook's Insomnia exercises on 8a pp. 76–79: POST, PUT and DELETE candidates in `demo-backend`, **after** Add an Endpoint (they change and delete Jan de Vries)
- [ ] Monday's optional [Interview API](/java-academy-docs/handouts/interview-api-lab){target="_blank"}, if you skipped it

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Demo Backend: Setup's [Stuck? table](/java-academy-docs/handouts/demo-backend-setup#stuck){target="_blank"}:** port 8080 in use, `Access denied`, `Unknown database`, a folder inside a folder.
- **Change an Endpoint's [Stuck? table](/java-academy-docs/handouts/demo-backend-change-endpoint#stuck){target="_blank"}:** a duplicate still saved, a 500 instead of a 409, a derived query name that doesn't match.
- **Add an Endpoint's [Stuck? table](/java-academy-docs/handouts/demo-backend-add-endpoint#stuck){target="_blank"}:** a 404 on the new URL, a search that ignores the name.
- **Your Northwind API:** each part's own **Stuck?** table.

## End of day

- [ ] `northwind-api` Parts 1–4 work and are pushed
- [ ] `demo-backend` is public on GitHub, linked on the sheet, with your architecture drawing in it
- [ ] The duplicate-email rule and the name and email searches work, `reflection.md` has both sets of answers, and everything is pushed
