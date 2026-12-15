---
publish: true
title: "Northwind API: Part 2"
section: "Exercises & Workshops"
group: Week 10
order: 4
---

# Northwind API, Part 2: Products from the Database

Friday your products lived in a list, and a restart wiped anything you added. Today the same URLs read the **Northwind `products` table**: all 77 products, and they're still there after a restart. Keep working in your **`northwind-api`** project.

**You'll practice:** adding Spring Data JPA, `application.properties` with `${DB_PASSWORD}`, `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, a `JpaRepository`, (after lunch) a **404** with `ResponseEntity`, and then a second entity, **suppliers**, on your own. Every annotation is explained in [Spring Annotations by Layer](/handouts/spring-annotations).

**Watch first:** this morning's three demos: **Database**, **Naming Trap** and **Northwind Shippers**. The finished demo code is [sakila-api-2-database](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-2-database){target="_blank"} and [northwind-shippers](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/northwind-shippers){target="_blank"}. Your `Product` looks just like `Shipper`.

## Step 1: Look at the table

In MySQL Workbench:

```sql
DESCRIBE northwind.products;
```

Write down the exact names of these five columns: `ProductID`, `ProductName`, `CategoryID`, `UnitPrice`, `UnitsInStock`. Capital letters and all: you'll type them in Step 4.

## Step 2: Add two dependencies

In `pom.xml`, paste these under the `spring-boot-starter-webmvc` dependency (inside `<dependencies>`):

```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>
		<dependency>
			<groupId>com.mysql</groupId>
			<artifactId>mysql-connector-j</artifactId>
			<scope>runtime</scope>
		</dependency>
```

Then click the **Maven reload icon** (top right of the pom) and wait for it to finish.

## Step 3: Connect to Northwind

Replace `src/main/resources/application.properties` with:

```properties
spring.application.name=northwind-api

spring.datasource.url=jdbc:mysql://localhost:3306/northwind
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
```

- `${DB_PASSWORD}` reads the password from an environment variable. Add **`DB_PASSWORD`** to the run configuration: **Run → Edit Configurations… → NorthwindApiApplication → Environment variables** ([Database Passwords](/handouts/database-passwords)). **Never** type the password into this file: it gets pushed to GitHub.
- `ddl-auto=none`: never create or change tables. `show-sql=true`: print the SQL Spring runs, in the console.
- The last line makes Spring use your `@Column` names **exactly as written**. Without it, Spring turns `ProductName` into `product_name`, and Northwind has no such column.

## Step 4: `Product` becomes an entity

In `model/Product.java`:

1. Above the class: `@Entity` and `@Table(name = "products")`.
2. Above `productId`: `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)`, and `@Column(name = "ProductID")`.
3. `@Column(name = "...")` above **every** other field, with the exact column name.
4. Add two fields, with getters and setters (**Generate**, Alt+Insert / Cmd+N): `Integer categoryId` (column `CategoryID`) and `Integer unitsInStock` (column `UnitsInStock`).
5. Keep the empty constructor. Spring needs it. The constructor with arguments was for Friday's list; you can delete it.

When you're done, the top of the class looks like this:

```java
@Entity
@Table(name = "products")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ProductID")
    private Integer productId;

    @Column(name = "ProductName")
    private String productName;
```

The annotations come from `jakarta.persistence`: IntelliJ adds the imports with **Alt+Enter** (Mac: **Option+Return**).

## Step 5: A repository

New package **`repository`** (next to `model` and `controller`), new **interface** `ProductRepository`:

```java
public interface ProductRepository extends JpaRepository<Product, Integer> {
}
```

That's the whole file. Spring writes the class for you, with `findAll()` and `findById()` already in it.

## Step 6: The controller reads the database

In `ProductController`:

