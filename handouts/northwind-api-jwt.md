---
publish: true
title: "Northwind API: JWT"
section: "Exercises & Workshops"
group: Week 11
order: 3
---

# Northwind API: Log In with a Token (JWT)

Right now, anyone who can reach your API can delete a product. In this exercise, everyone can still **read** products, but only an **admin** can add, change or delete one. Keep working in your **`northwind-api`** project.

**You'll practice:** logging in, reading a token, sending it with a request, `@PreAuthorize`, and telling a 401 from a 403. Capstone 3 uses all of it.

**Watch first:** the **Logging In with a Token** demo. Its finished code is [sakila-api-9-jwt](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-9-jwt){target="_blank"}. Keep the [Logging In (JWT)](/handouts/jwt){target="_blank"} page open: it has the pictures and the words.

**You don't write the security classes.** Six of them are provided, like in Capstone 3. Your job is to plug them in and use them.

## Step 1: Add the dependencies

1. Commit your work first, so you can always go back.
2. In `pom.xml`, paste these inside `<dependencies>`, under the `mysql-connector-j` dependency:

   ```xml
   <!-- security: log in, tokens and @PreAuthorize -->
   <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-security</artifactId>
   </dependency>
   <!-- makes and checks the tokens (JWT) -->
   <dependency>
       <groupId>io.jsonwebtoken</groupId>
       <artifactId>jjwt-api</artifactId>
       <version>0.12.6</version>
   </dependency>
   <dependency>
       <groupId>io.jsonwebtoken</groupId>
       <artifactId>jjwt-impl</artifactId>
       <version>0.12.6</version>
       <scope>runtime</scope>
   </dependency>
   <dependency>
       <groupId>io.jsonwebtoken</groupId>
       <artifactId>jjwt-jackson</artifactId>
       <version>0.12.6</version>
       <scope>runtime</scope>
   </dependency>
   ```
3. Wait for the progress bar at the bottom: IntelliJ usually loads them by itself. Nothing happening, or the new lines are red? Click **Reload All Maven Projects** in the Maven panel.

**Don't test yet.** With only the security dependency, Spring locks **every** URL. Step 2 opens them again.

## Step 2: Add the security package

1. Download <a href="/java-academy-docs/downloads/northwind-security.zip" download>northwind-security.zip</a> and unzip it (Mac: double-click it; Windows: right-click → **Extract All**). Inside is a folder named **`security`**, with six Java files.
2. Copy the **`security`** folder (in Finder or File Explorer).
3. In IntelliJ, click the package that holds your `controller` and `model` packages (`com.pluralsight.northwindapi`), paste, and click **OK**.
4. Check: `security` sits **next to** `controller`, `model`, `repository` and `service`, not inside one of them.

