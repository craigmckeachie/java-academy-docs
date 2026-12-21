---
publish: true
title: "Northwind API: Part 6"
section: "Exercises & Workshops"
group: Week 11
order: 1
---

# Northwind API, Part 6: Products With Their Category

Your products come back with `"categoryId": 1`. Nobody knows what category 1 is. Today each product brings its whole category along, `"categoryName": "Beverages"` included, in **one** database query. Keep working in your **`northwind-api`** project.

**You'll practice:** a second entity, a lazy `@ManyToOne`, counting the SQL statements in the console, the N+1 problem, and a `@Query` with `LEFT JOIN FETCH`.

**Watch first:** the **Lazy Loading and the Fetch Join** demo. Its finished code is [sakila-api-8-fetch-join](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-8-fetch-join){target="_blank"}. Thursday's **@ManyToOne** demo is the step before it.

**Did Part 5's "Finished early?" Product → Category?** Then you already have a `Category` and the `@ManyToOne`. Check them against Steps 1 and 2 (you'll add `Description` and `fetch = FetchType.LAZY`), then go on from Step 3. Skip Step 6 if your test is already green with categories 1 and 2.

## Step 1: A Category entity

1. In MySQL Workbench, look at the table: `DESCRIBE northwind.categories;`
2. In your **`model`** package, create **`Category`**, mapped like `Product`: `@Entity`, `@Table(name = "categories")`, and an `@Column` on each field. One difference: **no `@GeneratedValue`** on `categoryId`. We never add categories, and the test in Step 6 sets the IDs itself.
3. Map three columns:

   | Column | Java field |
   |---|---|
   | `CategoryID` (the `@Id`) | `Integer categoryId` |
   | `CategoryName` | `String categoryName` |
   | `Description` | `String description` |

   Skip `Picture`: it's an image, and it doesn't belong in our JSON.
4. Add a no-argument constructor, then getters and setters (**Cmd+N** / **Alt+Insert**).

Run the app: it should still start, and `GET /api/products` should still work.

## Step 2: Product gets its category

In `Product`, **keep** `categoryId` (your POST and `findByCategoryId` use it), and add the category object next to it:

```java
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "CategoryID", insertable = false, updatable = false)
    private Category category;
```

Add its getter and setter. What each part means:

| Part | Means |
|---|---|
| `@ManyToOne` | many products, one category ("me to them", from the @ManyToOne demo) |
| `fetch = FetchType.LAZY` | load the category only when something calls `getCategory()`. Without it, `@ManyToOne` loads it **right away** (eager) |
| `@JoinColumn(name = "CategoryID")` | the column in `products` that holds the category's ID |
| `insertable = false, updatable = false` | `categoryId` already writes that column. Two fields can't both write it, so this one only reads |

## Step 3: Count the queries

1. Run the app. Clear the console (the trash can icon in the **Run** window).
2. Send **GET** `/api/products` in Insomnia.
3. Click in the console and press **Cmd+F** (Mac) / **Ctrl+F** (Windows). Search for `Hibernate: select`. How many?

You should see **9**: one for the 77 products, then one for each of the 8 categories. That's the **N+1 problem**. Lazy didn't help: to write the JSON, Spring calls `getCategory()` on every product.

Look at the JSON too: each category has an extra `"hibernateLazyInitializer": {}`. Step 5 removes it.

**Why keep `LAZY`, then?** Eager loads the category every time, even when a request doesn't need it, and you can't turn that off for one query. Lazy loads nothing extra, and the fetch join (next step) loads the categories exactly when you want them.

## Step 4: One query with a fetch join

1. In `ProductRepository`, add:

   ```java
       @Query("SELECT p FROM Product p LEFT JOIN FETCH p.category")
       List<Product> findAllWithCategory();
   ```

   This is **[JPQL](/handouts/jpql){target="_blank"}**: it names the class (`Product`) and the field (`p.category`), not the table and column. `FETCH` fills in each product's category from the same query.
2. In `ProductService`, make `getAllProducts()` call `findAllWithCategory()` instead of `findAll()`.
3. Restart, clear the console, send **GET** `/api/products`, and count again: **1** select, with `left join categories` in it.

## Step 5: Clean up the JSON

Send **GET** `/api/products/1`. Its category still has `"hibernateLazyInitializer": {}`: `findById` doesn't use your fetch join, so the category is a lazy placeholder from Hibernate.

Above `@Entity` in `Category`, add:

```java
@JsonIgnoreProperties("hibernateLazyInitializer")
```

