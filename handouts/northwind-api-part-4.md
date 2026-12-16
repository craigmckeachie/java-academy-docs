---
publish: true
title: "Northwind API: Part 4"
section: "Exercises & Workshops"
group: Week 10
order: 6
---

# Northwind API, Part 4: Add, Change, Delete, Search

Your API can read products. Now it adds them (**POST**), changes them (**PUT**) and deletes them (**DELETE**), all saved in the database. Then it **searches**. Keep working in your **`northwind-api`** project.

**You'll practice:** `save()`, `existsById()` and `deleteById()` in the service; 201 Created, 204 No Content and 404 in the controller; derived queries; and `@RequestParam`.

**Two parts, two demos:**
- **Steps 1–4:** after the **CRUD** demo. Finished demo code: [sakila-api-4-crud](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-4-crud){target="_blank"}.
- **Steps 5–6:** after the **Search** demo. Finished demo code: [sakila-api-4b-search](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-4b-search){target="_blank"}.

**Read:** Workbook 9a p. 47 (POST and DELETE in a controller), 8a p. 63 (`save`, `existsById`, `deleteById`), and 9a p. 36 (derived queries). What `save`, `existsById` and `deleteById` do inside is on [Repository Methods](/handouts/repository-methods). Every keyword you can put in a name is on [Derived Queries](/handouts/derived-queries).

## Step 1: Four service methods

In `ProductService`, add:

| Method | Returns | What it does |
|---|---|---|
| `addProduct(Product product)` | `Product` | `productRepository.save(product)`. No ID yet, so `save` **inserts**, and the database picks the new ID |
| `productExists(int id)` | `boolean` | `productRepository.existsById(id)` |
| `updateProduct(int id, Product product)` | `Product` | Put the ID on the product (`setProductId(id)`), then `save` it. Now it has an ID that exists, so `save` **updates** |
| `deleteProduct(int id)` | nothing (`void`) | `productRepository.deleteById(id)` |

## Step 2: POST adds a product (201 Created)

In `ProductController`, a method with `@PostMapping` that:

- takes a `@RequestBody Product product`
- saves it: `Product savedProduct = productService.addProduct(product);`
- returns a `ResponseEntity<Product>`: `ResponseEntity.status(HttpStatus.CREATED).body(savedProduct)`

`HttpStatus` comes from `org.springframework.http`: **Alt+Enter** adds it.

## Step 3: PUT changes a product (200, or 404)

A method with `@PutMapping("/{id}")` that takes a `@PathVariable int id` **and** a `@RequestBody Product product`:

1. If `productService.productExists(id)` is **false**, return `ResponseEntity.notFound().build()`.
2. Otherwise call `productService.updateProduct(id, product)` and return `ResponseEntity.ok(...)` with the result.

> [!WARNING] Why the check comes first
> Without it, `save` looks for a product that isn't in the table and the app crashes with a **500** (`Row was already updated or deleted by another transaction`). A PUT to a product that isn't there should be an honest 404.

## Step 4: DELETE removes a product (204, or 404)

A method with `@DeleteMapping("/{id}")` that takes a `@PathVariable int id` and returns a `ResponseEntity<Void>` (`Void`, capital V: no body):

1. If `productService.productExists(id)` is **false**, return `ResponseEntity.notFound().build()`.
2. Otherwise `productService.deleteProduct(id)`, then `ResponseEntity.noContent().build()`: **204 No Content**.

## Test the changes in Insomnia

