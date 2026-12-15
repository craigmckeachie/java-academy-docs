---
publish: true
title: HTTP and REST
section: Spring
order: 2
---

# Requests, Responses and REST

Every time a browser, Insomnia, or another program talks to an API, it sends a **request** and gets back a **response**. This page shows the parts of each, and the rules (called **REST**) that most APIs follow. (Workbook 8a §1-1 and §1-3)

## The big picture: where an API fits

A web app has two jobs: **show the screens** and **manage the data**. Most modern apps split them between two programs:

- The **front end** runs in the browser. It draws the screens (with HTML and JavaScript).
- The **back end**, an **API**, runs on a server. It owns the data, and sends **only data** (JSON), never screens.

```text
Browser (front end)  ──request──▶  API (back end)  ──SQL──▶  Database
     draws the screen ◀── JSON ────                ◀─ rows ──
```

**This week you build the middle box**, in Java with Spring Boot. Last week's JDBC code was the arrow on the right. In **Capstone 3** the front end (a store website) is already built: you fix and finish the API behind it.

The same picture, drawn out: the browser sends a request across the network to the back-end server, which asks the database. The lists name tools you might hear about; this course uses **Java with Spring** and **MySQL**.

![A hand-drawn web architecture. On the left, a front-end client: a web browser running a web application (HTML and JavaScript, with frameworks like React, Angular and Vue). In the middle, the network: an HTTP request goes to the back-end server, and a response comes back. On the right, the back-end server talks to a relational database. Lists name API languages (JavaScript, Java with Spring, C#, PHP, Python and others) and databases (MySQL, PostgreSQL, SQL Server, Oracle, plus NoSQL ones like MongoDB and Redis).](/images/web/web-architecture-overview.png)

## 1. One request, one response

A **client** (your browser, Insomnia, a website's code) sends a request. A **server** (an API, like the Spring Boot app you build this week) sends back a response.

<div class="viz"><div class="viz-board"><div class="viz-code" style="overflow-x:auto">
<div class="viz-line"><b>Request</b>&nbsp;(client → server)</div>
<div class="viz-line"><span class="viz-chip viz-p1"><b>1</b><span>POST</span></span><span class="viz-chip viz-p3"><b>2</b><span>http://localhost:8080/api/actors</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p4"><b>3</b><span>{ "firstName": "JOHN", "lastName": "DOE" }</span></span></div>
<div style="border-top:2px dashed var(--vp-c-text-3);margin:16px 0 12px"></div>
<div class="viz-line"><b>Response</b>&nbsp;(server → client)</div>
<div class="viz-line"><span class="viz-chip viz-p5"><b>4</b><span>200 OK</span></span></div>
<div class="viz-line"><span class="viz-chip viz-p6"><b>5</b><span>{ "actorId": 4, "firstName": "JOHN", "lastName": "DOE" }</span></span></div>
</div>
<div class="viz-legend">
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-1)">1</span>The verb (method)</div>What you want to do: <code>GET</code>, <code>POST</code>, <code>PUT</code> or <code>DELETE</code>. A browser's address bar can only send <code>GET</code>; Insomnia can send them all.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-3)">2</span>The URL</div>Which thing you mean. Here: the actors, on this computer, on port 8080.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-4)">3</span>The request body</div>Data you send along, as JSON. Only <code>POST</code> and <code>PUT</code> have one.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-5)">4</span>The status code</div>How it went, as a number. <code>200</code> means OK. See <a href="#_4-status-codes-how-did-it-go">section 4</a>.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-6)">5</span>The response body</div>The data that comes back, as JSON. Here: the new actor, now with an ID.</div>
</div>
</div></div>

**The same request and response, with every part labeled** (a real `GET` to a free practice API):

