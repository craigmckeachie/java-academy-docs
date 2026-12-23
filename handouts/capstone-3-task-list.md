---
publish: true
title: Capstone 3 Tasks
section: Capstones
group: Capstone 3
order: 6
---

<!-- Instructor note: Drafted 12/21, ready to publish 12/23 with the Guide and Setup pages. Restructured 12/22 into three parts with stopping points and one target date, so the optional work invites instead of stresses; the day-by-day example pace is in the Guide's "One bite a day". The optional phases' details live in the Guide. Part 3 has no checkboxes on purpose: the page's progress bar counts every checkbox, and required work alone should reach 100%. Never give away Capstone code: no fix method names, no endpoint code. -->

# Capstone 3 Task List: the Store's API, Step by Step

**For anyone who wants a detailed project plan.** This page breaks the whole Capstone into small tasks, in the order to build them. Do them top to bottom, and check each one off. The **[Capstone 3: How to Do Well](/handouts/capstone-3-guide)** guide has the tips and an example pace; the **[Capstone 3 Setup](/handouts/capstone-3-setup)** page has the setup steps. This page is the to-do list behind both.

| Part | What's in it | Who it's for |
|---|---|---|
| **[1. The required store](#part-1-the-required-store)** | Setup, the six category endpoints, the two bugs | Everyone |
| **[2. Ready to present](#part-2-ready-to-present)** | README, board, quality check, rehearsal | Everyone. **Finish this, and your Capstone is complete.** |
| **[3. Keep building](#part-3-keep-building-optional)** | Small extra steps: a cart, a profile, checkout, unit tests, your own ideas | Anyone with time left who wants to |

**One date to aim for:** finish Part 1 by the end of **Tuesday 12/29**. Sooner is great. If you're not going to make it, bring your code to office hours: that's what they're for.

> [!TIP] After every task
> Send the request again, then run that part's folder in Insomnia. Then **commit and push** with a clear message (`Add the category GETs`). Work on a **branch** for each section below, and merge it into `main` when it works ([Work like a backend developer](/handouts/capstone-3-guide#work-like-a-backend-developer)).

## Part 1: The required store

### Set up (in class)

- [ ] Read the whole Capstone 3 document (the PDF), and write down your questions
- [ ] Do every step of **[Capstone 3 Setup](/handouts/capstone-3-setup)**, and check its **[Are you done?](/handouts/capstone-3-setup#are-you-done)** list: the database, the API, the Insomnia tests, the website, the repository and the board
- [ ] **Your board:** the two bug issues, a card for each of the six Phase 1 endpoints, and **three user stories in your own words** ([which three, and a model](/handouts/capstone-3-guide#your-board))
- [ ] Open `ProductsController` and read it from top to bottom: it's the model for everything in Phase 1
- [ ] Commit and push

**Homework, before you start Phase 1:**

- [ ] Read the **entire PDF and the [Capstone 3 Guide](/handouts/capstone-3-guide) several times**, start to finish. You'll notice something new each time: cross off the questions you can now answer, and ask about the rest

### Phase 1: the three GETs

On a branch, like `categories-get`. If a picture helps, draw the layers these GETs touch first ([the layers picture](/handouts/spring-annotations#the-layers)).

- [ ] **Read the comments** in `CategoriesController` and `CategoryService`: they say what's missing
- [ ] **Make it a controller:** the annotations above the class (a REST controller, the `/categories` URL, and `@CrossOrigin`), and a constructor that gets the two services
- [ ] **GET `/categories`:** fill in the service method, then the controller method. Restart, and send **1.1** in Insomnia.
- [ ] Refresh the website: **the category list fills in**
- [ ] **GET `/categories/{id}`:** one category (**1.2**). A category that doesn't exist gives **404**, not 200 with nothing (**1.3**). `ProductsController` shows how.
- [ ] **GET `/categories/{id}/products`:** that category's products (**1.4**). Check what the product service already has before you write anything new.
- [ ] Run the **1 - Phase 1** folder: 1.1 to 1.4 pass. The others fail until you build the next three endpoints.
- [ ] Commit (`Add the category GETs`), merge into `main`, and push. Move the three cards to **Done**.

### Phase 1: add, change and delete

On a new branch, like `categories-admin`. **Only an admin** may do these three.

- [ ] **POST `/categories`:** save the category from the body, and return it with **201** (**1.7**)
- [ ] **PUT `/categories/{id}`:** change its name and description, and return it with **200** (**1.11**, **1.12**)
- [ ] **DELETE `/categories/{id}`:** delete it, and return **204** (**1.14**, **1.15**)
- [ ] **A category that doesn't exist:** PUT and DELETE give **404** (try `/categories/999` as the admin)
- [ ] **Admin only:** the same rule as `ProductsController`'s add, change and delete. A user's token gives **403** (**1.6**, **1.10**, **1.13**), no token gives **401** (**1.5**).
- [ ] Run the whole **0 - Setup** folder, then the whole **1 - Phase 1** folder: **all green**
- [ ] On the website: add a category in Insomnia, refresh, see it, then delete it
- [ ] Commit, merge into `main`, and push. Move the cards to **Done**. **Phase 1 is done.**

### Phase 2: the two bugs

One branch per bug, like `bug-search` and `bug-update`. For each one, in order ([Phase 2 tips](/handouts/capstone-3-guide#phase-2-find-and-fix-the-bugs)):

**Bug 1: the search leaves products out**

- [ ] **Reproduce it:** count the rows in your `products` table in Workbench, then send `GET /products` with no filters. Different numbers?
- [ ] **Your own request first:** add it to a new Insomnia folder, **My bug requests**, with a test that fails because of the bug ([Insomnia: Scripts](/handouts/insomnia#scripts))
- [ ] **Know the right answers:** for each filter (`cat`, `minPrice`, `maxPrice`, `subCategory`), alone and together, write the `SELECT` in Workbench that says what it **should** return
- [ ] **Find it with the debugger:** a breakpoint where the request comes in, then step through the layers until a value is wrong
- [ ] **Fix it**, restart, and check: your request passes, every filter matches your `SELECT`, and the whole **2 - Phase 2** folder passes its search tests (**2.1** to **2.6**)
- [ ] On the website: choose a category in the filter, and count its products
- [ ] Commit with the issue's number (`Fix the search leaving products out (fixes #1)`), merge into `main`, and push. The issue closes, and its card moves to **Done**.

**Bug 2: a product's stock doesn't save**

- [ ] **Reproduce it:** as the admin, change a product's stock **and** its price, then GET it again. Which change stuck?
- [ ] **Your own request first**, in **My bug requests**, with a test for the stock
- [ ] **Find it, fix it**, restart, and check: your request passes, and so do **2.7** to **2.12**
- [ ] Commit with the issue's number, merge into `main`, and push

**Both fixed?**

- [ ] Run **0 - Setup**, **1 - Phase 1** and **2 - Phase 2**, then run them all again: **all green, both times**
- [ ] Everything is merged into `main` and pushed. **The required store is done.**

## Part 2: Ready to present

Do this **before** anything optional, even if you're early. Then you have a finished Capstone, whatever happens next.

### Finish and polish

- [ ] Every row of [Test it like a shopper and an admin](/handouts/capstone-3-guide#test-it-like-a-shopper-and-an-admin) does what it should
- [ ] **Export your Insomnia collection** (with **My bug requests** in it) into the project as `insomnia-collection.yaml` ([how](/handouts/northwind-api-part-2#save-your-insomnia-collection-in-the-project)), and commit it
- [ ] **README.md:** what it does, how to run it (which store, which database script, `DB_PASSWORD`), **pictures of the website and of your passing tests**, one interesting piece of code (a bug fix is a great one), and your **Future Versions** list, ranked ([template](/handouts/markdown-and-readmes)). The cart, profile and checkout are good ideas for that list if you don't build them. Pictures go in an `images` folder.
- [ ] **Project board:** every card you finished is in **Done**, and the bug issues are closed
- [ ] **Branches:** everything is merged into `main`, and `main` runs. **Only `main` on GitHub is graded.**
- [ ] **Presentation:** pick your interesting piece of code, and rehearse your 10 minutes once, out loud, with a timer ([Demo day](/handouts/capstone-3-guide#demo-day-thursday-12-31))

### Quality check

Your Capstone is graded on **Completion** (the tasks above, your README and board, and your presentation) and **Quality**. The biggest part of Completion is that every required feature works without errors, and the biggest part of Quality is formatting, names and structure. Go through this list before demo day:

- [ ] **Commit history:** a commit for each piece of work, with clear messages, on branches, spread across the days
- [ ] **User experience:** the right status code for every request, and bad input (a missing category, no token, a user's token) never gives a 500
- [ ] **Code formatting and structure:** every file you changed is formatted (**Cmd+Option+L** / **Ctrl+Alt+L**), good names ([Java Code Conventions](/handouts/java-code-conventions)), each layer does its own job (the controller takes the request, the service decides, the repository talks to the database), and no commented-out code, leftover `System.out.println` debugging or done to-do comments
- [ ] **Code comments:** a good README and clear names explain your project, so few comments is fine ([Comments](/handouts/java-code-conventions#comments))
- [ ] **Check your own code:** run the [AI Code Check](/handouts/ai-code-check) prompt, then decide on each point and type any changes yourself

> [!TIP] You can stop here
> **Your Capstone is complete.** Part 3 is extra. Skipping it isn't falling behind, and spending the time on explaining your code and rehearsing your demo is a good choice too.

## Part 3: Keep building (optional)

Curious, and have time left? **Take one small step, see it work, and decide if you want another.** You don't have to finish a phase to get something out of it, and every step is one more thing you can show and talk about in an interview.

One branch per step. The details and hints for each phase are in the Guide. These steps have no checkboxes, so the progress bar at the top reaches 100% when Parts 1 and 2 are done.

**[Phase 3: Shopping cart](/handouts/capstone-3-guide#phase-3-shopping-cart):** the best place to start. The website's cart begins to work.

- **Step 1: see an empty cart.** GET `/cart` for the logged-in user (**3.1**, **3.4**)
- **Step 2: add a product.** POST `/cart/products/{id}` (**3.2**, **3.5** to **3.8**), then watch it appear in the website's cart
- **Step 3: empty the cart.** DELETE `/cart` (**3.3**, **3.11**, **3.12**)
- **Bonus: change a quantity.** PUT `/cart/products/{id}` (**3.9**, **3.10**)

**[Phase 4: Profile](/handouts/capstone-3-guide#phase-4-profile):** a short one, and it doesn't need the cart.

- **Step 1: see your profile.** GET `/profile` (**4.1**, **4.2**)
- **Step 2: change your profile.** PUT `/profile` (**4.3** to **4.5**)

**[Phase 5: Checkout](/handouts/capstone-3-guide#phase-5-checkout):** the big one. It needs the cart first, and the profile helps.

- **Turn the cart into an order**, with a line item per product (the whole **5 - Phase 5** folder)

**[Unit tests](/handouts/capstone-3-guide#unit-tests):** small, and they don't need the other phases.

- **Run the starter's test**, `ProductRepositoryTest`, and read it
- **Write two or three of your own**, like it

**[Make it your own](/handouts/capstone-3-guide#optional-phases):** quick, and you can do it without the other phases.

- Your own products in your store's database script
- Your store's name on the website (in its own repository)

**After each step:**

- Run **every** folder you've built again, so you know nothing else broke. (Partway through a phase, only the tests for the steps you've built will pass.) Then commit, merge into `main`, and push.
- Add it to your README, take it off **Future Versions**, and export your Insomnia collection again if you changed it

**Ran out of time in the middle of a step?** Leave it on its branch, so `main` keeps working, and put it on your **Future Versions** list. That's what real teams do.