1. **Delete** the list, the constructor that fills it, and the POST method. (The POST comes back Tuesday, saving to the database.)
2. Add a field `private final ProductRepository productRepository;` and a constructor that takes a `ProductRepository` and stores it. Spring hands it over: you never write `new`.
3. `getAllProducts()` returns `productRepository.findAll()`.
4. `getProductById()`:
   - **Before the 1:00 demo:** return `productRepository.findById(id).orElse(null);` (an empty 200 when it's not found, like Friday).
   - **After the 1:00 demo:** return a `ResponseEntity<Product>`: `ResponseEntity.ok(...)` with the product, or `ResponseEntity.notFound().build()` for a **404**. Use `isPresent()` and `get()`, as in [sakila-api-2b-not-found](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-2b-not-found/src/main/java/com/pluralsight/sakilaapi/controller/ActorController.java){target="_blank"}.

## Test it in Insomnia

Use your **Northwind API** collection from Friday. Every URL starts with `http://localhost:8080`.

| # | Request | You should get |
|---|---|---|
| 1 | GET `/api/products` | 200, **77** products (not 4) |
| 2 | GET `/api/products/2` | 200, Chang, `"unitPrice": 19.0000`, `"categoryId": 1` |
| 3 | GET `/api/products/999` | **404** (after Step 6's 404); an empty 200 before it |
| 4 | Stop the app, run it again, then request 1 | Still 77: the products live in the database now |

Also look at the **console** after request 1: the SQL Spring wrote, starting `select p1_0.ProductID, p1_0.ProductName, ...`.

## Save your Insomnia collection in the project

Your Insomnia requests are part of the project too: anyone who clones it (your instructor, a teammate, you on another computer) can import them and test the API right away. The Capstone 3 starter comes with a collection just like this.

1. In Insomnia's sidebar, hover over your **Northwind API** collection and click its **⋯** menu → **Export**.
2. In **Export requests**, keep every request checked. Uncheck **Include cookies**. Click **Export**.
3. **Select Export Type:** keep **Insomnia v5**, and click **Done**.
4. In the save window:
   - **Save As:** `insomnia-collection.yaml` (replace the dated name Insomnia suggests)
   - **Where:** your **`northwind-api`** project folder (Mac: click the arrow next to the file name to show all your folders)
5. In IntelliJ, `insomnia-collection.yaml` shows up next to `pom.xml`. If IntelliJ asks whether to add it to Git, click **Add**.

Changed your requests later? Export again over the same file, and commit.

## Commit and push

Commit with a message like `Read products from the database`, and push. Check that `insomnia-collection.yaml` is in the commit. It's the same `northwind-api` repo, so the link on the class GitHub sheet doesn't change.

**You're done when** all four checks match, request 3 is a 404, and it's pushed with your Insomnia collection and **no password** in `application.properties`.

## Stuck?

| What you see | Fix |
|---|---|
| `jakarta.persistence` or `JpaRepository` is red | Maven wasn't reloaded after Step 2: click the Maven icon in the pom. |
| `Access denied for user 'root'@'localhost' (using password: YES)` | `DB_PASSWORD` isn't in **this** project's run configuration (Step 3), or its value is wrong. When it's missing, Spring sends the text `${DB_PASSWORD}` as the password, so the message is the same either way. The last line of the red text says `Unable to determine Dialect without JDBC metadata`: scroll up to the first `ERROR` line to see `Access denied`. |
| `Failed to configure a DataSource` and `Failed to determine a suitable driver class` | Spring can't read `spring.datasource.url`. Check it letter by letter: `jdbc:mysql://localhost:3306/northwind`, with a **colon** after `jdbc`, not `jdbc://`. Also check the key's spelling and that the line is in `src/main/resources/application.properties`. |
| `Unknown database 'northwind'` | The URL's database name, or Northwind isn't installed: check Workbench. |
| A **500**, and `Unknown column` in the console | Read the SQL just above the error: it shows the name Spring used. Then check that `@Column` name against `DESCRIBE products;`, and that the `physical-strategy` line is in `application.properties`. |
| `Table 'northwind.product' doesn't exist` | `@Table(name = "products")`, with the **s**. |
| **Port 8080 was already in use** | Another app is still running (the shippers demo, the Interview API). Stop it. |
| A field comes back `null` for every product | That field has no `@Column`, or its column name is misspelled. |

## Step 7: Suppliers, on your own

You've done it once with help. Now do the whole pattern again, alone, for a second table: **`/api/suppliers`**, read-only. No new annotations, just the same steps in a new set of files.

1. **Look at the table:** `DESCRIBE northwind.suppliers;`. It has 12 columns.
2. **Pick six:** `SupplierID`, `CompanyName`, `ContactName`, `City`, `Country`, `Phone`. An entity doesn't need every column (Demo 1 left out `last_update`), so skip the rest.
3. **`model/Supplier.java`:** an `@Entity` for the `suppliers` table, with `@Column` on **every** field, the exact names from `DESCRIBE`. An empty constructor, getters and setters (**Generate**).
4. **`repository/SupplierRepository.java`:** like `ProductRepository`.
5. **`controller/SupplierController.java`:** at `/api/suppliers`, with GET all and GET by id, and the **404** when it's not there.

No new dependencies, and nothing changes in `application.properties`: one app, one database, as many tables as you like.

**Test it:** add these to your Insomnia collection, then export it again over the same `insomnia-collection.yaml`.

| # | Request | You should get |
|---|---|---|
| 5 | GET `/api/suppliers` | 200, **29** suppliers |
| 6 | GET `/api/suppliers/2` | 200, `"companyName": "New Orleans Cajun Delights"`, `"city": "New Orleans"` |
| 7 | GET `/api/suppliers/999` | **404** |
| 8 | GET `/api/products` | still 77: the products didn't break |

Commit with a message like `Add suppliers`, and push.

> [!TIP] Stuck?
> Open your `Product` files next to the new ones: every line should have a match. The [Stuck? table](#stuck) works for suppliers too: just read `products` as `suppliers`.

## Finished early?

- Add `GET /api/products/count` that returns `productRepository.count()`. What type does `count()` return?
- Map more supplier columns: `ContactTitle`, `Address`, `PostalCode`. Watch the JSON grow.
- Map **employees** read-only (`DESCRIBE employees;` first): pick five columns, and give it the same GET all, GET by id and 404.