![A GET request to jsonplaceholder.typicode.com/todos/5 from a client computer, and the server's response: HTTP/1.1 200 OK, headers, and a JSON body](/images/spring/http-request-response-anatomy.png)

The **headers** are extra lines of information about the request or response. The one to know: `Content-Type: application/json` tells the other side that the body is JSON. Insomnia and Spring set it for you.

> [!TIP] See them in Chrome
> Open DevTools (**Cmd+Option+I** / **F12**), click **Network**, then **Fetch/XHR**, and reload a page you use. Every line is a request the page made to an API. Click one to see its verb, URL, status and response.

## 2. The parts of a URL

<div class="viz"><div class="viz-board"><div class="viz-code" style="overflow-x:auto">
<div class="viz-line" style="flex-wrap:nowrap"><span class="viz-chip viz-p1"><b>1</b><span>http://</span></span><span class="viz-chip viz-p2"><b>2</b><span>localhost</span></span><span class="viz-chip viz-p3"><b>3</b><span>:8080</span></span><span class="viz-chip viz-p4"><b>4</b><span>/api/actors</span></span><span class="viz-chip viz-p5"><b>5</b><span>/2</span></span></div>
<div class="viz-line" style="flex-wrap:nowrap"><span class="viz-chip viz-p1"><b>1</b><span>http://</span></span><span class="viz-chip viz-p2"><b>2</b><span>localhost</span></span><span class="viz-chip viz-p3"><b>3</b><span>:8080</span></span><span class="viz-chip viz-p4"><b>4</b><span>/api/actors/search</span></span><span class="viz-chip viz-p6"><b>6</b><span>?name=chase</span></span></div>
</div>
<div class="viz-legend">
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-1)">1</span>Protocol</div>How to talk: <code>http</code> (or <code>https</code>, the secure version).</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-2)">2</span>Host</div>Which computer. <code>localhost</code> means <strong>this</strong> computer.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-3)">3</span>Port</div>Which program on that computer. Spring Boot uses <code>8080</code>; MySQL uses <code>3306</code>.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-4)">4</span>Path</div>Which kind of thing: the actors. APIs usually start with <code>/api</code>.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-5)">5</span>Path variable</div>Which <strong>one</strong>: actor number 2. Part of the path.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-6)">6</span>Query parameter</div>Narrow the results down: starts with <code>?</code>, then <code>key=value</code>. More than one? Join them with <code>&amp;</code>: <code>?minPrice=10&amp;maxPrice=50</code>.</div>
</div>
</div></div>

**Path variable or query parameter?**

| Use a path variable when... | Use a query parameter when... |
|---|---|
| The value **picks one thing** | The value **filters** a list |
| `GET /api/actors/2`: actor 2 | `GET /api/actors/search?name=chase`: actors named like "chase" |
| Without it, the URL means something else | It's optional, and there may be several |

## 3. The four verbs (CRUD)

REST uses one URL per kind of thing (`/api/actors`) and the **verb** to say what to do with it. The four verbs line up with the four SQL statements from last week:

| Verb | Means | Like SQL's | Example | Request body? | Response body? |
|---|---|---|---|---|---|
| `GET` | **Read** | `SELECT` | `GET /api/actors` (all), `GET /api/actors/2` (one) | No | Yes: the data |
| `POST` | **Create** | `INSERT` | `POST /api/actors` | Yes: the new one | Yes: the new one, with its ID |
| `PUT` | **Update** | `UPDATE` | `PUT /api/actors/2` | Yes: the new values | Usually: the updated one |
| `DELETE` | **Delete** | `DELETE` | `DELETE /api/actors/2` | No | No |

Create, Read, Update, Delete: **CRUD**. Notice that `POST` has no ID in the URL (the server picks the ID), while `PUT` and `DELETE` do (they change one that already exists).

**Why an API needs all four:** every screen in a typical app uses one of them. A list page **GET**s all, a detail page **GET**s one by its ID, an add form **POST**s, an edit form **PUT**s, and a delete button **DELETE**s.

