---
publish: true
title: Capstone 3 Guide
section: Capstones
group: Capstone 3
order: 5
---

<!-- Instructor note: Drafted 12/18, ready to publish 12/23. Office hours and demo time set 12/18 (the instructor's sheet). Reviewed 12/18 (student experience, technical, consistency and grading). Levels for Required features set by the instructor 12/22 ("How it counts"): Leading needs the cart, the profile AND checkout, plus two or three unit tests (confirmed 12/23). Also confirmed 12/23: only `main` on GitHub counts, as it is when demos start, and an unfinished optional step doesn't count against a student. The students' own bug requests and the exported collection became optional 12/29 (the instructor's call: tests 2.1 and 2.11 already prove both bugs, and writing test scripts needs JavaScript, which isn't taught). The Task List it links to was drafted 12/21. The optional steps have no checkboxes on purpose: the page's progress bar counts every checkbox, and required work alone should reach 100%. Never give away Capstone code here: no method names for the fixes, and no endpoint code. The optional phases have step lists and a hint on how the starter's cart classes become the document's JSON (added 12/21, on the instructor's request); they name the starter's classes and annotations, but no endpoint code. Test 2.1's script in the starter's collection shows what Bug 1 is, if a student opens it: the page names the test but doesn't mention its script. -->

# Capstone 3: How to Do Well

**An online store.** Its website is finished and already live, but its **Spring Boot API** isn't: you're the backend developer who joins the team. You build what's missing, then find and fix its bugs. You've done every piece of it already: the four layers in your `northwind-api`, someone else's code in `demo-backend` and StagePass, logging in with a token in Northwind API: JWT, and an order with its line items in Part 8.

> [!WARNING] Demo day starts at 8:30 am Central: Thursday 12/31
> That's **earlier than a normal Thursday** (10:45). Be there at **8:30 am**, with your project running and pushed.

**Key dates**
- **Setup: Wednesday 12/23, 2:00–4:00, in class.** The steps are on the **[Capstone 3 Setup](/handouts/capstone-3-setup)** page.
- **Thursday 12/24:** start with Craig at the normal Thursday time, **10:45 am**, then two hours of office hours. The rest of the day is yours to work on it.
- **Friday 12/25:** no class. Happy holidays!
- **Monday 12/28 to Wednesday 12/30:** class days, all Capstone.
- **Due and presented: Thursday 12/31, starting at 8:30 am.**
- **Office hours** (all times Central). Bring your code and a question. On Thursday, setup problems come first.

| Thursday 12/24 | Monday 12/28 | Tuesday 12/29 | Wednesday 12/30 |
|---|---|---|---|
| 10:45 am–12:45 pm | 9:15–11:15 am | 8:30–10:30 am | 8:30–10:30 am |

> [!WARNING] No late work this time
> Thursday 12/31 is the **last day of class**. Nothing can be accepted after it, not even with an OK. **Only `main` on GitHub is graded**, as it is when demos start: work left on a branch, or only on your computer, doesn't count. Merge and push what works, every day.

## What you build

The Capstone 3 document (in the LMS, Week 12) has five phases. **Phases 1 and 2 are required**, and with your README, board and demo they make a complete Capstone. The rest are optional: extra steps for anyone with time who wants to keep building.

| Phase | What it is | Required? |
|---|---|---|
| **1. Categories** | `CategoriesController` has empty methods and comments that say what's missing. Build its six endpoints: list, one, its products, add, change and delete. Only an **admin** may add, change or delete. | **Required** |
| **2. Fix bugs** | **Bug 1:** the product search leaves products out. **Bug 2:** changing a product's stock doesn't save. | **Required** |
| 3. Shopping cart | A logged-in user's cart: see it, add a product, empty it. Changing a quantity (PUT) is a bonus. | Optional |
| 4. Profile | A user sees and changes their own profile. | Optional |
| 5. Checkout | Turn the cart into an order, with one line item per product, then empty the cart. | Optional |

**And for every Capstone:** a **public** repository with a commit for each piece of work, a **README** (what it does, pictures of its screens, one interesting piece of code), a **project board** with user stories, and a 10-minute **demo**.

**Two more things the document asks for**, both small:
- **Future Versions:** a list of features a future version could have, ranked by priority, with what would have to change in your project for each. It goes in your README.
- **Plan with a diagram:** recommended, not graded. Draw the layers a feature touches before you build it, like the [layers picture](/handouts/spring-annotations#the-layers).

> [!NOTE] Testing: Insomnia counts
> The document asks for unit tests. **In this class, unit tests are a stretch goal**: your tests in **Insomnia** count for everything except **Leading**, which also needs [a few unit tests](#unit-tests). You show your testing with the class's tests: the **Phase 1** and **Phase 2** folders of **Capstone 3 API Tests** (imported in [Setup, Step 7](/handouts/capstone-3-setup#step-7-import-the-insomnia-tests)) are all green, with a picture of them in your README.
>
> **You don't need to write tests for the bugs.** They're already in the collection: see [The tests that prove your fixes](#the-tests-that-prove-your-fixes).
>
> **The bug issues list "Add a unit test" as a task.** In this class, that task is a stretch goal: the class's Phase 2 tests count instead. You can leave the box unchecked.

## You already know how to build this

| The Capstone needs | Where you learned it | Look back at |
|---|---|---|
| **A controller, a service and a repository** for one table | Northwind API Parts 1–3 | Your `northwind-api` |
| **List, one, add, change, delete**, with the right status codes | Northwind API Part 4, the [REST Cheat Sheet](/handouts/rest-cheat-sheet) | Your products in `northwind-api` |
| **Only an admin may change it** | [Northwind API: JWT](/handouts/northwind-api-jwt), [JWT](/handouts/jwt) | `ProductsController`, in the starter itself |
| **Find a bug in someone else's code** | [StagePass](/handouts/stagepass), `demo-backend` | Your StagePass branches |
| **A search with `?cat=1&minPrice=25`** | Change an Endpoint (`@RequestParam`) | Your `demo-backend` |
| **Tests in Insomnia** | [Insomnia: Scripts](/handouts/insomnia#scripts) and [Run a whole folder](/handouts/insomnia#run-a-whole-folder) | The StagePass tests |
| **"Who is logged in?"** (the cart and the profile) | Northwind API: JWT's **Finished early?** list | The `getCart` sample code in the starter |
| **An item with its product inside** (the cart) | [Northwind API Part 6](/handouts/northwind-api-part-6) | Products with their category |
| **A `Map`: find an item by its key** (the cart's items, by product ID) | Workbook 3a, HashMaps (pp. 53–56) | [`HashMapDemo`](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook3a/hashmaps/solutions/HashMapDemo.java) |
| **An order and its line items, all or nothing** (checkout) | [Northwind API Part 8](/handouts/northwind-api-part-8), `@Transactional` | Your `northwind-api` |
| **A board, branches and a README** | [Projects & Issues](/handouts/github-projects-and-issues), [Branching](/handouts/branching-exercise), [Markdown and README Files](/handouts/markdown-and-readmes) | Your Capstones 1 and 2 |

**Want a detailed plan?** The **[Capstone 3 Task List](/handouts/capstone-3-task-list)** breaks the whole project into small steps, in order, with a checkbox for each.

## Your board

You set it up in [Setup, Step 10](/handouts/capstone-3-setup#step-10-make-your-project-board): the two bug issues and a card for each Phase 1 endpoint. Then, on Wednesday 12/23:

- [ ] **Write three user stories in your own words**, on these three cards: **all categories**, **a category's products**, and **add a category (admin only)**: *As a (role), I want (something) so that (benefit).* There's a model below.

Building any optional steps? Add one card per step, when you start it.

### A model user story

The "one category" card, as an example for your three. The **title** is short, the **story** says who wants it and why, and the **checks** say when it's done:

```text
Title:  See one category

As a shopper, I want to see one category's name and description,
so that I know what kind of products it has.

- [ ] GET /categories/1 answers 200 OK, with that category
- [ ] A category that doesn't exist answers 404 Not Found
- [ ] Anyone can see it, without logging in
```

> [!TIP] Who is the user?
> Here there are two: a **shopper** on the website (anyone, or a logged-in **user**) and an **admin** who runs the store. Stories about adding, changing or deleting are an admin's.

## Work like a backend developer

Every card (or a group of cards, like the three GETs) goes the same way, the way you fixed StagePass:

1. **Branch:** from `main`, a branch named after the work, like `categories-get` or `bug-search`.
2. **Write the request first.** A bug: send the request that shows it, and see the wrong answer yourself. A new endpoint: write its request in Insomnia **before** the code, and see the 404.
3. **Build or fix it**, one layer at a time: controller, service, repository. Restart, and send the request again.
4. **Check it twice:** your request, then the Insomnia tests for that part. Then look at the website.
5. **Commit** on the branch, with a clear message, and the issue's number when it fixes one: `Fix the search leaving products out (fixes #1)` (use your issue's number). When the commit reaches `main` on GitHub, `fixes #1` closes the issue, and the board moves its card to **Done**.
6. **Merge** into `main`, and **push**. `main` always runs.

> [!TIP] Read the comments first
> The starter's unfinished classes have **comments that say what's missing**, like `// add the appropriate annotation for a get action`. They're your to-do list. When a comment's job is done, **delete the comment**: leftover to-do comments are clutter in a finished project.

## Phase 1: Categories

- **Start with `GET /categories`:** it's the only one the **website** uses, and when it works, the website's category list fills in. Then the other two GETs (one category, and a category's products): the website doesn't use them, but the Phase 1 tests check them. Then add, change and delete.
- **Look at `ProductsController`.** It's in the same project, it's finished, and it shows how this project does a REST controller, its URLs and admin-only actions. Read it before you write `CategoriesController`.
- **Don't forget `@CrossOrigin`** on the class, like `ProductsController`. The *Running the Website* document says every controller needs it: without it, Insomnia works but the website can't call your controller.
- **Check what's already there** before you write a new method. The services and repositories may already have part of what you need, like a category's products.
- **The status codes:** the Phase 1 tests check them. A test named `POST Category - As User (Should Fail)` expects **403**, and `No Auth` expects **401** ([401 or 403?](/handouts/jwt#_401-or-403)). Read a failing test's message: it says what it got and what it expected.
- **Test as all three:** no token, a **user's** token and the **admin's** token. Only the admin may add, change or delete.

## Phase 2: Find and fix the bugs

You did this in StagePass. The difference: here, the issue says what users see, **not where the bug is**.

- **Reproduce first.** The document's tip for Bug 1: call `GET /products` with no filters, then count the products in your database in Workbench. Different numbers? You've seen the bug.
- **Know the right answer before you test.** For each search, work out in Workbench what it **should** return (a `SELECT` with a `WHERE`). Then compare.
- **Test every filter, alone and together:** `cat`, `minPrice`, `maxPrice`, `subCategory`. The document says "bug(s)": there can be more than one mistake.
- **Bug 2:** as the admin, change a product's stock **and** its price, and send it. Then GET the product again. Which change stuck? *Optional:* look at the row in Workbench, to see whether the database has it.
- **Then follow the layers** with the debugger: put a breakpoint where the request comes in, and step until a value is wrong.
- **Fixed one?** Run the whole **Phase 2** folder, not just one request: a fix can break another search.

### The tests that prove your fixes

They're already written for you, in the **2 - Phase 2: Bug Fixes (Required)** folder of **Capstone 3 API Tests**:

| Bug | The test that proves it | With the bug | After your fix |
|---|---|---|---|
| **Bug 1:** the search | **2.1** Search returns the complete product list (Bug 1) | Red | Green |
| **Bug 2:** the stock | **2.11** Update saves all fields incl. stock (Bug 2) | Red | Green |

Run the **0 - Setup** folder first, then the **whole** Phase 2 folder: 2.11 checks the change that 2.9 sends, so it can't pass on its own. Other tests can be red too while a bug is there.

> [!TIP] Changed 12/29: no more "My bug requests"
> An earlier version of this page asked for a request of your own for each bug, and an exported `insomnia-collection.yaml`. **Both are optional now**, because the tests above already do that job. Already made them? Keep them or delete them; either is fine.

> [!NOTE] Unit tests: a stretch goal
> The starter comes with `ProductRepositoryTest`. Writing a few like it is a stretch goal, for after Phase 2: see [Unit tests](#unit-tests). For the bugs, [the class's Phase 2 tests](#the-tests-that-prove-your-fixes) are what counts.

## Optional phases

**First, finish the required part:** Phases 1 and 2 work, your README and board are done, and it's all merged and pushed. That's a complete Capstone, and **you can stop there**.

Have time and want more? **Take one small step at a time.** Seeing an empty cart is a step. Adding a product to it is the next one. After each, run the tests, commit, merge, and decide if you want another. Each phase has its own folder in the Insomnia tests, and the [Task List](/handouts/capstone-3-task-list#part-3-keep-building-optional) shows which tests go with each step.

The cart is the best place to start. The profile is shorter and doesn't need the cart. Checkout needs the cart. Whatever you don't build goes on your **Future Versions** list.

### Phase 3: Shopping cart

**The idea:** the `shopping_cart` table has **one row per product** in a user's cart. The website wants the **whole cart** back, every time, with each product's details and the totals. So the cart has two kinds of classes, and they're already in the starter:

- An **entity** is shaped like the **table**.
- A **DTO** (data transfer object) is shaped like the **JSON**: it's made to carry data in a request or a response, and it has no table.

| Class | What it is | You use it to |
|---|---|---|
| **`CartItem`** | an `@Entity`: one row of `shopping_cart` (user, product, quantity) | **save** and **read** rows, with `ShoppingCartRepository` |
| **`ShoppingCart`** and **`ShoppingCartItem`** | **DTOs**: plain classes, not entities | **send** the cart back as JSON |

#### Where the cart's JSON comes from

The document shows the JSON the website expects (p. 12). **You don't write any JSON yourself:** fill in a `ShoppingCart` and return it, and Spring turns it into exactly that shape. Open `ShoppingCart` and `ShoppingCartItem` next to the document's JSON, and match them up:

| In the JSON | Comes from |
|---|---|
| `"items": { "1": {...}, "15": {...} }` | `ShoppingCart`'s `items` field is a **`Map`**: product ID → item. Spring writes a `Map` as a JSON object, with each key as a name in quotes. New to maps? See `put` and `get` in [`HashMapDemo`](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook3a/hashmaps/solutions/HashMapDemo.java). |
| `"product": {...}` | `ShoppingCartItem` holds a whole `Product`, so it comes out with every product field |
| `"quantity"`, `"discountPercent"` | `ShoppingCartItem`'s fields |
| `"lineTotal"` and `"total"` | **no field at all:** a getter that **calculates** it (`getLineTotal()`, `getTotal()`). Spring writes every getter, so a calculated value shows up too, just like `hibernateLazyInitializer` did in Part 6. |
| no `"productId"` next to `"product"` | `ShoppingCartItem`'s product ID getter has `@JsonIgnore` |

So your service's job for the GET is: for each of the user's `CartItem` rows, look up its `Product`, put the product and the row's quantity into a new `ShoppingCartItem`, and add that to a `ShoppingCart`. Read `ShoppingCart` first: it already has methods that help.

#### The steps

- **The controller:** `ShoppingCartController` at `/cart`, with `@CrossOrigin`, for **logged-in users only** (`@PreAuthorize("isAuthenticated()")` on the class: [JWT: Protecting a method](/handouts/jwt#protecting-a-method)). `getCart` already finds the logged-in user's ID.
- **Step 1: GET, empty cart first:** a cart with no rows should come back as `{"items": {}, "total": 0}` (test **3.4**). The POST, next, gives you something to show.
- **Step 2: POST `/cart/products/{id}`:** not in the cart yet? Save a new row with quantity 1. Already there? Add 1 to its quantity. `ShoppingCartRepository` already has a query that finds one user's row for one product. Return the whole cart, with **201** (tests **3.5** to **3.7**).
- **Step 3: DELETE `/cart`:** delete all of the user's rows, then return the empty cart with **200**, not 204: the website needs the cart back. The service method needs `@Transactional` (the document says why) (tests **3.11**, **3.12**).
- **Bonus: PUT `/cart/products/{id}`:** the body has the new `quantity`. Change it only if the product is already in the cart (tests **3.9**, **3.10**).
- **On the website:** log in, add a product twice, open the cart: quantity 2, and the right totals.

### Phase 4: Profile

The `profiles` table has one row per user, made when they register. `ProfileService` and `ProfileRepository` exist; `ProfileController` doesn't.

- **Look at `Profile` first:** its `@Id` is the **user's ID**. So finding a user's profile is finding a profile by ID, which the repository can already do.
- **Add to `ProfileService`** what the controller needs: get a profile, and update one.
- **Create `ProfileController`** at `/profile`, with `@CrossOrigin`, logged-in users only. Both actions use the logged-in user, like the cart's `getCart`: there's no ID in the URL.
- **GET `/profile`:** the logged-in user's profile (test **4.2**).
- **PUT `/profile`:** change the logged-in user's profile from the body, and return it (tests **4.3**, **4.4**). Use the logged-in user's ID, never an ID from the body: otherwise anyone could change someone else's profile.
- **On the website:** log in, open the profile, change it, and refresh.

### Phase 5: Checkout

Nothing exists yet, but the `orders` and `order_line_items` tables are in your database. It's [Northwind API Part 8](/handouts/northwind-api-part-8) again: save an order, then one line item per product, all or nothing.

- **Plan on paper first:** the layers (model, repository, service, controller), and where each column's value comes from.
- **Two entities and two repositories**, for `orders` and `order_line_items`. Copy the column names from your store's database script.
- **Where the values come from:** the user from `Principal`; the date is now; the **address, city, state and zip from the user's profile** (Phase 4 helps); shipping 0. Each line item: the new order's ID, the product, the quantity from the cart, and the product's **price right now** (`sales_price`: if the price changes later, the order still shows what they paid).
- **One `@Transactional` service method:** get the cart; empty cart → **400**; save the order; save a line item for each cart item; then empty the cart (the cart's service can already do that, if you built DELETE).
- **`OrdersController`:** POST `/orders`, no body, logged-in users only. Return the saved order, with **201** (tests **5.5** to **5.7**).
- **Check in Workbench:** one new `orders` row, one `order_line_items` row per product, and an empty `shopping_cart` for that user. The website has no checkout button, so on demo day you show it in Insomnia.

### Unit tests

Small, and you can write them any time after Phase 2: they don't need the cart, the profile or checkout. The starter comes with one test class, `ProductRepositoryTest`, which runs against its own small in-memory database, so your store's data is safe. [Northwind API Part 5](/handouts/northwind-api-part-5) shows how to write tests like it.

- **Run the test that's there:** the green ▶ next to `ProductRepositoryTest`. It passes.
- **Read `test-insert-data.sql`** (in `src/test/resources`): the rows your tests can count on. They're not your store's rows.
- **Add one line at the very top of `test-insert-data.sql`**, so the product IDs start at 1 again for every test:
  ```sql
  ALTER TABLE products ALTER COLUMN product_id RESTART WITH 1;
  ```
  Without it, the starter's test can fail as soon as you add a second one (`Because product 1 should exist in the test database`): the rows are added again for each test, with new IDs.
- **Write two or three tests of your own**, each checking one repository method that your endpoints use: arrange, act, assert. For example, a category's products: are they **only** that category's? What comes back for a category that doesn't exist? Not sure what deserves a test? See [What to test](/handouts/unit-testing#_6-what-to-test).
- **Name them** the way we do in class: `findByCategoryId_should_returnEmptyList_whenCategoryIsMissing` ([Test methods](/handouts/java-code-conventions#test-methods)). The starter's name is a little different (`getById_shouldReturn_theCorrectProduct`). Either style is fine: pick one, and use it for all of yours.
- **See each one fail once:** change the expected value, run it, read the message, then change it back.
- Commit (`Add product repository tests`), merge and push.

**How it counts**, on required features (the biggest part of Completion of Objectives):

| What works, correctly | Level |
|---|---|
| Phases 1 and 2 | **Meeting**: everything the Capstone requires |
| And the shopping cart (see it, add a product, empty it) | **Exceeding** |
| And **both** the profile and checkout, plus [two or three unit tests of your own](#unit-tests) | **Leading** |

An optional step you skip or don't finish **doesn't count against you**, as long as everything required still works. So protect the required part first: a finished Phases 1 and 2 beats a half-working cart.

**Make it your own** (also optional, and quick):
- **Your own products:** add two or three as `INSERT`s at the end of your store's database script, and commit it, so they come back after every reset. They show up on the website. (Avoid a product in **category 3** that costs **$80 to $90**: test **2.6** expects exactly one.)

## One bite a day

**An example pace, not a schedule.** Go faster if you can, or trade days around the holiday. The one date to aim for: **the required part works by the end of Tuesday 12/29**. Whatever your pace, end each day with something that **runs**, is **committed**, and is **pushed**.

| Day | The bite | Done when |
|---|---|---|
| **Wed 12/23** | Set up, the board and your three stories. | The API runs, the website shows products, the repository and board are public. |
| **Thu 12/24** (10:45 am start) | Phase 1's three **GETs**. | The website's category list works; the GET tests pass. |
| **Mon 12/28** | Phase 1's **add, change and delete**, admin only. | The whole **Phase 1** folder passes. |
| **Tue 12/29** | Phase 2: **both bugs**, a branch each. | The whole **Phase 2** folder passes. The required part is done. |
| **Wed 12/30** | The **README** (screens, interesting code, Future Versions), and the board. **Rehearse your demo.** | Someone else could run it from your README. |
| **Thu 12/31, 8:30 am** | Present (10 minutes). | |

**Ahead?** Do the next bite early, Wednesday's too. Once the README and board are done, any time left is for the [optional phases](#optional-phases), one small step at a time.

**Can't work after Thursday's office hours?** That's fine. Then Monday's bite is Thursday's and Monday's together. Start with the GETs, and bring your questions to Monday's office hours.

## Test it like a shopper and an admin

Run the API and try each one. The last column is what should happen.

| Try this | What should happen |
|---|---|
| The website's **category list** | Every category from your database |
| Choose a **category** in the website's filter | Only that category's products. The website uses the **search** for this (Phase 2), not Phase 1's products endpoint. |
| `GET /products`, no filters | The same number of products as the `products` table |
| Each **filter**, alone and together | What your `SELECT` in Workbench says |
| `GET /categories/999` | **404** |
| `PUT` or `DELETE /categories/999` as the admin | **404**, not 200 or 500 |
| **Add a category** as the admin | **201**, and it's on the website after a refresh. Then delete it. |
| Add, change or delete a category as a **user** | **403**. With no token at all: **401**. |
| **Change a product's stock** as the admin | The new stock, in the GET and in Workbench |
| **Run your store's database script**, then the **0 - Setup**, **Phase 1** and **Phase 2** folders | All green |

## What makes a capstone stand out

**It works**
- [ ] All six category endpoints work, with the right status codes, and only an admin can change categories
- [ ] Both bugs are fixed, and every row of [Test it like a shopper and an admin](#test-it-like-a-shopper-and-an-admin) does what it should
- [ ] The whole **Phase 1** and **Phase 2** test folders are green, including the [two tests that prove your fixes](#the-tests-that-prove-your-fixes)

**The code is easy to read**
- [ ] Your code follows the starter's layers: the controller takes the request, the service decides, the repository talks to the database
- [ ] Java naming, small methods, formatted code (**Cmd+Option+L** / **Ctrl+Alt+L**) ([Java Code Conventions](/handouts/java-code-conventions))
- [ ] No commented-out code, no leftover `System.out.println` debugging, and the starter's to-do comments are gone once they're done

**The repository tells the story**
- [ ] A **public** repository, linked on the class GitHub sheet, with everything merged into `main`
- [ ] **A commit for each piece of work**, with a clear message (`Add the category GETs`), on **branches**, and the issue number when it fixes one
- [ ] A **README** with what it does, how to run it (which store, which database script, `DB_PASSWORD`), **pictures of the website and of your passing tests**, one interesting piece of code, and your **Future Versions** list ([template](/handouts/markdown-and-readmes)). Pictures go in an `images` folder, with nothing stray in the project's top folder.
- [ ] A public **project board**: the bug issues, your Phase 1 cards and your three stories, each card in the right column

**It's yours**
- [ ] You can explain every line you changed. AI follows the [AI Use Policy](/handouts/ai-use-policy): your own attempt first, and you'll be asked about your code on demo day.

**Not this time:** changing the website (its name, colors or layout: the document allows it, but it earns no credit here), payment, emails, or a big feature from AI that you can't explain line by line.

## Demo day (Thursday 12/31)

**We start at 8:30 am Central**, not 10:45. You have **10 minutes**:
1. **The website:** browse the categories, and use a filter that used to be wrong. Log in. Built the cart? Add something to it on the website. Built checkout? Send `POST /orders` in Insomnia, then show the empty cart (the website has no checkout button).
2. **Insomnia:** run the **0 - Setup** folder (fresh tokens), then the **Phase 1** and **Phase 2** folders, and show them green. Then send one admin-only request with a **user's** token, and show the 403.
3. **One interesting piece of code** you wrote or fixed, and explain it ([Anatomy of Java Code](/handouts/code-anatomy#_3-explain-a-method-out-loud)). A bug fix is a great choice: what was wrong, how you found it, and why your fix works.
4. **One thing you learned**, or would do differently next time (30 seconds).
5. **Answer questions** if there's time.

- [ ] Rehearse once, out loud, on Wednesday, with a timer
- [ ] Before you present: run your store's database script again, then start the API, so the data is fresh.
- [ ] Practice [the four questions](/handouts/code-anatomy#_4-the-four-questions) with a partner, on a method you wrote

## AI prompts that help you think

Your own attempt first ([AI Use Policy](/handouts/ai-use-policy)). These ask AI to **explain or question you**. If it answers with code anyway, ask it for a hint instead.

- **Planning:** "I'm adding a categories controller to an existing Spring Boot API that already has a products controller. Ask me questions, one at a time, that help me plan which layers I need to change. Don't write any code."
- **A bug:** "My search endpoint returns fewer products than the table has. What should I check first, layer by layer, with the debugger? Don't fix it for me."
- **Status codes:** "Quiz me on which HTTP status code each of these should return: a new category, a missing category, a user who isn't an admin, no token."
- **A failing test:** paste the test's name and its failure message: "Explain what this test expected and what my API answered. Don't write code."
- **Presenting:** "Ask me five questions a classmate might ask about this bug fix I made."

## Stuck?

1. **20-minute rule:** stuck for 20 minutes? Stop and ask.
2. **Office hours:** the times are under **Key dates**, at the top of this page.
3. **Setup problems:** the [Setup page's Stuck? table](/handouts/capstone-3-setup#stuck).
4. **A 401 or 403 you didn't expect:** [JWT: Stuck?](/handouts/jwt#stuck). Tokens expire: run Insomnia's whole **0 - Setup** folder again.
5. **The data looks wrong after testing:** run your store's database script again. It resets everything. Then run **0 - Setup** again: the reset deletes its test user.
6. **It works in Insomnia but not on the website:** does your controller have `@CrossOrigin`, like `ProductsController`? Then check that the API is running on port 8080, and refresh the page.
7. **"would be overwritten by checkout" when switching branches?** Commit your changes first. Never click Force Checkout.
