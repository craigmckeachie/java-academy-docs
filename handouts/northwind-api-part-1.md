---
publish: true
title: "Northwind API: Part 1"
section: "Exercises & Workshops"
group: Week 10
order: 2
---

# Northwind API, Part 1: A Controller with a List

This week you build a **Northwind API** one layer at a time. Today is the top layer: a **controller** that answers requests from a list in memory. No database yet: that's Monday.

**You'll practice:** making a Spring Boot project, `@RestController`, `@GetMapping`, `@PathVariable`, `@PostMapping`, `@RequestBody`, and testing in Insomnia. Each one is explained in [Spring Annotations by Layer](/handouts/spring-annotations).

**Watch first:** the demos "Your First Spring Boot App" and "Add One with POST". The finished demo code is [sakila-api-1-list](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-1-list){target="_blank"} (the GETs) and [sakila-api-1b-post](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-1b-post){target="_blank"} (adds the POST): same idea, with actors instead of products.

## Step 1: Make the project

1. Open this link. Everything is already filled in: **Spring Boot 4.0.10**, Java 17, Group `com.pluralsight`, Artifact `northwind-api`, and the **Spring Web** dependency.

   **[Make northwind-api on start.spring.io](https://start.spring.io/#!type=maven-project&language=java&platformVersion=4.0.10&packaging=jar&configurationFileFormat=properties&jvmVersion=17&groupId=com.pluralsight&artifactId=northwind-api&name=northwind-api&packageName=com.pluralsight.northwindapi&dependencies=web){target="_blank"}**

2. Check that the version says **4.0.10** (not the newest), then click **Generate**.
3. Unzip it into your **`workbook-8`** folder. In IntelliJ: **File → Open…**, pick the `northwind-api` folder.
4. **Every new Spring Boot project:** set IntelliJ's Maven to **Bundled** for this project, and reload Maven: [Set Maven for Spring Boot](/handouts/spring-boot-maven). Without it, the first run fails with *JVM target 5*.
5. Run `NorthwindApiApplication` (the green ▶ next to `main`). The console says **Tomcat started on port 8080**.
6. In Chrome, open `localhost:8080`. A **Whitelabel Error Page** (404) means it works: the server is up, there's just nothing there yet.

> [!WARNING] Use 4.0.10
> Capstone 3 uses Spring Boot 4.0. The newest version on start.spring.io is different enough to cause surprises. If the link didn't keep 4.0.10, pick it by hand.

## Step 2: The `Product` class

1. Right-click the `com.pluralsight.northwindapi` package → **New → Package** → `model`.
2. In `model`, make a class `Product` with three fields:

   | Field | Type |
   |---|---|
   | `productId` | **`Integer`** (not `int`) |
   | `productName` | `String` |
   | `unitPrice` | `BigDecimal` |

3. Generate (**Cmd+N** / **Alt+Insert**) an **empty constructor**, a constructor with **all three fields**, and **getters and setters** for all three.

> [!IMPORTANT] Why `Integer`, not `int`?
> A new product has **no ID yet** until the server gives it one. An `Integer` can be empty (`null`); an `int` can't. With `int`, adding a product in Step 5 fails with **400 Bad Request**.

## Step 3: A controller that returns the list

1. Make a package `controller` (next to `model`) and a class `ProductController` in it.
2. Mark the class with **`@RestController`** and **`@RequestMapping("/api/products")`**.
3. Give it a field: a `List<Product>` named `products`, set to a new `ArrayList`.
4. In the controller's **constructor**, add these four products (they're the first four in Northwind):

   | `productId` | `productName` | `unitPrice` |
   |---|---|---|
   | 1 | Chai | 18.00 |
   | 2 | Chang | 19.00 |
   | 3 | Aniseed Syrup | 10.00 |
   | 4 | Chef Anton's Cajun Seasoning | 22.00 |

   Write prices as `new BigDecimal("18.00")`.

