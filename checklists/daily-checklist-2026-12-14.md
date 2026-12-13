---
publish: true
title: Mon 12/14
section: Daily Checklists
---

# Monday 12/14: Today's Checklist

**Today:** your API meets the **database**. Three short demos, then your `northwind-api` reads all 77 Northwind products instead of a list. After lunch, a product that isn't there gets an honest **404**, and you add **suppliers** on your own.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] Friday's `northwind-api` is pushed and linked on the class GitHub sheet. Not yet? Push it now, then catch up on Part 1 at lunch.

## Morning: from a list to the database (1 hour 25 min)

Three short instructor demos, one after another: **Database**, **Naming Trap**, **Northwind Shippers**. Watch, and answer in chat.

- [ ] **Demo 1, Database:** swap Friday's list for Sakila. Two dependencies, `application.properties`, `@Entity`, a repository with no code in it, and 200 actors from the database. Finished code: [sakila-api-2-database](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-2-database){target="_blank"}
- [ ] **Demo 2, Naming Trap:** why `lastName` finds the column `last_name`, and how to read an `Unknown column` error
- [ ] **Demo 3, Northwind Shippers:** every Northwind column needs `@Column`, plus one line in `application.properties`. Finished code: [northwind-shippers](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/northwind-shippers){target="_blank"}

> [!TIP] A 500? Read the SQL first.
> With `show-sql=true`, the console prints every SQL statement Spring writes. When a request fails, scroll up from the red error to the SQL just above it: it shows exactly which table and column names Spring used.

## Late morning: Northwind API Part 2 (2 hours)

**[Northwind API, Part 2](/java-academy-docs/handouts/northwind-api-part-2){target="_blank"}, Steps 1–6** (the morning version of `getProductById`):

- [ ] `DESCRIBE northwind.products;`: the five column names written down, exactly
- [ ] The two dependencies are in `pom.xml`, and Maven is reloaded
- [ ] `application.properties` points at `northwind`, with `${DB_PASSWORD}` (never the password itself), and `DB_PASSWORD` is in the run configuration
- [ ] `Product` is an `@Entity` with `@Column` on **every** field, and `ProductRepository` exists
- [ ] `GET /api/products` shows **77** products

## After lunch: not found is a 404, then suppliers (2 hours 55 min)

**Instructor demo: Not Found** (a 404 for a product that isn't there, 30 min). Watch first; the finished code is [sakila-api-2b-not-found](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-2b-not-found){target="_blank"}.

**Products (45 min):**

- [ ] **Part 2, Step 6:** `getProductById` returns a `ResponseEntity<Product>`: 200 with the product, or **404**
- [ ] All four checks in Part 2's [Test it in Insomnia](/java-academy-docs/handouts/northwind-api-part-2#test-it-in-insomnia){target="_blank"} section, including the restart. A request not working? [REST Cheat Sheet](/java-academy-docs/handouts/rest-cheat-sheet){target="_blank"}
- [ ] Export your **Northwind API** Insomnia collection into the project: Part 2's [Save your Insomnia collection](/java-academy-docs/handouts/northwind-api-part-2#save-your-insomnia-collection-in-the-project){target="_blank"}
- [ ] Commit and push `northwind-api`, with the collection and no password in `application.properties`

**Suppliers, on your own (1 hour):** [Part 2, Step 7](/java-academy-docs/handouts/northwind-api-part-2#step-7-suppliers-on-your-own){target="_blank"}

- [ ] `Supplier` entity (six columns, `@Column` on every field), `SupplierRepository`, `SupplierController`
- [ ] `/api/suppliers` gives **29**, `/api/suppliers/999` gives a **404**, and products still give 77
- [ ] Collection exported again, committed and pushed

**Catch-up (the rest):**

- [ ] Finish Friday's Part 1, if it isn't done

> [!TIP] Remember
> **`findById`** gives you an **`Optional`**: a box that holds one product, or is empty. `isPresent()` asks if anything's inside; `get()` takes it out. **`ResponseEntity.ok(...)`** is a 200 with a body; **`ResponseEntity.notFound().build()`** is a 404.

## Finished early?

- [ ] **Optional: [Interview API: Add the Annotations](/java-academy-docs/handouts/interview-api-lab){target="_blank"}** (about 45 min): all the Java is written; you add only the annotations. It's a **new Spring Boot project**, so set its Maven to **Bundled** and reload first ([Set Maven for Spring Boot](/java-academy-docs/handouts/spring-boot-maven){target="_blank"}). Requests 1–5 of its Insomnia table match (6 is the bonus). Keep [Spring Annotations by Layer](/java-academy-docs/handouts/spring-annotations){target="_blank"} open.
- [ ] Part 2's **Finished early?**: a product count, more supplier columns, then employees
- [ ] Read ahead for Tuesday: the service layer, Workbook 8a pp. 59–60 and 9a pp. 41–42

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Part 2's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-2#stuck){target="_blank"}:** red `jakarta` imports, `DB_PASSWORD`, `Access denied`, `Unknown column`, port 8080 in use.
- **[Spring Annotations by Layer: Stuck?](/java-academy-docs/handouts/spring-annotations#stuck){target="_blank"}:** a Whitelabel 404, 405, 400 or 500 on your own URLs.

## End of day

- [ ] `northwind-api` (Part 2) shows 77 products and a 404 for product 999, and is pushed with no password in it
- [ ] Step 7: `/api/suppliers` shows 29 suppliers and a 404 for 999, pushed with the collection