What each class does (you don't need to understand every line):

| Class | What it does |
|---|---|
| `LoginController` | `POST /login`: checks the username and password, and answers with a token |
| `LoginRequest`, `LoginResponse` | the JSON that goes in and comes out of the login |
| `JwtUtil` | makes a token, and reads one |
| `JwtFilter` | runs before every controller: reads the token and tells Spring who is asking |
| `SecurityConfig` | Spring Security's settings |

5. Run the app. It should start as before. The console now shows a line that starts with `Using generated security password`: **ignore it**, we don't use that password.
6. Send **GET** `/api/products`. Still **200**, still 77 products: nothing is protected yet.

## Step 3: Log in

`LoginController` has two practice users:

| Username | Password | Role |
|---|---|---|
| `user` | `password` | `ROLE_USER` |
| `admin` | `password` | `ROLE_ADMIN` |

1. In Insomnia, make a folder **login** with two requests, both **POST** `http://localhost:8080/login`. Name them **Log in as user** and **Log in as admin**. The admin's JSON body:

   ```json
   {
     "username": "admin",
     "password": "password"
   }
   ```
2. For **Log in as user**, change `admin` to `user`. The password is the same. Then send both. Each answers **200** with a `"token"`.
3. Change the admin's password to `wrong` and send it: **401**. Change it back.

## Step 4: Look inside a token

1. Copy the **admin** token: the long text between the quotes, without the quotes.
2. Go to [jwt.io](https://jwt.io){target="_blank"} and paste it into the **Encoded Token** box, in place of the sample. (Close the cookie banner if it covers the page.)
3. Find `sub`, `role` and `exp` in the decoded payload. The page also says **Invalid Signature**. That's normal: jwt.io doesn't have our API's secret key, so it can read the token but can't check it.
4. Do the same with the **user** token. What's different?

Only paste practice tokens there: a real token is like a password.

## Step 5: Protect your products

1. In `ProductController`, add this line to the methods for **POST**, **PUT** and **DELETE**, directly under each mapping annotation:

   ```java
       @PreAuthorize("hasRole('ROLE_ADMIN')")
   ```

   Import it from `org.springframework.security.access.prepost`.
2. Leave the GET methods alone: everyone may read.
3. Restart.

## Step 6: Test it

To send a token: open the request's **Auth** tab, choose **Bearer Token**, and paste the token into **Token**. "No token" means the Auth tab has no token in it (**None**).

You'll switch tokens a few times: keep both in a note, labeled **user** and **admin**. Or let Insomnia [save them for you](/handouts/insomnia#save-the-token-when-you-log-in){target="_blank"}.

| # | Request | Token | Expected |
|---|---|---|---|
| 1 | `GET /api/products` | none | **200**, 77 products |
| 2 | `POST /api/products` with the body below | none | **401** |
| 3 | the same POST | user | **403** |
| 4 | the same POST | admin | **201**, with a new `productId` |
| 5 | `PUT /api/products/{the new id}`: the same body, with `"unitPrice": 6.00` | admin | **200** |
| 6 | `DELETE /api/products/{the new id}` | user | **403** |
| 7 | the same DELETE | admin | **204** |

The POST body:

```json
{
  "productName": "Test Tea",
  "categoryId": 1,
  "unitPrice": 5.00,
  "unitsInStock": 10
}
```

**Only change and delete the product you created.**

**Say it out loud,** or in the chat: why did request 2 give 401, and request 3 give 403? If you can't answer yet, read [401 or 403?](/handouts/jwt#_401-or-403){target="_blank"}.

Your product requests from Part 4 need the admin token from now on, too.

## Commit and push

Commit (for example `Let only admins change products`) and push.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| **Every** request gives **401**, even `GET /api/products` | The security dependency is there, but `SecurityConfig` isn't found. Is the `security` package **inside** `com.pluralsight.northwindapi`? |
| `package org.springframework.security... does not exist`, or a red import in the `security` classes | The dependencies aren't loaded. **Reload All Maven Projects** in the Maven panel. |
| The `package` line is red in the `security` classes | Is the folder in the right place, next to `controller`? If not, delete it and paste it again on the `com.pluralsight.northwindapi` package. Does your project use a different package name? Then change the `package` line in all six files to match yours. |
| **401** with a token | Is the token on this request? Did you copy all of it, without the quotes? Paste only the token: Insomnia adds the word `Bearer`. |
| **403** with the admin token | Is it really the admin's? Log in as admin again and paste the new one. Is the role spelled exactly `ROLE_ADMIN` in `@PreAuthorize`? |
| **500** on POST, PUT or DELETE, and the console says `EL10...` or `Expression [hasRole` | There's a typo inside `@PreAuthorize("...")`. Copy the line from Step 5 again. |
| **401** from `POST /login` | Check the spelling: the username is lowercase, `admin` or `user`. |
| A POST with no token still gives **201** | `@PreAuthorize` is missing on that method, or you didn't restart. |
| **400** or **415** from `POST /login` | 400: the JSON body is missing or broken. 415: the body type must be **JSON**. |
| **405** from `/login` | It's a **POST**, not a GET. |
| **500** on DELETE, with the admin token | You tried to delete a real product that orders use. Delete only the one you created. |

## Finished early?

- **Protect your orders:** any logged-in user may add an order, but only an admin may change or delete one. The [Protecting a method](/handouts/jwt#protecting-a-method){target="_blank"} table has the annotation for "anyone who is logged in". From then on, your order requests need a token too, in Part 8 as well.
- **Who is asking?** A controller method can ask Spring for the logged-in user with a `Principal` parameter (from `java.security`). Create a **`MeController`** class in your `controller` package, with `@RestController` above the class and this method inside, and send it with each token. Capstone 3's shopping cart finds its user this way.

  ```java
      // GET /api/me → the username inside the token
      @GetMapping("/api/me")
      @PreAuthorize("isAuthenticated()")
      public String whoAmI(Principal principal) {
          return "Hello, " + principal.getName();
      }
  ```
- **Break a token:** change one letter in the middle of the admin token and send request 4 again. Why is it a 401 and not a 403?

## Are you done?

- [ ] The dependencies and the `security` package are in, and the app still runs
- [ ] You can log in as `user` and as `admin`, and you looked inside both tokens at jwt.io
- [ ] `@PreAuthorize` is on POST, PUT and DELETE for products
- [ ] All seven requests give the expected results
- [ ] You can say why one is a **401** and the other a **403**
- [ ] Committed and pushed to your `northwind-api` repo
