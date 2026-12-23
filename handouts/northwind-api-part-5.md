---
publish: true
title: "Northwind API: Part 5"
section: "Exercises & Workshops"
group: Week 10
order: 10
---

# Northwind API, Part 5: One Repository Test

So far you've checked your API by hand, in Insomnia. Here you write a **test**: code that checks your `findByCategoryId` for you, in a second, every time you run it. Keep working in your **`northwind-api`** project.

> [!NOTE] This part is optional
> Nothing later depends on it. Do it if you watched the demo, or if you want to try writing a test of your own.

**You'll practice:** test dependencies, a test class, `@DataJpaTest` on an empty in-memory database, arrange / act / assert, and reading a failing test.

**Watch first:** the **One Repository Test** demo. Its finished code is [sakila-api-6-repository-test](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-6-repository-test){target="_blank"}.

**Read:** Workbook 8a p. 118 (testing the data layer). Skip p. 119's exercise: it's for the workbook's own project. The workbook's project is on an older Spring Boot, so its imports differ from yours: use the ones on this page.

## Step 1: Two test dependencies

In `pom.xml`, under the `spring-boot-starter-webmvc-test` dependency, add:

```xml
		<!-- for @DataJpaTest -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa-test</artifactId>
			<scope>test</scope>
		</dependency>
		<!-- an in-memory database, only for tests -->
		<dependency>
			<groupId>com.h2database</groupId>
			<artifactId>h2</artifactId>
			<scope>test</scope>
		</dependency>
```

Then click **Load Maven Changes** (the small "m" with arrows, top right of the editor). The first time, Maven downloads them.

`<scope>test</scope>` means "only for tests": your app still uses MySQL. **H2** is a database that lives in memory, starts empty, and disappears when the test ends, so your test can't touch the real Northwind data.

> [!NOTE] H2 isn't MySQL
> The two differ in small ways, so many teams test against a real, throwaway MySQL instead, often with a tool called **Testcontainers**. For simple queries like this one, H2 is fine, and Capstone 3's starter uses it too.

## Step 2: The test class

Let IntelliJ make it, the same way as in [Unit Testing](/handouts/unit-testing#_4-create-a-test-class-in-intellij):

1. Open **`ProductRepository`**, and click on its name.
2. Right-click → **Generate…** → **Test…** (or press **Cmd+Shift+T** / **Ctrl+Shift+T** and choose **Create New Test…**).
3. Leave the class name (`ProductRepositoryTest`) and the package as they are, and leave every method unticked → **OK**. IntelliJ makes the class in **`src/test/java`**, in a `repository` package that matches.
4. Keep IntelliJ's `package` line, and replace the rest with:

```java
import com.pluralsight.northwindapi.model.Product;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

@DataJpaTest(properties = "spring.jpa.hibernate.ddl-auto=create-drop")
class ProductRepositoryTest {

    @Autowired
    private ProductRepository productRepository;

    @Test
    void findByCategoryId_should_findOnlyThatCategory() {
        // arrange

        // act

        // assert
    }
}
```

The `properties` part matters: your app says `ddl-auto=none` because Northwind's tables already exist. The empty test database has no tables, so for tests, Spring makes them from your entities.

## Step 3: Arrange, act, assert

Fill in the three parts, like the demo:

- **Arrange:** make and `save` three products: **two** with category `1` and **one** with category `2`. Each needs a name (`setProductName`) and a category (`setCategoryId`). Use made-up names like "Test Tea".
- **Act:** call `productRepository.findByCategoryId(1)` and keep the result in a `List<Product>`.
- **Assert:** `assertEquals(2, results.size());` (what you expect first, then what you got).

## Step 4: Run it, break it, fix it

1. Click the green ▶ next to `class ProductRepositoryTest` → **Run 'ProductRepositoryTest'**. Run **only this class** (see Stuck? for why).
2. Green? Look at the console: `create table products`, your three `insert`s, and the `select ... where p1_0.CategoryID=?`.
3. **Break it on purpose:** change the expected `2` to `3` and run again. Red, with `expected: <3> but was: <2>`. That's what a failing test looks like.
4. Change it back to `2`. Green again.

## Commit and push

Commit (for example `Add ProductRepository test`) and push.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| `DataJpaTest` is red | Did you click **Load Maven Changes** after editing `pom.xml`? Is the import `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest`? (The workbook's older import doesn't exist in your version.) |
| `Table "PRODUCTS" not found (this database is empty)` | The `properties = "spring.jpa.hibernate.ddl-auto=create-drop"` part is missing from `@DataJpaTest`. |
| `NorthwindApiApplicationTests` fails with `Unable to determine Dialect without JDBC metadata` as the last line (scroll up: `Access denied for user 'root'@'localhost' (using password: YES)`) | You ran **all** the tests. That one is Spring's, and it connects to the real MySQL, but a test run has no `DB_PASSWORD`. Run only your class (its own ▶). |
| `expected: <2> but was: <0>` | Your products weren't saved (did you call `save`?), or they don't have category `1`. |
| `expected: <2> but was: <3>` | All three products have category `1`. One should be `2`. |
| `No tests were found` | Is there an `@Test` on the method? Is the import `org.junit.jupiter.api.Test`? |

## Finished early?

- **A second test** for `findByProductNameContainingIgnoreCase`: save "Test Tea" and "Coffee", search for `"TEA"`. What should come back, and why does the case not matter?
- **Product → Category, with `@ManyToOne`** (a head start on Monday's Part 6, which finishes it). Give `Product` a `Category` object, like `City` got a `Country`:
  - Make a `Category` entity for the `categories` table (`CategoryID`, `CategoryName`), with `@Column` on each field like `Product`.
  - In `Product`, keep `categoryId` (your POST and `findByCategoryId` use it), and add the object next to it:

    ```java
    @ManyToOne
    @JoinColumn(name = "CategoryID", insertable = false, updatable = false)
    private Category category;
    ```

    `insertable = false, updatable = false` because `categoryId` already writes that column: two fields can't both write it.
  - A POST shows `"category": null`: only a GET loads it. `GET /api/products/1` now shows Chai with `"category": { ... "categoryName": "Beverages" }` inside.
  - Run your test again. It fails now, with `Referential integrity constraint violation`. Why? (Hint: in the empty test database, is there a category 1?) Fix the test so it passes again.
  - Then count the `select` lines in the console for `GET /api/products`. More than one? Search for "N+1 problem".

## Are you done?

- [ ] The two test dependencies are in `pom.xml`
- [ ] `ProductRepositoryTest` saves three products, two of them in category 1
- [ ] You saw it go **red** (`expected: <3> but was: <2>`), and it's **green** again
- [ ] Committed and pushed to your `northwind-api` repo
