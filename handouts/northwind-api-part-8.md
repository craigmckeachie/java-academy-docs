---
publish: true
title: "Northwind API: Part 8"
section: "Exercises & Workshops"
group: Week 11
order: 4
---

# Northwind API, Part 8: Save an Order with Its Line Items

In Part 7 you saved an order, but nobody knows **what** was ordered. Now one request saves the order **and** its products: one row in `orders`, plus one row per product in `order details`. If anything goes wrong, nothing is saved. Keep working in your **`northwind-api`** project.

**You'll practice:** using a new order's ID to save other rows, a loop of saves, and `@Transactional`.

**Watch first:** the **Saving to Two Tables** demo. Its finished code is [sakila-api-10-transaction](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-10-transaction){target="_blank"}: a new actor and their films, the same steps you'll do here. (Starting early? Steps 1 to 3 don't need the demo.)

**You need from Part 7:** `Order`, `OrderRepository`, `OrderService` and `OrderController`, with GET by ID, POST and DELETE working.

A **line item** is one line on a receipt: one product, how many, and the price.

## Step 1: Give the table its own ID

In MySQL Workbench. The name has a space, so SQL needs backticks around it (the key to the left of **1**):

```sql
SELECT * FROM northwind.`order details` WHERE OrderID = 10248;
```

Order 10248 has **3** line items: products 11, 42 and 72. But no column holds the line item's **own** ID, like `ProductID` in `products`. Northwind uses `OrderID` and `ProductID` **together** as the key, and that takes extra code in Java. So add an ID column first.

1. Run this **once** (cursor in it, **Cmd+Shift+Enter** / **Ctrl+Shift+Enter**):

   ```sql
   ALTER TABLE northwind.`order details`
     DROP PRIMARY KEY,
     ADD COLUMN OrderDetailID INT NOT NULL AUTO_INCREMENT PRIMARY KEY FIRST,
     ADD UNIQUE KEY uq_order_product (OrderID, ProductID);
   ```

   - `ADD COLUMN` adds the new ID and numbers the rows that are already there.
   - `UNIQUE KEY` keeps Northwind's rule: each product only **once** per order.
2. Run the `SELECT` again: the same 3 rows, now with an `OrderDetailID` first.

> [!NOTE] Capstone 3's tables already look like this
> Its line item table has its own `AUTO_INCREMENT` ID. The pattern is the same in its optional checkout: save the order, use its new ID, save each line item. Where the items come from is different, and that part is yours to design.

## Step 2: The entity

In `model`, create **`OrderDetail`**, for the table `order details` (`@Table(name = "order details")`, with the space and no backticks). It's an entity like `Order`:

| Column | Java field |
|---|---|
| `OrderDetailID` | `Integer orderDetailId`, the `@Id`, with `@GeneratedValue` like `orderId` in `Order` |
| `OrderID` | `Integer orderId` |
| `ProductID` | `Integer productId` |
| `UnitPrice` | `BigDecimal unitPrice` |
| `Quantity` | `Integer quantity` |

Every field needs its `@Column`. Add a no-argument constructor, then getters and setters.

Skip `Discount`: it's 0 on every row, and the database fills in 0 for you.

> [!TIP] Started before this page changed (Tuesday 12/22)?
> If you made an `OrderDetailId` class, do Step 1's `ALTER TABLE`, then delete `OrderDetailId` and the `@IdClass` line. Give `OrderDetail` the new `@Id` field, and take `@Id` off `orderId` and `productId`. In the repository, change `OrderDetailId` to `Integer`.

## Step 3: Read an order's line items

1. In `repository`, create **`OrderDetailRepository`**, which `extends JpaRepository<OrderDetail, Integer>`. Add a derived query that finds the line items by `int orderId`.
2. Give `OrderService` the new repository. A service can have more than one: add a second `private final` field, a second parameter in the **same** constructor, and a second `this... = ...;` line. The demo's [`ActorService`](https://github.com/craigmckeachie/java-academy-demos/blob/main/spring/sakila-api-10-transaction/src/main/java/com/pluralsight/sakilaapi/service/ActorService.java){target="_blank"} has two. Then add `getOrderDetails(int orderId)`.
3. In `OrderController`, add **GET** `/{id}/details`: **200** with the list, or **404** when the order doesn't exist (`orderExists` already checks that).
4. Restart and test:

   | Request | Expected |
   |---|---|
   | `GET /api/orders/10248/details` | **3** line items: products 11, 42 and 72 |
   | `GET /api/orders/1/details` | **404** |