Restart and send it again: clean.

> [!TIP] The rule: put it on the class the lazy field points to
> When a `@ManyToOne` is **lazy**, add this line to the class it **points to**. `Product` points to `Category`, so it goes above the `Category` class, not above the `Product` class.
>
> Above the `category` **field** in `Product` works too, but only for that one field. On the class, you write it once, and every field that points to a `Category` is covered.
>
> Add it **every time**, even if the JSON looks clean now. `GET /api/products` is already clean because of the fetch join, but `GET /api/products/1` wasn't.
>
> It only **hides the field**: it doesn't remove any queries. The fetch join (Step 4) does that.

## Step 6: Fix your Part 5 test (only if you did Part 5)

**Skipped Part 5?** It was optional. You have no `ProductRepositoryTest`, so skip this step.

Run `ProductRepositoryTest`. It fails now, with `Referential integrity constraint violation`.

**Why:** in the empty test database, Spring made a `categories` table, and `products.CategoryID` must point at a row in it. Your test saves products in categories 1 and 2, but those categories don't exist.

**Fix it:**

1. In `repository`, create a **`CategoryRepository`**: an interface that `extends JpaRepository<Category, Integer>`, like `ProductRepository`.
2. In the test, `@Autowired` a `CategoryRepository` next to the product one.
3. At the start of **arrange**, make and `save` two categories: ID `1` ("Beverages") and ID `2` ("Condiments"). Use `setCategoryId(1)`: the ID isn't generated, so you set it yourself.
4. Run it: green again.

## Check your work

Restart first, then:

| Request | Expected |
|---|---|
| `GET /api/products` | 77 products, each with a `category` object (Chai: `"categoryName": "Beverages"`). **1** select in the console |
| `GET /api/products/1` | Chai, with `"category": {"categoryId": 1, "categoryName": "Beverages", "description": "Soft drinks, coffees, teas, beers, and ales"}`, no `hibernateLazyInitializer` |
| `GET /api/products/category/2` | 12 products, each with Condiments as its category |
| `ProductRepositoryTest` (if you did Part 5) | green |

A **POST** still works, and its response shows `"category": null`: the new product was saved with `categoryId`, and nobody loaded its category. `GET` it by its ID to see the category filled in.

## Commit and push

Commit (for example `Load each product's category in one query`) and push.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| The app won't start: `Column 'CategoryID' is duplicated in mapping for entity '...Product'` | `insertable = false, updatable = false` is missing from `@JoinColumn`. |
| The app won't start: `Could not resolve root entity 'Products'` | JPQL uses the **class** name, `Product`, not the table name. |
| Still 9 selects after Step 4 | Is `getAllProducts()` calling `findAllWithCategory()`? Did you restart? |
| `ProductRepositoryTest` still fails with `Referential integrity constraint violation` | The categories must be saved **before** the products, with IDs 1 and 2. |
| `ProductRepositoryTest` fails with `Row was already updated or deleted by another transaction` (for `Category with id '1'`) | `Category` has a `@GeneratedValue`. Remove it: the test sets the IDs itself. |
| `ProductRepositoryTest` fails with `Identifier of entity '...Category' must be manually assigned before calling 'persist()'` | Call `setCategoryId(...)` on each category before saving it. |
| `FetchType`, `@Query` or `@JsonIgnoreProperties` is red | **Option+Return** / **Alt+Enter** to import. `FetchType` is from `jakarta.persistence`, `Query` from `org.springframework.data.jpa.repository`, `JsonIgnoreProperties` from `com.fasterxml.jackson.annotation`. |

## Finished early?

- **The other lists:** `GET /api/products/category/1` and the search still use derived queries. Count their selects. Can you write a second `@Query`, with `JOIN FETCH` and a `WHERE`, that makes the category list one query? (Hint: `WHERE p.categoryId = :categoryId`, and the method takes an `int categoryId`.)
- **Supplier:** give `Product` its `Supplier` the same way (`SupplierID`), and add it to the fetch join.

## Are you done?

- [ ] There's a `Category` entity, and `Product` has a **lazy** `@ManyToOne` to it
- [ ] You counted **9** selects for `GET /api/products` before the fetch join, and **1** after
- [ ] `GET /api/products/1` shows Chai's category, with no `hibernateLazyInitializer`
- [ ] Every row in **Check your work** matches
- [ ] If you did Part 5: `ProductRepositoryTest` is green again
- [ ] Committed and pushed to your `northwind-api` repo
