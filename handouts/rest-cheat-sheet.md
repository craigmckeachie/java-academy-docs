---
publish: true
title: REST Cheat Sheet
section: Spring
order: 3
---

# REST Cheat Sheet: Sending Each Verb

Request not working in Insomnia? Find your verb and check every line. The examples use the actors API from the demos. (Why these rules: [HTTP and REST](/handouts/http-and-rest))

## GET (read)

```http
GET http://localhost:8080/api/actors
GET http://localhost:8080/api/actors/2
```

- Make sure the HTTP method is **GET**.
- The URL comes after the HTTP method.
- Getting **all** of them (a list, `[ ]`)? **No id** at the end of the URL.
- Getting **one** (an object, `{ }`)? **Put the id** at the end of the URL.
- No headers needed.
- No body needed.

## POST (insert)

```http
POST http://localhost:8080/api/actors
Content-Type: application/json

{
  "firstName": "JOHN",
  "lastName": "DOE"
}
```

- Make sure the HTTP method is **POST**.
- **No id** in the URL.
- You need an HTTP header to tell the server the body is JSON:
  ```http
  Content-Type: application/json
  ```
- You need a **JSON object in the body**.
- The JSON object should **not have an id** property: the API makes the id on the server.
- **No comma after the last property** in a JSON object.

## PUT (update)

```http
PUT http://localhost:8080/api/actors/201
Content-Type: application/json

{
  "firstName": "ADA",
  "lastName": "LOVELACE-KING"
}
```

- Make sure the HTTP method is **PUT**.
- You **do want an id** in the URL, so you tell the server which one to update. Once your API saves to a database, use a row **you created**: a PUT really changes it.
- You need an HTTP header to tell the server the body is JSON:
  ```http
  Content-Type: application/json
  ```
- You need a **JSON object in the body**.
- The JSON object should **not have an id** property: the id is already in the URL.
- **No comma after the last property** in a JSON object.

## DELETE

```http
DELETE http://localhost:8080/api/actors/201
```

- Make sure the HTTP method is **DELETE**.
- The URL comes after the HTTP method.
- **Put the id** at the end of the URL. Once your API saves to a database, delete only a row **you created**: most real rows are used by other tables, and the database refuses (a 500).
- No headers needed.
- No body needed.

## In Insomnia

- The **method** is the dropdown to the left of the URL.
- Picking **Body → JSON** adds the `Content-Type: application/json` header for you. Check the **Headers** tab if a POST or PUT gives **400** or **415**.
- Body text turns red? Look for a missing double quote, a missing comma between properties, or an extra comma after the last one.

Variables, scripts that check the status code, folders and exporting: see [Insomnia](/handouts/insomnia).

The same ideas as one picture. Its **Authentication Testing** row (register, log in, send the token, 401) is Week 11: you'll log in to an API and send a **token** with each request (see [Logging In (JWT)](/handouts/jwt)). Capstone 3's API works that way.

![Insomnia cheat sheet. Why Insomnia: test an API without building a front end. Standard CRUD operations, each with its request: create (POST /api/products with a JSON body and the Content-Type header), read (GET /api/products, GET /api/products/42), update (PUT /api/products/42 with a JSON body), delete (DELETE /api/products/42), and list, filter and search with query parameters like ?search=laptop. Authentication testing: register, log in to get a token, send the token in an Authorization: Bearer header, log out, and a 401 Unauthorized without a token. Quick tips: save requests in collections, check status codes.](/images/spring/insomnia-cheat-sheet.webp){style="max-width:520px;width:100%"}