> [!WARNING] First: Friday's PUT and DELETE requests
> Did Friday's optional Step 6? Your collection still has `PUT /api/products/2` and `DELETE /api/products/3`. Today they'd change **real** Northwind products. Delete those two requests (or change their IDs to your own product's) before you send anything.

Every URL starts with `http://localhost:8080`. POST and PUT need a **JSON body**: in Insomnia, pick **Body → JSON**, which adds the header `Content-Type: application/json` ([REST Cheat Sheet](/handouts/rest-cheat-sheet)). Keys are camelCase, like your fields. **No `productId` in a POST body:** the database picks it.

**The POST body:**

```json
{
  "productName": "Test Tea",
  "categoryId": 1,
  "unitPrice": 18.50,
  "unitsInStock": 20
}
```

| # | Request | You should get |
|---|---|---|
| 1 | POST `/api/products` with the body above | **201 Created**, and the product **with** a new `productId`: **78**, or higher if you added products in Week 9. Write it down |
| 2 | Stop the app, run it again, GET `/api/products/78` | 200, Test Tea: it's in the database (the price now reads `18.5000`: the database keeps four decimal places) |
| 3 | PUT `/api/products/78`, the same body with `"productName": "Test Green Tea"` and `"unitPrice": 21.00` | 200, the changed product |
| 4 | PUT `/api/products/999` (any body) | **404** |
| 5 | DELETE `/api/products/78` | **204 No Content**, no body |
| 6 | GET `/api/products/78` | **404**: it's gone |
| 7 | DELETE `/api/products/999` | **404** |

Got a different number in request 1? Use yours everywhere 78 appears. Every POST uses a new ID, even after a delete.

> [!WARNING] Only delete products you created
> Every Northwind product is in at least one order, and MySQL won't delete a row other tables point to. `DELETE /api/products/2` is a **500**, with `foreign key constraint fails` in the console. That's the database protecting its data, not a bug in your code.

> [!TIP] On a PUT, send every field
> PUT replaces the whole product. A field you leave out of the JSON is saved as `null`.

Commit with a message like `Add POST, PUT and DELETE`, and push.

## Step 5: Search by name (after the Search demo)

1. In `ProductRepository`, a **derived query**: Spring builds the SQL from the name (see [Derived Queries](/handouts/derived-queries)).

   ```java
   List<Product> findByProductNameContainingIgnoreCase(String productName);
   ```

   `ProductName` must match your **field** `productName` (capital first letter in the method name), not the column.
2. In `ProductService`: `searchByName(String name)` returns that method's result.
3. In `ProductController`: `@GetMapping("/search")`, with a `@RequestParam String name`, returning a `List<Product>`.

## Step 6: Products in one category

1. In `ProductRepository`: `List<Product> findByCategoryId(int categoryId);`
2. In `ProductService`: `getProductsByCategory(int categoryId)`.
3. In `ProductController`: `@GetMapping("/category/{categoryId}")`, with a `@PathVariable int categoryId`.

Search uses a **query parameter** (`?name=ch`): it filters the whole list by any text. Category uses the **path** (`/api/products/category/1`): "the products of category 1" points at one category by its ID.

## Test the search in Insomnia

First send GET `/api/products/search?name=test`. Any Test products left over from debugging? DELETE them, or request 11 counts too many.

| # | Request | You should get |
|---|---|---|
| 8 | GET `/api/products/search?name=ch` | 200, **14** products: Chai, Chang, Chef Anton's... |
| 9 | GET `/api/products/search?name=CHAI` | 200, one product: Chai |
| 10 | GET `/api/products/search?name=zzz` | 200, `[]`: no matches is an empty list, not a 404 |
| 11 | GET `/api/products/category/1` | 200, **12** products (Beverages) |
| 12 | GET `/api/products/category/99` | 200, `[]` |

Look at the console after request 8: `upper(p1_0.ProductName) like upper(?)` is the SQL Spring wrote from your method name.

## Save, commit and push

1. Export your **Northwind API** collection again over `insomnia-collection.yaml` in the project (the steps are in [Part 2](/handouts/northwind-api-part-2#save-your-insomnia-collection-in-the-project)).
2. Commit with a message like `Add search and products by category`, and push.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | Fix |
|---|---|
| **415 Unsupported Media Type** on POST or PUT | The header `Content-Type: application/json` is missing: pick **Body → JSON**. |
| **500** on POST, `Column 'ProductName' cannot be null` | `@RequestBody` is missing, so the product arrived empty. On a PUT: the JSON left out `productName`. |
| POST gives **200**, not 201 | The method returns `Product`. Return `ResponseEntity.status(HttpStatus.CREATED).body(...)` (Step 2). |
| `HttpStatus` is red | Press **Alt+Enter** and pick `org.springframework.http.HttpStatus`. |
| `ResponseEntity<void>` is red | `Void`, with a capital V. |
| **400 Bad Request** on POST or PUT | The JSON: a missing comma, a trailing comma, or a missing quote. [REST Cheat Sheet](/handouts/rest-cheat-sheet). |
| **405 Method Not Allowed** | The verb doesn't match: `@PutMapping` vs PUT, `@DeleteMapping` vs DELETE. |
| A field comes back `null` after a POST | Its JSON key isn't camelCase like the field (`unitPrice`, not `UnitPrice`). A wrong `productName` key is a 500 instead: `Column 'ProductName' cannot be null`. |
| **500** on DELETE, `foreign key constraint fails` | That product is in orders. Delete only one you created. |
| **500** on PUT, `Row was already updated or deleted` | The `productExists` check is missing, or isn't first (Step 3). |
| The app doesn't start: `No property 'name' found for type 'Product'` | The derived query's name doesn't match a field: `findByProductName...`, for the field `productName`. |
| **400** on `/search` | The `?name=` part is missing, or its name doesn't match `@RequestParam String name`. If the console says `For input string: "search"`, the `@GetMapping("/search")` is missing or misspelled, so `/{id}` got the request. |
| `/category/1` gives `[]` | Check the field is `categoryId` and mapped with `@Column(name = "CategoryID")`. |

## Finished early?

- Add `findByUnitPriceLessThan(BigDecimal price)` and `GET /api/products/cheaper-than?price=10`. How many products cost less than 10?
- Sort the category list: `findByCategoryIdOrderByProductName`. What changes in the SQL?
- Give suppliers the same POST, PUT and DELETE (`DESCRIBE suppliers;`: only `CompanyName` is required). Every supplier has products, so delete only a supplier you created.

## Are you done?

- [ ] **Steps 1–4:** requests 1–7 match the table: POST gives **201**, PUT **200**, DELETE **204**, and a missing product **404**
- [ ] **Steps 5–6:** requests 8–12 match: the search `ch` gives **14** products, and category 1 gives **12**
- [ ] Your Insomnia collection is exported again into the project
- [ ] **No password** in `application.properties`
- [ ] Committed and pushed to your `northwind-api` repo