Commit.

## Step 4: A class for the request

The new request sends the order and its items together:

```json
{
  "customerId": "ALFKI",
  "employeeId": 1,
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 2, "quantity": 1 }
  ]
}
```

No entity looks like that, so you need two plain classes to hold it. They aren't tables: **no `@Entity`**. In `model`, create:

| Class | Fields |
|---|---|
| **`OrderItem`** | `Integer productId`, `Integer quantity` |
| **`OrderRequest`** | `String customerId`, `Integer employeeId`, `List<OrderItem> items` |

Each gets a no-argument constructor, getters and setters. The field names must match the JSON.

There's **no price** in the request. The API looks it up, so nobody can send their own price.

## Step 5: Save the order, then each line item

1. In `exception`, create **`InvalidOrderException`**, which `extends RuntimeException`, with a constructor that takes a `String message` and calls `super(message);`. Your `DuplicateEmailException` from [Demo Backend: Change an Endpoint](/handouts/demo-backend-change-endpoint){target="_blank"} is the model. (No `exception` package in this project yet? Create it next to `model`.)
2. `OrderService` needs product prices: add `ProductRepository` the same way, as the third.
3. In `OrderService`, write **`addOrderWithDetails`**. It takes an `OrderRequest` and returns the saved `Order`:

   ```text
   make a new Order: the customer and employee from the request, today's date
   save it, and keep what save() returns: that one has the new ID

   for each OrderItem in the request:
       find the product by its ID
       no such product?  throw an InvalidOrderException
       make a new OrderDetail:
           the order ID    from the saved order
           the product ID  from the item
           the unit price  from the product
           the quantity    from the item
       save it

   return the saved order
   ```

   - Today's date is `LocalDate.now()`.
   - `findById` gives you an `Optional<Product>`. Check `isEmpty()` first. If there is a product, `product.get()` takes it out, so its price is `product.get().getUnitPrice()`.
4. In `OrderController`, add **POST** `/with-details`: **201** with the saved order, or **400** when the service throws `InvalidOrderException`. (`try` / `catch`, like the duplicate email in `demo-backend`.)
5. Restart, and test with the JSON from Step 4:

   | Request | Expected |
   |---|---|
   | `POST /api/orders/with-details` | **201**, with a new `orderId` (higher than 11077) |
   | `GET /api/orders/{the new id}/details` | 2 line items: product 1 at `18.0000`, quantity 2; product 2 at `19.0000`, quantity 1 |

Commit.

## Step 6: All or nothing

1. Send the POST again, but change product `2` to **`9999`**. There's no such product, so you get **400**.
2. Now look in Workbench:

   ```sql
   SELECT * FROM northwind.orders ORDER BY OrderID DESC LIMIT 3;
   SELECT * FROM northwind.`order details` WHERE OrderID > 11077;
   ```

   Look at the **highest** `OrderID`, in both results. The API said no, but the order is there anyway, with one of its two products. That's **half an order**.
3. Put **`@Transactional`** above `addOrderWithDetails` in the service. Import it from **`org.springframework.transaction.annotation`**.

   It makes every save in the method **one transaction**: all of them stay, or, if the method throws a `RuntimeException`, all of them are undone (a **rollback**). It's the same idea as `START TRANSACTION` and `ROLLBACK` in [MySQL Workbench](/handouts/mysql-workbench){target="_blank"}, but Spring does it for you.
4. Restart, and send the bad order again: still **400**. Look in Workbench again: **no new order** this time.

> [!TIP] The skipped number is normal
> Your next order's ID jumps by more than 1. The undone order used up a number, and MySQL never hands it out again.

## Step 7: Delete an order and its line items

> [!WARNING] Only delete orders you made: IDs above 11077
> Until now, the line items protected the real orders from being deleted. After this step your DELETE removes them first, so order 10248 would really be gone. Check the ID in the URL before you send.

1. `DELETE /api/orders/{the id from Step 5}` now gives a **500**: `a foreign key constraint fails`. The line items still point at the order, so they must go first.
2. In `OrderDetailRepository`, add:

   ```java
       void deleteByOrderId(int orderId);
   ```
3. In `OrderService.deleteOrder`, call it **before** `deleteById`, and put `@Transactional` on the method: a derived delete needs a transaction to run.
4. Restart, and delete **every order you made** today (the IDs above 11077).

## Check your work

