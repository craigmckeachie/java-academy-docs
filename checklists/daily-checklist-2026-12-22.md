---
publish: true
title: Tue 12/22
section: Daily Checklists
---

# Tuesday 12/22: Today's Checklist

**Today:** your API finds out **who** is asking: you log in, get a token, and only an admin can change products. After lunch, one request saves an order **and** its line items, all or nothing. Capstone 3 uses both: logging in from the start, and saving an order in its optional checkout.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] Your `northwind-api` runs, and `GET /api/products` gives 77 products
- [ ] Commit anything that isn't committed yet: today changes your `pom.xml`

## Morning: log in, then finish orders (3 hours 25 min)

- [ ] **Instructor demo: Logging In with a Token** (25 min): no token is a 401, the wrong role is a 403, and the admin gets in. Code: [sakila-api-9-jwt](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-9-jwt){target="_blank"}

**[Northwind API: JWT](/java-academy-docs/handouts/northwind-api-jwt){target="_blank"}** (1 hour 30 min). Keep [Logging In (JWT)](/java-academy-docs/handouts/jwt){target="_blank"} open next to it. Reading: Workbook 9a pp. 86–89.

- [ ] The dependencies and the `security` package are in, and the app still runs
- [ ] You can log in as `user` and as `admin`, and you looked inside both tokens at jwt.io
- [ ] `@PreAuthorize` is on POST, PUT and DELETE for products
- [ ] The page's seven requests give the expected results
- [ ] You can say why one is a **401** and the other a **403**
- [ ] Commit and push

**Finish [Northwind API: Part 7](/java-academy-docs/handouts/northwind-api-part-7){target="_blank"}** (1 hour 30 min, until lunch). Part 8 builds on it. Running short? Do GET by ID, POST and DELETE first: Part 8 needs those three.

- [ ] `OrderController`, with all seven endpoints
- [ ] Part 7's eight requests give the expected results
- [ ] Commit and push
- [ ] **Part 7 already done?** Start [Part 8](/java-academy-docs/handouts/northwind-api-part-8){target="_blank"}: Steps 1 to 3 don't need the next demo

## After lunch: an order with its line items (3 hours)

- [ ] **Instructor demo: Saving to Two Tables** (25 min): a new actor and their films in one request, and `@Transactional` when something goes wrong. Code: [sakila-api-10-transaction](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-10-transaction){target="_blank"}

**[Northwind API: Part 8](/java-academy-docs/handouts/northwind-api-part-8){target="_blank"}** (2 hours). **Goal for today: Steps 1–5.** Steps 6 and 7 can wait for Wednesday morning.

- [ ] `OrderDetail`, with its key class, and `GET /api/orders/10248/details` gives 3 line items
- [ ] `POST /api/orders/with-details` saves the order and one line item per product
- [ ] You saw the half order in Workbench, then fixed it with `@Transactional`
- [ ] `DELETE` removes the line items first. You deleted **only your own** orders (IDs above 11077)
- [ ] Commit and push after each step that works

> [!TIP] Which value comes from where?
> Stuck in the loop? For each field of the line item, say where its value comes from: the saved order, the item in the request, or the product. Then write that one line.

**Finish up** (35 min): anything from today that isn't pushed yet, then the **Finished early?** list.

## Finished early?

- [ ] Northwind API: JWT's **Finished early?** list: protect your orders, and "who is asking?"
- [ ] Part 8's **Finished early?** list: the order's total, product names, the customer's name
- [ ] Anything left of StagePass, BUG-01 to BUG-05

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **JWT's [Stuck? table](/java-academy-docs/handouts/northwind-api-jwt#stuck){target="_blank"}:** every request gives 401, red imports in `security`, a 403 with the admin token.
- **Part 7's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-7#stuck){target="_blank"}:** `Unknown column`, a 400 for `ALFKI`, a foreign key error on POST.
- **Part 8's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-8#stuck){target="_blank"}:** the key class, `cannot be null`, a half order that's still saved.

## End of day

- [ ] Only an admin can change products, and it's pushed
- [ ] Part 7 works and is pushed
- [ ] Part 8: Steps 1–5 work and are pushed
- [ ] Tomorrow: time to catch up in the morning, then **Capstone 3** starts in the afternoon
