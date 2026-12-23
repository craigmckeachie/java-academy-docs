---
publish: true
title: Wed 12/23
section: Daily Checklists
---

# Wednesday 12/23: Today's Checklist

> [!WARNING] Two start times to write down (all times Central)
> - **Thursday 12/24: 10:45 am with Craig**, the normal Thursday start. Then two hours of **office hours**, until 12:45 pm.
> - **Thursday 12/31, demo day: 8:30 am with Craig.** That's earlier than a normal Thursday!

**Today:** nothing new you have to learn before the afternoon. The morning is for finishing the exercises **Capstone 3** builds on. Then we start Capstone 3 together: what it is, which store you'll run, and setting it up.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

> [!NOTE] One checkbox per exercise
> The steps are on the exercise's page. At the bottom of that page, **Are you done?** lists what to check before you check it off here.

## First thing (5 min)

- [ ] Open your own list: which of the four exercises below aren't finished yet?

## Morning: finish what Capstone 3 builds on (3 hours)

Work in this order, and skip what's already done. The first two matter most: they practice the **required** parts of Capstone 3.

- [ ] **Exercise: [Northwind API: JWT](/java-academy-docs/handouts/northwind-api-jwt){target="_blank"}**, finished. In Capstone 3, you log in to test, and only an admin may change things.
- [ ] **Exercise: [StagePass](/java-academy-docs/handouts/stagepass){target="_blank"}**, BUG-01 to BUG-05. Capstone 3 has bugs to find in someone else's code, too.
- [ ] **Exercise: [Northwind API: Part 7](/java-academy-docs/handouts/northwind-api-part-7){target="_blank"}**, finished. Part 8 needs its GET by ID, POST and DELETE.
- [ ] **Exercise: [Northwind API: Part 8](/java-academy-docs/handouts/northwind-api-part-8){target="_blank"}**, finished, with Steps 6 and 7 (about 1 hour for those two). They practice `@Transactional`, which the **optional** shopping cart and checkout need.

**All four done?** Finish anything else from this week or last week that isn't pushed, like Northwind API Parts 1–4 and 6 or `demo-backend`. Then see **Finished early?** below.

> [!TIP] Stuck for 15 minutes? Ask
> This is the last class time for these exercises before Capstone 3. Bring the request you sent, the answer you got, and the line you think is wrong.

## Late morning: optional demo, or keep going (25 min)

**Optional: One Repository Test**, in the main room. Want to try writing unit tests in Capstone 3? They're a stretch goal there, and the starter comes with a test like this one. Everyone else: keep going on the morning's list. The code is there to read later.

- **Instructor demo: One Repository Test:** `@DataJpaTest` on an empty in-memory database; arrange, act, assert; a red test on purpose. Code: [sakila-api-6-repository-test](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-6-repository-test){target="_blank"}
- **Its exercise: [Northwind API: Part 5](/java-academy-docs/handouts/northwind-api-part-5){target="_blank"}**, after lunch, only when the morning's list is done

## After lunch: last catch-up (1 hour)

**Ready for Capstone 3?** (10 min) Check these now, so setup goes quickly:

- [ ] MySQL is running, and Workbench connects to it
- [ ] Your `northwind-api` starts in IntelliJ, and a request in Insomnia gets an answer
- [ ] You can push to GitHub from IntelliJ
- [ ] **Start the Capstone 3 download now:** `capstone-starter-files.zip`, from the LMS (Week 12). It's about 120 MB, so let it run while you work.
- [ ] Everything is committed, and every app is **stopped** (the red ■): Capstone 3 uses port 8080 too

**Then** (50 min): keep going on the morning's list, in the same order.

## Capstone 3: introduction and setup (2 hours)

Capstone 3 is an **online store**. The website is finished, but its Spring Boot API isn't: you find and fix its bugs, and add what's missing.

- [ ] **Introduction: Capstone 3** (50 min). Open the Capstone 3 document in the LMS (Week 12) and the **[Capstone 3 Guide](/java-academy-docs/handouts/capstone-3-guide){target="_blank"}**, and follow along. **Phases 1 and 2 are required.** Phases 3 to 5 (shopping cart, profile and checkout) are optional.
- [ ] **Pick your store** (10 min): general goods, records, groceries, clothes or video games. The API work is the same for all five, so pick the one you like.
- [ ] **Set up Capstone 3** (1 hour): we do it together, one step at a time, on the **[Capstone 3 Setup](/java-academy-docs/handouts/capstone-3-setup){target="_blank"}** page. You're done when the API runs, the website shows your store's products, and your project is in a **public** GitHub repo with a project board.

## Finished early?

- Northwind API: JWT's **Finished early?** list: protect your orders, and "who is asking?" (the optional shopping cart asks the same question)
- Part 8's **Finished early?** list: the order's total, then product names in one query
- The StagePass bonus features, FEAT-01 to FEAT-05 (8w pp. 11–17)
- The optional [Northwind API: Part 5](/java-academy-docs/handouts/northwind-api-part-5){target="_blank"}: one repository test (the demo is just before lunch)

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **JWT's [Stuck? table](/java-academy-docs/handouts/northwind-api-jwt#stuck){target="_blank"}:** every request gives 401, red imports in `security`, a 403 with the admin token.
- **StagePass's [Stuck? table](/java-academy-docs/handouts/stagepass#stuck){target="_blank"}:** a POST that gives 400, 415 or 500, a DELETE that gives 500, data that disappeared.
- **Part 8's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-8#stuck){target="_blank"}:** a half order that's still saved, a DELETE that gives 500.
- **Capstone 3 Setup's [Stuck? table](/java-academy-docs/handouts/capstone-3-setup#stuck){target="_blank"}:** port 8080 in use, a database that isn't found, a blank website.

## End of day

- [ ] Every exercise above is checked off, and its last commit is on GitHub
- [ ] Capstone 3 runs on your computer, and it's on GitHub. Not yet? Tell your instructor before you leave. The list to check is [Are you done?](/java-academy-docs/handouts/capstone-3-setup#are-you-done){target="_blank"}

**Homework tonight:** read the entire Capstone 3 PDF and the [Guide](/java-academy-docs/handouts/capstone-3-guide){target="_blank"} several times, start to finish, and write down your questions for Thursday.

**What's next:**

- **Thursday 12/24:** start with Craig at **10:45 am**, then office hours until 12:45 pm. The rest of the day is yours to work on Capstone 3. Finish setup first, then start Phase 1. The **[Capstone 3 Task List](/java-academy-docs/handouts/capstone-3-task-list){target="_blank"}** has every step, in order.
- **Friday 12/25:** no class. Happy holidays!
- **Monday 12/28:** we're back in class, working on Capstone 3.
- **Thursday 12/31, 8:30 am:** Capstone 3 is due, and you show it to the class. It's the last day: nothing can be accepted after it.
