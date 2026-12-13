---
publish: true
title: Tue 12/15
section: Daily Checklists
---

# Tuesday 12/15: Today's Checklist

**Today:** your API gets its last layer and the rest of CRUD. A **service** goes between the controller and the repository, then your `northwind-api` **adds, changes and deletes** products in the database. After lunch it **searches**, with no SQL.

Check items off as you go. **"Done" = it works, it's committed, it's pushed to GitHub, and its link is on the class GitHub sheet.**

## First thing (5 min)

- [ ] Monday's `northwind-api` is pushed: 77 products, a 404 for 999, and suppliers. Not yet? Push what you have, and finish Part 2 at lunch.

## Morning: a service in between (2 hours)

- [ ] **Instructor demo: Service** (25 min). Watch, and answer in chat. Finished code: [sakila-api-3-service](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-3-service){target="_blank"}
- [ ] Read Workbook 8a pp. 59–60 (what a service is for) and 9a pp. 41–42 (`@Service` and its methods) (10 min)

**[Northwind API, Part 3](/java-academy-docs/handouts/northwind-api-part-3){target="_blank"}** (1 hour 25 min):

- [ ] `ProductService`, with `@Service` and the repository in its constructor
- [ ] `ProductController` asks for the service, not the repository
- [ ] Products give the same answers as yesterday: 77, Chang, a 404 for 999
- [ ] `SupplierService`, on your own (Step 4): still 29 suppliers, and a 404 for 999
- [ ] Commit and push

> [!TIP] Who calls whom
> **Controller → service → repository**, never the other way. The controller handles HTTP (status codes, 404s). The service holds the app's rules. The repository talks to the database. [Spring Annotations by Layer: The layers](/java-academy-docs/handouts/spring-annotations#the-layers){target="_blank"}

## Late morning: add, change, delete (1 hour 20 min)

- [ ] **Instructor demo: CRUD** (25 min): POST, PUT and DELETE through the service, with 201, 204 and 404. Finished code: [sakila-api-4-crud](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-4-crud){target="_blank"}

**[Northwind API, Part 4](/java-academy-docs/handouts/northwind-api-part-4){target="_blank"}, Steps 1–4** (55 min, and 40 more after lunch):

- [ ] Read Workbook 9a p. 47 and 8a p. 63 first
- [ ] Four service methods: `addProduct`, `productExists`, `updateProduct`, `deleteProduct`
- [ ] POST returns **201 Created** and the new product
- [ ] PUT returns 200, or a **404** when the product isn't there
- [ ] DELETE returns **204 No Content**, or a **404**

> [!WARNING] Only delete products you created
> Every Northwind product is in an order, so deleting one of the 77 is a **500**. POST your own test product first, then change it and delete it.

## After lunch: finish CRUD, then search (2 hours 55 min)

**Part 4, Steps 1–4, finished (40 min):**

- [ ] Requests 1–7 in Part 4's [Test the changes in Insomnia](/java-academy-docs/handouts/northwind-api-part-4#test-the-changes-in-insomnia){target="_blank"} section all match. A request not working? [REST Cheat Sheet](/java-academy-docs/handouts/rest-cheat-sheet){target="_blank"}
- [ ] Commit and push

**Search:**

- [ ] **Instructor demo: Search** (25 min): a derived query and `@RequestParam`. Finished code: [sakila-api-4b-search](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-4b-search){target="_blank"}

**Part 4, Steps 5–6 (1 hour):**

- [ ] Read Workbook 9a p. 36 (derived queries) first, and keep [Derived Queries](/handouts/derived-queries) open while you work

- [ ] Search by name: `/api/products/search?name=ch` gives **14** products
- [ ] Products in one category: `/api/products/category/1` gives **12**
- [ ] Requests 8–12 match
- [ ] Insomnia collection exported again into the project, then commit and push

**Catch-up (the rest):**

- [ ] Finish yesterday's Part 2 (Suppliers), or this morning's Part 3, if either isn't done

> [!TIP] Path or query parameter?
> **Path** (`/products/2`, `@PathVariable`) points at **one** thing by its ID. **Query parameter** (`/products/search?name=ch`, `@RequestParam`) filters or searches a list. [HTTP and REST §2](/java-academy-docs/handouts/http-and-rest#_2-the-parts-of-a-url){target="_blank"}

## Finished early?

- [ ] Part 3's **Finished early?**: a product count through the service
- [ ] Part 4's **Finished early?**: products cheaper than a price, a sorted category list, then POST, PUT and DELETE for suppliers
- [ ] Monday's optional [Interview API](/java-academy-docs/handouts/interview-api-lab){target="_blank"}, if you skipped it

## Stuck?

- **[Help Desk](/java-academy-docs/handouts/help-desk){target="_blank"}:** today's helper is in the Help Desk breakout room for the first 15–20 minutes of each breakout. Share your screen; you do the typing.
- **Your instructor** is always available. Ask early!
- **Part 3's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-3#stuck){target="_blank"}:** the app won't start (`required a bean`), red imports.
- **Part 4's [Stuck? table](/java-academy-docs/handouts/northwind-api-part-4#stuck){target="_blank"}:** 415, 400, 405, a 500 on DELETE or PUT, `No property ... found`.

## End of day

- [ ] `northwind-api` has `ProductService` and `SupplierService`, and is pushed
- [ ] POST, PUT and DELETE work, with 201, 204 and 404, on a product you created
- [ ] Search and category give 14 and 12, and the collection in the project has all your requests