| # | Request | Expected |
|---|---|---|
| 1 | `GET /api/orders/10248/details` | **3** line items |
| 2 | `GET /api/orders/1/details` | **404** |
| 3 | `POST /api/orders/with-details`, products 1 and 2 | **201** |
| 4 | `GET /api/orders/{the new id}/details` | 2 line items, with the prices from `products` |
| 5 | the same POST, with product `9999` | **400**, and no new row in `orders` |
| 6 | `DELETE /api/orders/{the new id}` | **204** |
| 7 | `GET /api/orders/{the new id}/details` | **404** |
| 8 | `GET /api/orders` | **830** orders again |

## Commit and push

Commit (for example `Save an order with its line items`) and push.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| `ALTER TABLE` gives `Duplicate column name 'OrderDetailID'` | It already ran. Go on to Step 2. |
| `Unknown column '...OrderDetailID'` | Run Step 1's `ALTER TABLE`. (Loading Northwind again removes the column: run it again.) |
| Any other `Unknown column`, or `Table ... doesn't exist` | Compare `@Column` and `@Table(name = "order details")` with `DESCRIBE`. |
| The app won't start: `Identity generation isn't supported for composite ids` | Only `orderDetailId` gets `@Id`. Take it off `orderId` and `productId`. |
| POST gives **500**: `must be manually assigned before calling 'persist()'` | Add `@GeneratedValue(strategy = GenerationType.IDENTITY)` to `orderDetailId`. |
| The app won't start: `No property ... found for type 'OrderDetail'` | The derived query must use the Java field name: `findByOrderId`. |
| A repository field is red: `might not have been initialized` | Its `this... = ...;` line is missing in the constructor. |
| POST gives **405** | `@PostMapping("/with-details")` is missing or misspelled, or the URL is. |
| POST or DELETE gives **401** or **403** | You protected your orders in the JWT exercise. Send a token (the admin's, for DELETE). |
| POST gives **500**: `Column 'OrderID' cannot be null` (or `'ProductID'`, `'UnitPrice'`, `'Quantity'`) | You never called that setter on the line item. For `Quantity`, also check that the JSON key is `quantity`. |
| POST gives **500**: `The given id must not be null` | The JSON key inside `items` must be `productId`. |
| POST gives **500**: `"...OrderRequest.getItems()" is null` | The JSON key must be `items`, like the field in `OrderRequest`. |
| POST gives **500** with product 9999, not 400 | The console says `No value present`? The service calls `product.get()` without checking `isEmpty()` first. It says `InvalidOrderException`? The controller doesn't catch it. |
| The half order is still saved after Step 6 | Is `@Transactional` on the **service** method? Does `InvalidOrderException` extend `RuntimeException`? Is the order you see an old one from before? Compare the IDs. |
| DELETE gives **500**: `No EntityManager with actual transaction available` | `deleteOrder` needs `@Transactional`. |
| DELETE gives **500**: `a foreign key constraint fails` | Delete the line items **before** the order. |

## Finished early?

In this order:

1. **The order's total:** `GET /api/orders/{id}/total` returns the sum of price × quantity. Order 10248's total is **440.0000** (the price column has four decimals). (Use `BigDecimal`: `multiply` and `add`.)
2. **Product names:** show each line item's product, not only its ID. Give `OrderDetail` a lazy `@ManyToOne` to `Product` (Part 6, Step 2), and load an order's line items in **one** query with `JOIN FETCH` and a `WHERE`. Your `Product` has a lazy `category` too: fetch it in the same query (`LEFT JOIN FETCH` again, on the product's `category`), or you'll see extra selects. The `count(*)` in the console is `orderExists`, so the request shows 2 in total.
3. **The customer's name:** a `Customer` entity (`CustomerID` is a `String`), a lazy `@ManyToOne` on `Order`, and a `LEFT JOIN FETCH` so `GET /api/orders` still runs one query.
4. **The same product twice:** send product 1 two times in one order. What happens, and why? What should happen instead?

## Are you done?

Not doing every step today? Today's checklist says how far to get.

- [ ] `order details` has its new `OrderDetailID` column, and `GET /api/orders/10248/details` gives **3** line items
- [ ] `POST /api/orders/with-details` saves the order and one line item per product
- [ ] You saw the half order in Workbench, then fixed it with `@Transactional`
- [ ] `DELETE` removes the line items first, and you deleted **only your own** orders (IDs above 11077)
- [ ] All eight requests give the expected results
- [ ] Committed and pushed to your `northwind-api` repo
