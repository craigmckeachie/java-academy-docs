---
publish: true
title: "Demo Backend: Change an Endpoint"
section: "Exercises & Workshops"
group: Week 10
order: 8
---

# Demo Backend: Change an Endpoint

You'll change an endpoint that already works, in code you didn't write: `POST /api/candidates`. Right now it saves anything, so the same person can sign up twice. Your change adds a **rule**: **one candidate per email**.

- A new email → saved, the same as before
- An email that's already taken → **409 Conflict**, and nothing is saved

Keep working in your **`demo-backend`** project from [Demo Backend: Setup](/java-academy-docs/handouts/demo-backend-setup){target="_blank"}.

**You'll practice:** reading code before you change it, a yes/no derived query, your own exception, and putting each piece in the right layer: the **repository asks**, the **service decides**, the **controller answers**.

**Watch first:** the **Your Own Exception** and **Change an Existing Endpoint** demos. The second adds the same kind of rule to internships. Its finished code is [demo-backend-2-change-endpoint](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-2-change-endpoint){target="_blank"}.

> [!NOTE] This isn't the workbook's exercise
> Workbook 8a p. 85 adds a filter to `GET /api/candidates` with a stream in the service. But a filter is a **query**, and queries belong in the repository ([Derived Queries](/java-academy-docs/handouts/derived-queries){target="_blank"}). So we practice a change that really needs a service. Read 8a pp. 82–84 for how changing an endpoint works, and skip the exercise on pp. 85–87.

## The steps

Follow the same order as the demo, one layer at a time:

1. **The repository asks.** Add a derived query to `CandidateRepository` that answers **yes or no**: is there already a candidate with this email, ignoring capital letters? It starts with `existsBy` and returns a `boolean`.
2. **Your own exception.** Right-click the `internship` package (the one that holds `model` and `service`) → **New → Package** → `exception`. Right-click `exception` → **New → Java Class** → `DuplicateEmailException`. Make it `extends RuntimeException` (not `Exception`), and give it a constructor that takes the email. Inside, `super(...)` hands a message to `RuntimeException`, the parent class, the same `super` as in the inheritance lesson; the message shows in the console. The demo's [`DuplicateInternshipException`](https://github.com/craigmckeachie/java-academy-demos/blob/main/spring/demo-backend-2-change-endpoint/src/main/java/com/pluralsight/demo/internship/exception/DuplicateInternshipException.java){target="_blank"} is your model.
3. **The service decides.** At the top of `createCandidate` in `CandidateService`: if the email (`candidate.getEmail()`) is taken, `throw new DuplicateEmailException(...)`, passing the email in. Otherwise, save as before.
4. **The controller answers.** In `createCandidate` in `CandidateController`, put both lines (the call to the service and the `return`) inside a `try`, and `catch` your exception. The catch returns `ResponseEntity.status(HttpStatus.CONFLICT).build()`.

Stop the app and run it again after every change. Spring only reads your code when it starts.

::: details Hint: the repository method's name
`boolean existsByEmailIgnoreCase(String email);` (`Email` matches the `email` field. Our MySQL already compares text without caring about capital letters; `IgnoreCase` keeps the check that way on any database.)
:::

## Test it in Insomnia

Make a new Insomnia collection, **demo-backend**. Use **your own** test candidate for the POSTs, for example `{ "name": "Test Person", "email": "test@example.com", "fieldOfStudy": "Biology" }`.

| # | Request | You should get |
|---|---|---|
| 1 | GET `http://localhost:8080/api/candidates` | **3** candidates, the same as before |
| 2 | POST `http://localhost:8080/api/candidates` with your test candidate | **200** and your candidate, with a new `id`. Write the `id` down |
| 3 | The same POST again | **409**, and no body |
| 4 | POST again with the email in capitals: `TEST@EXAMPLE.COM` | **409**: case doesn't matter |
| 5 | POST a candidate with `jan@example.com` | **409**: Jan de Vries already has it |
| 6 | GET `http://localhost:8080/api/candidates` | **4**: yours is there **once** |

The counts assume the three candidates from `setup.sql`. If you've added or deleted some, yours will differ. Keep your test candidate until you've answered reflection question 2.

## Reflection

Answer these in a new file, **`reflection.md`**, in the project. Two or three sentences each is enough.

1. The repository answers "is this email taken?" Why does the **decision** to refuse a duplicate belong in the service, and not in the repository or the controller?
2. Your rule runs on `POST`. What about `PUT`? Predict first. Then try it: `PUT` **your test candidate** (never someone else's) with the email `jan@example.com`. What happens, and how would you fix it?
3. Why **409 Conflict**, and not 400 Bad Request or 500 Internal Server Error?

Then delete your test candidate: `DELETE http://localhost:8080/api/candidates/{your id}` → 204.

## Commit and push

Commit (for example `Reject duplicate candidate emails`) and push.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| A duplicate still gets **200** | Did you restart the app? Is the `if` **before** `save`? |
| A duplicate gets **500** | The exception is thrown but not caught. Does the `catch` name **your** exception class? The console shows `DuplicateEmailException` with your message. |
| The app won't start: `No property 'emial' found for type 'Candidate'; Did you mean 'email'` (or similar) | The words after `existsBy` must match a field in `Candidate`: `Email`. See [Derived Queries](/java-academy-docs/handouts/derived-queries#when-the-name-is-wrong){target="_blank"}. |
| `HttpStatus` or your exception is red | **Alt+Enter** / **Option+Return** → **Import class**. |
| Red on the `throw` line (`Unhandled exception`), or a build error `unreported exception ... DuplicateEmailException; must be caught or declared to be thrown` or `exception ... DuplicateEmailException is never thrown in body of corresponding try statement` | Your class `extends Exception`. Change it to `extends RuntimeException`. Don't take IntelliJ's "Add exception to method signature" fix: it spreads `throws` into the controller. |
| `Cannot resolve symbol 'created'`, or `Missing return statement`, in the controller | Both lines go **inside** the `try`, and the `catch` must `return` the 409. |
| `Expected 1 argument but found 0` on `new DuplicateEmailException()` | Your constructor takes the email: pass it in, `new DuplicateEmailException(candidate.getEmail())`. |
| Your exception class is inside `model`, or outside `internship` | Drag the `exception` package onto `internship` in the Project window (IntelliJ fixes the `package` lines), or make it again in the right place. |
| `Port 8080 was already in use` | Another Spring app is still running. Stop it (the red ■). |

## Finished early?

- **Fix `PUT`:** reflection question 2 for real. Careful: a candidate who keeps **their own** email must still be allowed to change their name.
- **Clean the email before saving:** trim the spaces and store it in lowercase, so `" Test@Example.com "` is saved as `test@example.com`. Which layer does that belong in?

## Are you done?

- [ ] A second POST with a taken email gives **409**, and a new email is still saved
- [ ] Requests 1–6 give the answers in the table
- [ ] `reflection.md` has your three answers
- [ ] Your test candidate is deleted
- [ ] Committed and pushed to your `demo-backend` repo