![Wireframes of an app's screens, linked by arrows. Three list pages (cards, a grid of cards with an Add button, and rows with Details and Edit links) lead to a detail page, an edit form with Save and Cancel, an add form, and a delete confirmation that asks "Are you sure you want to delete?" with Yes and Cancel. Each page's URL carries the item's id, like courses/details.html?courseId=5.](/images/web/application-ui-patterns.png)

> [!TIP] Sending one in Insomnia?
> The [REST Cheat Sheet](/handouts/rest-cheat-sheet) lists what each verb needs: the ID in the URL, the header, and the body.

## 4. Status codes: how did it go?

Every response starts with a three-digit number. The first digit tells you who's responsible:

![Three panels. 200, all went well: the request worked and here's your data. 400, error with blame, it's your fault: bad request, check your input and try again. 500, error with shame, it's my fault: internal server error, the problem is on the server.](/images/spring/status-codes-comic.webp)

| Code | Name | Means | Whose problem? |
|---|---|---|---|
| `200` | OK | It worked; here's the data | Nobody's: success |
| `201` | Created | It worked; a new one was made (a good answer to `POST`) | Nobody's: success |
| `204` | No Content | It worked; nothing to send back (a good answer to `DELETE`) | Nobody's: success |
| `400` | Bad Request | The request didn't make sense (for example, broken JSON) | **The client's** (4xx) |
| `401` | Unauthorized | You aren't logged in (see [Logging In (JWT)](/handouts/jwt)) | **The client's** (4xx) |
| `403` | Forbidden | You're logged in, but you aren't allowed to do this | **The client's** (4xx) |
| `404` | Not Found | There's nothing at that URL, or no thing with that ID | **The client's** (4xx) |
| `409` | Conflict | The request is fine, but it clashes with what's already there (for example, an email that's taken) | **The client's** (4xx) |
| `415` | Unsupported Media Type | The body was sent without `Content-Type: application/json` | **The client's** (4xx) |
| `500` | Internal Server Error | The server crashed while answering | **The server's** (5xx): check the server's console |

**2xx** = all good, **4xx** = **your** request was wrong (fix it), **5xx** = **the server** broke (not you: check the server's console). Also out there: 1xx (information) and 3xx (redirect: look somewhere else), which you won't need this week.

### Each verb's usual answer

What a well-built API answers for each verb. The Capstone 3 API answers exactly like this. The first API you build answers a POST with **200** instead of 201 (from Week 10's Tuesday, yours answers 201): that works too, because APIs don't all agree on every code.

![One row per request, from a client to the API server mailbox and back. GET /api/products: 200 OK. POST /api/products: 201 Created. PUT /api/products/1025: 200 OK. DELETE /api/products/1025: 204 No Content. GET /api/products/999: 404 Not Found. A POST with an invalid request: 400 Bad Request. A POST that isn't allowed without logging in: 401 Unauthorized. A POST that hits a server error: 500 Internal Server Error. 2xx is success, 4xx a client error, 5xx a server error.](/images/spring/api-status-codes-cheat-sheet.webp){style="max-width:520px;width:100%"}

### All the common codes, at once

**401 Unauthorized** means you need to log in first. You'll meet it in Week 11, when [APIs ask for a login](/handouts/jwt).

![HTTP status codes infographic. 200 OK: the request succeeded. 201 Created: a new resource was made. 204 No Content: it worked, nothing to send back. 404 Not Found: nothing at that URL. 401 Unauthorized: log in first. 500 Internal Server Error: something broke on the server. Plus the five families: 1xx information, 2xx success, 3xx redirection, 4xx client error, 5xx server error.](/images/spring/http-status-codes-infographic.webp){style="max-width:520px;width:100%"}

## 5. JSON in 30 seconds

APIs send data as **JSON**: text that looks a lot like Java objects and lists.

```json
{
  "actorId": 4,
  "firstName": "JOHN",
  "lastName": "DOE",
  "active": true,
  "films": ["ACADEMY DINOSAUR", "ACE GOLDFINGER"]
}
```

- `{ }` is an **object**: `"key": value` pairs, separated by commas. Keys are always in double quotes.
- `[ ]` is a **list**.
- Text is in **double quotes**; numbers and `true`/`false` are not.
- No comma after the last item.
- A value can be **another object** (or a list) inside the first one: `"address": { "city": "Boston" }`. Read it from the outside in: the user's `address`, then its `city`.

A Java object turns into a JSON object: each getter becomes a key (`getFirstName()` → `"firstName"`). Spring does this for you.

## 6. Where each part lands in Spring Boot

| Request part | In your controller |
|---|---|
| The path `/api/actors` | `@RequestMapping("/api/actors")` on the class |
| `GET` with no ID | `@GetMapping` on a method |
| `GET /api/actors/2` | `@GetMapping("/{id}")` and a parameter `@PathVariable int id` |
| `POST` with a JSON body | `@PostMapping` and a parameter `@RequestBody Actor actor` |
| `?name=chase` | `@RequestParam String name` |
| The response body | Whatever the method **returns**, turned into JSON |

Every annotation you'll use, layer by layer: [Spring Annotations by Layer](/handouts/spring-annotations).

## Extra: how we got here

Why do apps split into a front end and an API at all? Computing has swung back and forth between doing the work on the server and doing it on your machine.

![The history of client-server architecture, in five eras. Mainframes (1960s–1980s): dumb terminals, all the work on the server. PCs (1990s): desktop apps did the thinking, servers sent data. Web development (2000s): simple browsers, servers did all the logic. APIs (2010s): rich browser apps like React and Angular, servers serve data through REST APIs. AI (2020s): you type a prompt, huge data centers do the thinking.](/images/web/client-server-history.webp){style="max-width:520px;width:100%"}
