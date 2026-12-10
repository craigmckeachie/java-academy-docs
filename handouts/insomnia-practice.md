---
publish: true
title: Insomnia Practice
section: "Exercises & Workshops"
group: Week 10
order: 1
---

# Insomnia Practice: The Four Verbs

Before you build your own API, practice sending requests to someone else's. **JSONPlaceholder** is a free fake API: it answers every verb like a real one, but **nothing actually saves**. About **20 minutes**.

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

## Questions

Answer in a comment to yourself, or just in your head:

1. Which requests had a body? Which verbs never do?
2. In request 5, you didn't send an `id`. Where did `11` come from?
3. Run request 1 again after request 5. Is your user there? Why not?
4. What's the difference between request 2's URL and request 4's?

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

**You're done when** all seven requests are saved in your collection, their status codes match, and you can fill in the table from memory.

## Finished early?

- Get every post by user 1: `GET https://jsonplaceholder.typicode.com/posts?userId=1`
- Get the comments on post 1: `GET https://jsonplaceholder.typicode.com/posts/1/comments`
- **Read the headers:** in any response, open Insomnia's **Headers** tab and find `Content-Type: application/json`. That's how the client knows the body is JSON.
- **XHR scavenger hunt:** open a site you use (a store, news, weather), then Chrome **DevTools → Network → Fetch/XHR**, and use the page. Pick three requests and note each one's verb, URL, status code, and whether the response is JSON.
- **Spot a code in the wild:** in the Network tab, find a status code that isn't 200 (a `304 Not Modified`, a `3xx` redirect, a `429`) and look up what it means on [MDN's status code list](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status){target="_blank"}.
- Workbook 8a p. 31, Exercise 4: free APIs in your browser (cat facts, jokes, dog pictures).