5. Add a method `getAllProducts()` marked **`@GetMapping`** that returns the list.
6. **Stop and run again** (the app doesn't see code changes until you restart it). Open `localhost:8080/api/products`: a JSON list of four products.

## Step 4: One product by ID

1. Add a method `getProductById(...)` marked **`@GetMapping("/{id}")`**, with a parameter **`@PathVariable int id`**.
2. Loop through the list and return the product whose ID matches. No match? Return `null` for now (Monday it becomes a proper 404).
3. Restart. Open `localhost:8080/api/products/2`: Chang.

## Step 5: Add a product with POST (after the 1:00 demo)

1. Add a method `addProduct(...)` marked **`@PostMapping`**, with a parameter **`@RequestBody Product product`**.
2. Give it the next ID (`products.size() + 1`), add it to the list, and return it.
3. Restart, then test it in **Insomnia** (next section).

> [!TIP] JSON keys are camelCase, like your fields
> Spring matches each JSON key to a field with **exactly** the same name. Write `"productName"` and `"unitPrice"`, the way they're spelled in `Product`, **not** Northwind's `ProductName` and `UnitPrice`. A key that doesn't match isn't an error: that field just comes back `null`. (Northwind's spelling only matters Monday, between Java and the database.)

## Step 6 (optional): Update with PUT, then DELETE

Done with the six checks? Add the last two verbs. Start with **PUT**.

**PUT `/api/products/{id}`** changes a product's name and price:

```java
    @PutMapping("/{id}")
    public Product updateProduct(@PathVariable int id, @RequestBody Product changes) {
        // TODO: loop over products. When the ID matches,
        //       copy the name and price from changes, and return the product.
        // TODO: no match? return null
    }
```

It takes **two** things: the ID from the URL (`@PathVariable`), and the new values from the body (`@RequestBody`). Look at `getProductById` for the loop.

**DELETE `/api/products/{id}`** removes a product, and sends back nothing:

```java
    @DeleteMapping("/{id}")
    public void deleteProduct(@PathVariable int id) {
        // TODO: loop with an index. When the ID matches,
        //       products.remove(index), then return.
    }
```

Use a loop with an `index` (`for (int index = 0; ...)`), not a for-each loop: Java doesn't let you remove from a list while a for-each loop is walking through it.

Restart, then test them with rows 7–10 of the table below.

## Test it in Insomnia

In Insomnia, make a collection **Northwind API** and save one request per row. Run them in order. Not working? Check the [REST Cheat Sheet](/java-academy-docs/handouts/rest-cheat-sheet){target="_blank"}.

| # | Verb | URL | Body (JSON) | You should get |
|---|---|---|---|---|
| 1 | GET | `http://localhost:8080/api/products` | | 200, four products |
| 2 | GET | `http://localhost:8080/api/products/2` | | 200, Chang |
| 3 | GET | `http://localhost:8080/api/products/99` | | 200, an empty body (for now) |
| 4 | POST | `http://localhost:8080/api/products` | `{ "productName": "Mishi Kobe Niku", "unitPrice": 97.00 }` | 200, the new product with `productId` 5 |
| 5 | GET | `http://localhost:8080/api/products` | | Five products |
| 6 | | *Restart the app*, then run request 5 again | | Four products again: the list lives in memory |

**Optional (Step 6):** restart first, so you start from the four products.

| # | Verb | URL | Body (JSON) | You should get |
|---|---|---|---|---|
| 7 | PUT | `http://localhost:8080/api/products/2` | `{ "productName": "Chang Tea", "unitPrice": 20.00 }` | 200, Chang Tea at 20.00 |
| 8 | DELETE | `http://localhost:8080/api/products/3` | | 200, and an empty body |
| 9 | GET | `http://localhost:8080/api/products` | | Three products, Chang Tea among them, and no 3 |
| 10 | POST | `http://localhost:8080/api/products` | request 4's body | 200, but look at the new `productId` |

**Notice:** after request 10 there are **two** products with ID 4. `products.size() + 1` only works if nothing is ever deleted. On Monday the database picks the IDs, and this can't happen.

## Commit and push

1. **Git → GitHub → Share Project on GitHub**, **public**, named `northwind-api`.
2. Commit with a message like `Add product controller with a list`, and push.
3. Link the repo on the class GitHub sheet.

You'll keep building in this same project all week.

**You're done when** all six Insomnia checks match, and the code is pushed and linked.

## Stuck?

| What you see | Fix |
|---|---|
| **Port 8080 was already in use** | Another app is still running. Stop it (the red ■ in IntelliJ's Run window), or close the other project, then run again. |
| **Whitelabel Error Page** on `/api/products` | Check the URL. Then check that `ProductController` has `@RestController` and `@RequestMapping("/api/products")`, and that the `controller` package is **inside** `com.pluralsight.northwindapi`. Spring only finds classes in that package and the ones inside it. |
| Your change doesn't show up | Stop the app and run it again. |
| POST gives **400 Bad Request** | Is `productId` an `Integer`? Is the JSON valid (commas between pairs, double quotes, none after the last)? Is the **Body** set to **JSON** in Insomnia? |
| A field comes back `null` after POST | The JSON key doesn't match the field name exactly: `productName`, not `productname` or `name`. |
| IntelliJ shows Spring classes in red | Maven didn't finish: click the Maven icon (top right of the pom) to reload. |
| **Cannot compile module ... configured for JVM target 5** | IntelliJ couldn't load the project's Maven: [Set Maven for Spring Boot](/handouts/spring-boot-maven) (do it for every new Spring Boot project). |

## Finished early?

- Step 6, if you haven't: PUT, then DELETE.
- Add `GET /api/products/count`, which returns how many products are in the list.
- Add `GET /api/products/search?name=chai` with `@RequestParam String name`, returning the products whose name contains that text (ignore upper and lower case).
