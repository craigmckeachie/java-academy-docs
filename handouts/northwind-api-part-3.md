---
publish: true
title: "Northwind API: Part 3"
section: "Exercises & Workshops"
group: Week 10
order: 5
---

# Northwind API, Part 3: A Service in Between

Yesterday your controller talked straight to the repository. Today a **service** goes in between: controller → service → repository. Your API answers exactly the same as yesterday; only the inside changes. Keep working in your **`northwind-api`** project.

**You'll practice:** `@Service`, a service asking for the repository in its constructor, and the controller asking for the service. The `@Service` row is in [Spring Annotations by Layer: Service](/handouts/spring-annotations#service-the-app-s-rules).

**Watch first:** this morning's **Service** demo. The finished demo code is [sakila-api-3-service](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-3-service){target="_blank"}. Your `ProductService` looks just like its `ActorService`.

**Read:** Workbook 8a pp. 59–60 (what a service is for) and 9a pp. 41–42 (`@Service` and a service's methods).

## Step 1: A `ProductService`

New package **`service`** (next to `controller`, `model` and `repository`), new class `ProductService`:

1. `@Service` above the class. IntelliJ adds the import with **Alt+Enter** (Mac: **Option+Return**).
2. A field `private final ProductRepository productRepository;` and a constructor that takes a `ProductRepository` and stores it. The same thing your controller has now.
3. Two methods:
   - `getAllProducts()` returns a `List<Product>`: `productRepository.findAll()`
   - `getProductById(int id)` returns an `Optional<Product>`: `productRepository.findById(id)`

The service gives back the `Optional`. Choosing 200 or 404 is the controller's job, so that part stays where it is.

## Step 2: The controller asks for the service

In `ProductController`:

1. Change the field to `private final ProductService productService;`, and the constructor to take a `ProductService`.
2. `getAllProducts()` returns `productService.getAllProducts()`.
3. In `getProductById()`, change only the first line: `Optional<Product> product = productService.getProductById(id);`. The `isPresent()` check and the 404 stay the same.
4. Delete the gray, unused `ProductRepository` import.

Your controller doesn't know about the repository anymore. The service does.

## Step 3: Test it in Insomnia

Run it. The same requests as yesterday, the same answers:

| # | Request | You should get |
|---|---|---|
| 1 | GET `/api/products` | 200, **77** products |
| 2 | GET `/api/products/2` | 200, Chang |
| 3 | GET `/api/products/999` | **404** |

Same answers? That's the point: a new layer changes the inside, not what the client sees.

## Step 4: A `SupplierService`, on your own

Yesterday's suppliers still go straight to the repository. Give them a service too, the same way:

1. `service/SupplierService.java`: `@Service`, the repository in the constructor, `getAllSuppliers()` and `getSupplierById(int id)`.
2. `SupplierController` asks for the `SupplierService` instead of the repository.
3. In Insomnia: `/api/suppliers` still gives **29**, and `/api/suppliers/999` a **404**.

Stuck? Open `ProductService` next to `SupplierService`: every line has a match.

## Commit and push

Commit with a message like `Add a service layer`, and push. It's the same `northwind-api` repo, so the link on the class GitHub sheet doesn't change.

**You're done when** both controllers call a service, the five requests (three for products, two for suppliers) give the same answers as yesterday, and it's pushed.

## Stuck?

| What you see | Fix |
|---|---|
| The app doesn't start: `required a bean of type '...ProductService' that could not be found` | `@Service` is missing above `ProductService`. If it's there: the `service` package must be inside `com.pluralsight.northwindapi`, next to `controller` (right-click `northwindapi`, not `java`, to make it). |
| `variable productService might not have been initialized` | The controller's constructor still takes or stores the repository. It takes a `ProductService` and stores it in `productService`. |
| `ProductService` is red in the controller | The import: click it and press **Alt+Enter** (Mac: **Option+Return**). |
| `findAll()` is red in the service | The field is a `ProductRepository`? And it's assigned in the constructor? |
| A **500** on `/api/products` | Read the red error in the console, then the SQL just above it. If it worked yesterday, compare your service with [sakila-api-3-service's](https://github.com/craigmckeachie/java-academy-demos/blob/main/spring/sakila-api-3-service/src/main/java/com/pluralsight/sakilaapi/service/ActorService.java){target="_blank"}. |
| **Port 8080 was already in use** | Another app is still running. Stop it. |

## Finished early?

- Did Monday's product count? Move it into the service: `getProductCount()` returns `productRepository.count()`, and the controller calls it. Didn't? Add `GET /api/products/count` now, through the service.
- Read ahead for the CRUD demo: Workbook 9a p. 47 (POST and DELETE) and 8a p. 63 (`save`, `existsById`, `deleteById`).
