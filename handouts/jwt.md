---
publish: true
title: Logging In (JWT)
section: Spring
order: 8
---

# Logging In to an API: Tokens (JWT)

So far, anyone who could reach your API could delete from it. This page shows how an API finds out **who** is asking, and how it decides what they may do. (Workbook 9a pp. 86–89)

## The big picture

You log in **once**, and the API gives you a **token**: a long string of text that says who you are. You send that token with every later request, and the API checks it before it runs the method.

```text
1. Log in      Insomnia ── POST /login ───────────────────────────▶ API
                           { "username": "jdoe", "password": "asecret" }
                        ◀── 200 { "token": "eyJhbGci..." } ───────

2. Use it      Insomnia ── DELETE /api/actors/210 ────────────────▶ API
                           Authorization: Bearer eyJhbGci...
                        ◀── 204 No Content ───────────────────────
```

It works like a **wristband at a concert**. You show your ticket once, at the door (log in). After that, the staff only look at your wristband (the token), and its color says where you may go (your **role**).

## What's inside a token

The token is a **JWT** (JSON Web Token; people say "jot"). It has three parts, with a dot between them:

<div class="viz"><div class="viz-board"><div class="viz-code" style="overflow-x:auto">
<div class="viz-line" style="flex-wrap:nowrap"><span class="viz-chip viz-p1"><b>1</b><span>eyJhbGci...</span></span><span>.</span><span class="viz-chip viz-p4"><b>2</b><span>eyJzdWIi...</span></span><span>.</span><span class="viz-chip viz-p6"><b>3</b><span>-j-th_Ix...</span></span></div>
</div>
<div class="viz-legend">
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-1)">1</span>Header</div>How the token was signed.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-4)">2</span>Payload</div>The data: who you are, your role, and when the token expires.</div>
<div class="viz-card"><div class="viz-t"><span class="viz-n" style="background:var(--viz-6)">3</span>Signature</div>Proof that nobody changed parts 1 and 2. Only the API can make it, with its secret key.</div>
</div>
</div></div>

The payload, decoded:

```json
{
  "sub": "admin",
  "role": "ROLE_ADMIN",
  "iat": 1797354682,
  "exp": 1797441082
}
```

| Key | Short for | Means |
|---|---|---|
| `sub` | subject | the username |
| `role` | | what this user is allowed to do |
| `iat` | issued at | when the token was made (in seconds since January 1, 1970) |
| `exp` | expires | when it stops working (in our practice apps, a day later) |

> [!WARNING] Anyone can read a token
> The payload isn't secret: it's only encoded, not locked. Never put a password in a token. What protects you is the **signature**: change one letter of the payload and the API rejects the token.

## Protecting a method

Put `@PreAuthorize` on a controller method, under its mapping:

```java
    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ROLE_ADMIN')")
    public ResponseEntity<Void> deleteActor(@PathVariable int id) {
```

Spring checks it **before** the method runs. If the answer is no, your method never starts.

| Annotation | Who gets in |
|---|---|
| `@PreAuthorize("hasRole('ROLE_ADMIN')")` | only users with the admin role |
| `@PreAuthorize("isAuthenticated()")` | anyone who is logged in |
| `@PreAuthorize("permitAll()")` | everyone, logged in or not |
| *(none)* | everyone, in our practice apps and in the Capstone 3 starter |

## 401 or 403?

| Status | Name | Means | What to do |
|---|---|---|---|
| **401** | Unauthorized | **"Who are you?"** No token, or a token that's broken or expired | Log in, and send the new token |
| **403** | Forbidden | **"I know you, and you may not."** The token is fine, but the role is wrong | Log in as a user with the right role |

> [!NOTE] The workbook writes it a little differently
> Workbook 9a uses `hasRole('ADMIN')`. Both work; we write `hasRole('ROLE_ADMIN')`, like the Capstone 3 starter. The workbook's `pom.xml` also has a different `jjwt` version: keep ours, 0.12.6.

## Sending the token in Insomnia

1. Send **POST** `/login` with this JSON body, and copy the long text between the quotes after `"token":` (without the quotes):

   ```json
   {
     "username": "admin",
     "password": "password"
   }
   ```
2. Open the request you want to send, and click its **Auth** tab.
3. Choose **Bearer Token** from the dropdown.
4. Paste the token into **Token**. Leave **Prefix** empty: Insomnia writes the word `Bearer` for you.

Insomnia then adds this header to the request: `Authorization: Bearer eyJhbGci...`

Tired of copying it? Insomnia can [save the token when you log in](/handouts/insomnia#save-the-token-when-you-log-in).

**Bearer** means "the person carrying this": whoever sends the token gets in. So keep a real token private, like a password.

## In Capstone 3

The starter project already has all of this: `POST /login`, the token classes in its `security` package, and `@PreAuthorize` on its products. Its users live in the database, with their passwords **hashed** (scrambled, so nobody can read them). You log in, send the token, and protect the methods you write.

## Stuck?

| What you see | What to check |
|---|---|
| **401** after you logged in | Is the token on **this** request (its **Auth** tab)? Did you copy all of it, without the quotes? Did you paste the word `Bearer` too? Insomnia already adds it. |
| **401** that worked yesterday | The token expired. Log in again. |
| **401** from `POST /login` | The username or password is wrong. |
| **403** | You're logged in as `user`. Log in as `admin`, and send that token. |
| **500** on a protected method, and the console says `EL10...` or `Expression [hasRole` | There's a typo inside `@PreAuthorize("...")`. Check the quotes, the parentheses and the capital letters. |
| A protected method still lets everyone in | Is `@PreAuthorize` on the right method? Did you restart? Does a class have `@EnableMethodSecurity`? Without it, Spring ignores `@PreAuthorize` completely. |
