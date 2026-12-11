---
publish: true
title: Insomnia Practice
section: "Exercises & Workshops"
group: Week 10
order: 1
---

# Insomnia Practice: The Four Verbs

Before you build your own API, practice sending requests to someone else's. First **JSONPlaceholder**, a free fake API: it answers every verb like a real one, but **nothing actually saves**. Then **restful-api.dev**, an API that **really saves** what you send. About **35 minutes**.

**Watch first:** the demo "The Four Verbs, in Insomnia". Keep [HTTP and REST](/java-academy-docs/handouts/http-and-rest){target="_blank"} and the [REST Cheat Sheet](/java-academy-docs/handouts/rest-cheat-sheet){target="_blank"} open beside you.

## Set up

1. Open **Insomnia** (signed in; see [Check Insomnia Setup](/java-academy-docs/handouts/insomnia-setup){target="_blank"} if not).
2. Make a new collection named **Insomnia Practice**.
3. For each row below: **+** → **HTTP Request**, pick the verb, paste the URL, add the body if there is one (**Body** → **JSON**), and click **Send**. Give each request a name, so they're all saved.

## The requests

Before each **Send**, guess the status code. Then check. Read the **status code first**, then the body: it's how you'll check your own API all week.

| # | Verb | URL | Body (JSON) | You should get |
|---|---|---|---|---|
| 1 | GET | `https://jsonplaceholder.typicode.com/users` | | 200, a list of 10 users |
| 2 | GET | `https://jsonplaceholder.typicode.com/users/3` | | 200, one user (a **path variable** picks which) |
| 3 | GET | `https://jsonplaceholder.typicode.com/users/99` | | 404: there's no user 99 |
| 4 | GET | `https://jsonplaceholder.typicode.com/users?username=Bret` | | 200, a list with one user (a **query parameter** filters) |
| 5 | POST | `https://jsonplaceholder.typicode.com/users` | `{ "name": "Your Name", "email": "you@example.com" }` | 201 Created, your user with `"id": 11` |
| 6 | PUT | `https://jsonplaceholder.typicode.com/users/1` | `{ "name": "New Name", "email": "new@example.com" }` | 200, the updated user |
| 7 | DELETE | `https://jsonplaceholder.typicode.com/users/1` | | 200 and `{}` |

## Read the JSON

Look at request 2's response (user 3) and answer. Keep [HTTP and REST §5](/java-academy-docs/handouts/http-and-rest#_5-json-in-30-seconds){target="_blank"} open.

1. Is the whole response an **object** or a **list**? How can you tell? What about request 1's?
2. What is user 3's `email`? Which part is the **key**, and which is the **value**?
3. What **city** does user 3 live in? (It's inside another object.)
4. What is the name of user 3's **company**?
5. `"id": 3` has no quotes, but `"lat": "-68.6102"` does. Which one is a number, and which is text?

<details><summary>Check your answers</summary>

1. An object: it starts with `{`. Request 1's starts with `[`: a list of user objects.
2. `"Nathan@yesenia.net"`. `"email"` is the key, `"Nathan@yesenia.net"` is the value.
3. McKenziehaven: `address`, then `city`.
4. Romaguera-Jacobson: `company`, then `name`.
5. `3` is a number. `"-68.6102"` is text, because it's in quotes, even though it looks like a number.

</details>

## Does it really save? (restful-api.dev)

JSONPlaceholder said your POST worked, but your user never showed up. **restful-api.dev** keeps what you send, so you can watch each change land. Add these to the same collection.

**8. POST** a laptop:

```
https://api.restful-api.dev/objects
```

```json
{ "name": "My Laptop", "data": { "price": 100 } }
```

→ **200**, your laptop with a long `id`. **Copy that id** (it looks like `ff808181a2289a8e…`).

**9. GET** it back. Paste your id in place of `YOUR-ID`:

```
https://api.restful-api.dev/objects/YOUR-ID
```

→ **200, your laptop.** It saved.

**10. PUT** a change, same URL as request 9:

```json
{ "name": "My Old Laptop", "data": { "price": 50 } }
```

→ **200**, the new name and price.

**11. Send request 9 again** → **200, the new name.** The change saved.

**12. DELETE**, same URL as request 9 → **200** and a "has been deleted" message.

**13. Send request 9 again** → **404.** It's really gone.

- **Paste the id, don't type it:** it's long, and one wrong letter is a 404.
- **Don't use `GET /objects`** (no id) to look for your laptop: it lists only the site's own sample phones, never the ones you create.
- Its **POST** answers **200**, not 201. APIs don't all agree; the one you build this afternoon answers 200 too.

## Questions

Answer in a comment to yourself, or just in your head:

1. Which requests had a body? Which verbs never do?
2. In request 5, you didn't send an `id`. Where did `11` come from?
3. Run request 1 again after request 5. Is your user there? Why not?
4. What's the difference between request 2's URL and request 4's?
5. Requests 5 and 8 both said they worked. How could you tell which one really saved?

## Map REST in your head

Without sending anything, fill in the verb for each operation on a `posts` resource:

| Operation | Verb and URL |
|---|---|
| List all posts | `___ /posts` |
| Get post 5 | `___ /posts/5` |
| Create a post | `___ /posts` |
| Update post 5 | `___ /posts/5` |
| Delete post 5 | `___ /posts/5` |

<details><summary>Check your answers</summary>

GET, GET, POST, PUT, DELETE. Every controller you build this week follows this same pattern.

</details>

**You're done when** all thirteen requests are saved in your collection, their status codes match, request 13 gave you a 404, you can read user 3's city out of the JSON, and you can fill in the table from memory.

## Finished early?

- Get every post by user 1: `GET https://jsonplaceholder.typicode.com/posts?userId=1`
- Get the comments on post 1: `GET https://jsonplaceholder.typicode.com/posts/1/comments`
- **Read the headers:** in any response, open Insomnia's **Headers** tab and find `Content-Type: application/json`. That's how the client knows the body is JSON.
- **XHR scavenger hunt:** open a site you use (a store, news, weather), then Chrome **DevTools → Network → Fetch/XHR**, and use the page. Pick three requests and note each one's verb, URL, status code, and whether the response is JSON.
- **Spot a code in the wild:** in the Network tab, find a status code that isn't 200 (a `304 Not Modified`, a `3xx` redirect, a `429`) and look up what it means on [MDN's status code list](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status){target="_blank"}.
- Workbook 8a p. 31, Exercise 4: free APIs in your browser (cat facts, jokes, dog pictures).
