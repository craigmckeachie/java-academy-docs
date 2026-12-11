---
publish: true
title: Fri 12/11
section: Daily Checklists
---

# Friday 12/11: Today's Checklist

**Today:** Week 10 starts: **Spring Boot**. A short morning on how programs talk over the web (requests, responses, JSON) and how to send requests with **Insomnia**. Then you build your **own API**, and by the end of the day you're testing it in Insomnia.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] **Insomnia** opens, and you're signed in ([Check Insomnia Setup](/java-academy-docs/handouts/insomnia-setup){target="_blank"})
- [ ] Make a **`workbook-8`** folder next to `workbook-7`: this week's projects go there

## Morning: how the web talks (Workbook 8a §1-1, §1-3, §1-5, 1 hour 55 min)

**Kickoff and talk: requests and responses.** Then **instructor demo: the four verbs in Insomnia.** Keep the [HTTP and REST](/java-academy-docs/handouts/http-and-rest){target="_blank"} page and the [REST Cheat Sheet](/java-academy-docs/handouts/rest-cheat-sheet){target="_blank"} open all week.

- [ ] **Read JSON (5 min):** [HTTP and REST §5, JSON in 30 seconds](/java-academy-docs/handouts/http-and-rest#_5-json-in-30-seconds){target="_blank"}. Every response you see today is JSON: know an **object** `{ }`, a **list** `[ ]`, a **key** and its **value**
- [ ] [Insomnia Practice](/java-academy-docs/handouts/insomnia-practice){target="_blank"}: all thirteen requests saved in a collection, with the status codes you expected. On **restful-api.dev**, watch your POST, PUT and DELETE really change the data
- [ ] You can say what each part of a URL is: host, port, path, path variable, query parameter ([HTTP and REST §2](/java-academy-docs/handouts/http-and-rest#_2-the-parts-of-a-url){target="_blank"})

> [!TIP] Remember
> **GET** reads, **POST** creates, **PUT** updates, **DELETE** deletes: like `SELECT`, `INSERT`, `UPDATE` and `DELETE` last week. **2xx** = it worked, **4xx** = the request was wrong, **5xx** = the server broke.
>
> **JSON:** `{ }` is an object of `"key": value` pairs, `[ ]` is a list. Keys and text go in double quotes; numbers and `true`/`false` don't. **No comma after the last one.**

## Late morning: your first Spring Boot app (1 hour 25 min)

**Instructor demo: Your First Spring Boot App.** Watch first; the finished code is [sakila-api-1-list](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-1-list){target="_blank"}.

**[Northwind API, Part 1](/java-academy-docs/handouts/northwind-api-part-1){target="_blank"}, Steps 1–4:**

- [ ] `northwind-api` made from the page's link (**Spring Boot 4.0.10**) and opened in IntelliJ
- [ ] Right after opening it, its Maven set to **Bundled** and reloaded ([Set Maven for Spring Boot](/java-academy-docs/handouts/spring-boot-maven){target="_blank"}). Do this for **every** new Spring Boot project
- [ ] Running: `localhost:8080` shows a Whitelabel 404
- [ ] `Product` in a `model` package, with an **`Integer`** `productId`
- [ ] `ProductController`: `GET /api/products` shows four products as JSON
- [ ] `GET /api/products/2` shows Chang

## After lunch: add with POST, and test your own API (2 hours 55 min)

**Instructor demo: Add One with POST.** Watch first; the finished code is [sakila-api-1b-post](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-1b-post){target="_blank"}.

- [ ] **Part 1, Step 5:** `POST /api/products` adds a product
- [ ] **Test your own API in Insomnia:** send the six requests listed in Part 1's [Test it in Insomnia](/java-academy-docs/handouts/northwind-api-part-1#test-it-in-insomnia){target="_blank"} section to `localhost:8080`, and save them in a new collection named **Northwind API**. A request not working? Check the [REST Cheat Sheet](/java-academy-docs/handouts/rest-cheat-sheet){target="_blank"}
- [ ] **Share Project on GitHub** (public) as `northwind-api`, commit, push, and link it on the class GitHub sheet

> [!TIP] Changed the code? Restart.
> A running Spring Boot app doesn't see your changes. Stop it (red ■) and run it again (▶) after every change.

## Finished early?

- [ ] **Part 1, Step 6 (optional):** update a product with **PUT**, then remove one with **DELETE**, and test them with rows 7–10 of the Insomnia table
- [ ] Part 1's **Finished early?** (a count, and a search with `@RequestParam`)
- [ ] Workbook 8a p. 8 (DevTools Network tab) on a site you use, and pp. 16–21 (reading and writing JSON)
- [ ] Workbook 8a p. 31, Exercise 4: free APIs in your browser
- [ ] More SQL practice, as a game: [Pokémon SQL Academy](https://www.skills4-it.nl/online-leeromgeving/pokemon-sql-academy/){target="_blank"}. Solve the mystery with queries.
- [ ] Read ahead for Monday: 8a pp. 61–64 (models and repositories)

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Part 1's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-1#stuck){target="_blank"}:** port 8080 in use, Whitelabel on your URL, a 400 on POST, a field that comes back `null`.
- **Insomnia won't open or sign in?** [Check Insomnia Setup: Stuck?](/java-academy-docs/handouts/insomnia-setup#stuck){target="_blank"}

## End of day

- [ ] Insomnia Practice saved (all thirteen requests)
- [ ] `northwind-api` (Part 1) answers all six Insomnia checks, and is pushed and linked on the class GitHub sheet
