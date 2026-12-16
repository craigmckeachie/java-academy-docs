---
publish: true
title: "Northwind API: Part 7"
section: "Exercises & Workshops"
group: Week 11
order: 2
---

# Northwind API, Part 7: Orders

You built a full API for products. Now build one for **orders**, on your own, with your product code as the model. Every pattern you need is already in your project. Keep working in your **`northwind-api`** project.

**You'll practice:** everything from Week 10, from memory: an entity, a repository with derived queries, a service, a controller with seven endpoints, and status codes. It's also good practice for Assessment 3.

**No demo:** your `Product` classes are the demo. Open each one next to the new one you're writing.

**Coming next:** in Part 8, you save a new order together with its line items, one row per product.

## Step 1: Look at the table

In MySQL Workbench:

```sql
USE northwind;
DESCRIBE orders;
SELECT * FROM orders LIMIT 5;
```

Note three things:
- The IDs start at **10248**, not 1.
- `CustomerID` is **text**, like `VINET` or `ALFKI`, not a number.
- The three dates are `datetime` columns.

## Step 2: The Order entity

In `model`, create **`Order`** with `@Table(name = "orders")`. Map **all 14 columns**, each with `@Column(name = "...")`:

| Column | Java type |
|---|---|
| `OrderID` (the `@Id`, generated like `ProductID`) | `Integer` |
| `CustomerID` | `String` |
| `EmployeeID`, `ShipVia` | `Integer` |
| `OrderDate`, `RequiredDate`, `ShippedDate` | `LocalDate` (only the date part; the times are all midnight) |
| `Freight` | `BigDecimal` (it's money) |
| `ShipName`, `ShipAddress`, `ShipCity`, `ShipRegion`, `ShipPostalCode`, `ShipCountry` | `String` |

Name the fields in camelCase (`orderId`, `shipPostalCode`). Add a no-argument constructor, getters and setters (**Cmd+N** / **Alt+Insert**).

## Step 3: The repository

Create **`OrderRepository`**, like `ProductRepository`, with two derived queries:

- the orders for one customer (a `String customerId`)
- the orders for one employee (an `int employeeId`)

## Step 4: The service

Create **`OrderService`**, with the repository through the constructor, like `ProductService`. Eight methods: get all, get one by ID, add, update, delete, by customer, by employee, and `orderExists(int id)`, which the controller needs for PUT and DELETE.

## Step 5: The controller

Create **`OrderController`** with `@RequestMapping("/api/orders")`:

| Method | Path | Returns |
|---|---|---|
| GET | `/api/orders` | all orders |
| GET | `/api/orders/{id}` | one order (200), or **404** |
| GET | `/api/orders/customer/{customerId}` | that customer's orders |
| GET | `/api/orders/employee/{employeeId}` | that employee's orders |
| POST | `/api/orders` | the saved order, **201** |
| PUT | `/api/orders/{id}` | the updated order (200), or **404** |
| DELETE | `/api/orders/{id}` | **204**, or **404** |

## Step 6: Test it

Make an Insomnia folder **orders**. Restart, then:

| # | Request | Expected |
|---|---|---|
| 1 | `GET /api/orders` | **830** orders |
| 2 | `GET /api/orders/10248` | `"customerId": "VINET"`, `"orderDate": "1996-07-04"`, `"freight": 32.3800`, `"shipCity": "Reims"` |
| 3 | `GET /api/orders/1` | **404** (there's no order 1) |
| 4 | `GET /api/orders/customer/ALFKI` | **6** orders |
| 5 | `GET /api/orders/employee/1` | **123** orders |
| 6 | `POST /api/orders` with the body below | **201**, with a new `orderId` (11078 or higher) |
| 7 | `PUT /api/orders/{the new id}`: the same body, with `"freight": 12.00` | **200**, freight 12.00 |
| 8 | `DELETE /api/orders/{the new id}` | **204**. Then `GET` it: **404** |

The POST body:

```json
{
  "customerId": "ALFKI",
  "employeeId": 1,
  "orderDate": "2026-12-21",
  "shipVia": 1,
  "freight": 10.50,
  "shipName": "Test Order",
  "shipCity": "Berlin",
  "shipCountry": "Germany"
}
```

**Only change and delete the order you created.** The 830 real orders stay.

## Commit and push

Commit after each step that works (for example `Add the Order entity`, `Add order endpoints`) and push.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| `GET /api/orders` gives **500**: `Unknown column` in the console | A `@Column(name = "...")` doesn't match the table. Compare with `DESCRIBE orders;`. |
| The dates come back as `"1996-07-04T00:00:00"` | That field is `LocalDateTime`. Use `LocalDate`. |
| `GET /api/orders/customer/ALFKI` gives **400** | The method's parameter is an `int`. `ALFKI` is text: use `String customerId`. |
| `/customer/...` or `/employee/...` gives `[]` | Is it a real ID? Customer IDs are 5 letters (`ALFKI`), employee IDs 1 to 9. Does the service method call the repository, or does it return an empty list IntelliJ generated? |
| POST gives **500**: `a foreign key constraint fails` | `customerId`, `employeeId` and `shipVia` must be real ones: use the body above (`ALFKI`, employee 1, shipper 1). |
| POST gives **400** | The JSON doesn't fit the fields, or the body is empty. A date must look like `"2026-12-21"`. |
| POST gives **415** | The body type in Insomnia must be **JSON**. |
| POST gives **500**: `Identifier of entity '...Order' must be manually assigned before calling 'persist()'` | Add `@GeneratedValue(strategy = GenerationType.IDENTITY)` to `orderId`, like `productId`. |
| `GET /api/orders` gives **500**: `You have an error in your SQL syntax` | Is `@Table(name = "orders")` there? Without it, the SQL says `from Order`, and `ORDER` is a SQL keyword. |
| `No property 'customerID' found for type 'Order'; Did you mean 'customerId'` | The derived query must use the Java field name, `customerId`, not the column name. |

## Finished early?

- **Unshipped orders:** `GET /api/orders/unshipped` returns the orders with no `ShippedDate` (21 of them). Spring has a keyword for "is null": look it up on the [Derived Queries](/handouts/derived-queries){target="_blank"} page.
- **Orders by country:** `GET /api/orders/search?country=France`, with `@RequestParam`.
- **A repository test** for `findByCustomerId`, like Part 5's: three orders, two for `ALFKI`.

## Are you done?

- [ ] The `Order` entity has all **14** columns
- [ ] `OrderRepository`, `OrderService`, and `OrderController` with all **seven** endpoints
- [ ] All eight requests give the expected results
- [ ] You deleted only the order you created
- [ ] Committed and pushed to your `northwind-api` repo
