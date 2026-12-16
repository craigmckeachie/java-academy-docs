---
publish: true
title: "Demo Backend: Add an Endpoint"
section: "Exercises & Workshops"
group: Week 10
order: 9
---

# Demo Backend: Add an Endpoint

**Adding Functionality** (8a p. 94) asks you to add a **new** endpoint to `demo-backend`: a search for candidates by name. Searching for `jan` returns every candidate whose name contains "jan", in any case.

Keep working in your **`demo-backend`** project from [Demo Backend: Change an Endpoint](/java-academy-docs/handouts/demo-backend-change-endpoint){target="_blank"}.

**You'll practice:** planning which layers a feature touches, a new `@GetMapping` path with a `@PathVariable`, and a search that ignores case, as a derived query in the repository.

**Watch first:** the **Add an Endpoint** demo. It adds a search by company to internships. The finished demo code is [demo-backend-3-add-endpoint](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-3-add-endpoint){target="_blank"}.

**Read:** Workbook 8a pp. 92–93 (adding an endpoint and a service method), then follow the exercise on pp. 94–96.

## The steps

Follow the workbook's five steps on pp. 94–96. A few notes:

- **Step 1, plan it:** answer the four questions before you type, in your head or in a comment. They're the same questions the demo started with.
- **Step 2, the controller:** the URL is `/search/name/{name}`. Your class already has `@RequestMapping("/api/candidates")`, so the full URL is `/api/candidates/search/name/jan`. The search text is in the path here, not after `?` like Part 4's `?name=`: both work, `?` is more common for searches, and the workbook uses a path, so we follow it.
- **Step 3, the service:** the workbook filters every candidate with a stream in the service. **Don't:** a search is a query, so do it like the demo, with a derived query in `CandidateRepository` that the service calls. It must ignore case. Try the name on your own first ([Derived Queries](/java-academy-docs/handouts/derived-queries){target="_blank"} has the keywords); the hint below has it.
- **Step 5, on your own:** a search by email, with no walkthrough. Decide on the URL, and whether it should match the whole email or part of it. Start it with `/search/...` like the name search: a URL like `/{email}` clashes with `/{id}`.

Stop the app and run it again after every change.

::: details Hint: the repository method's name
`List<Candidate> findByNameContainingIgnoreCase(String name);` (and `List` needs its import).
:::

## Test it in Insomnia

Add these to your **demo-backend** collection:

| # | Request | You should get |
|---|---|---|
| 1 | GET `http://localhost:8080/api/candidates/search/name/jan` | **2** candidates. Look at both names: why does the second one match? |
| 2 | GET `http://localhost:8080/api/candidates/search/name/JAN` | the same **2** |
| 3 | GET `http://localhost:8080/api/candidates/search/name/van` | **1**: Lucas van Dam |
| 4 | GET `http://localhost:8080/api/candidates/search/name/zzz` | **`[]`** and a **200** |
| 5 | GET `http://localhost:8080/api/candidates` and `/api/candidates/1` | still work, the same as before |
| 6 | Your email search (Step 5) | your choice of URL: show it works for a full email and, if you chose partial, for part of one |

The counts assume the three candidates from `setup.sql`. The workbook's `megan` example only finds someone if you POSTed Megan Clark on p. 77.

## Think about it

The workbook ends with three questions (p. 96). Add your answers to **`reflection.md`**, under a new heading **Adding Functionality**. Two or three sentences each is enough.

Question 2 is about the workbook's stream version (p. 95): what would `toLowerCase()` do on a `null` name? Then: what does **your** derived query do with one?

## Commit and push

Commit (for example `Add name and email search to candidates`) and push.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| A **404** for `/api/candidates/search/name/jan` | Check the path in `@GetMapping` against the URL, letter by letter. Or the app wasn't restarted. |
| `searchByName` is red in the controller | It doesn't exist in `CandidateService` yet: Step 3. |
| The app won't start: `No property ... found for type 'Candidate'` | A word in your repository method's name doesn't match a field in `Candidate` (`Name`, `Email`). |
| Every candidate comes back, whatever the name | The search isn't using the `name` from the URL. Check that the controller passes it to the service, and the service passes it to the repository. |
| `Port 8080 was already in use` | Another Spring app is still running. Stop it (the red ■). |

## Finished early?

- **Compare with the workbook's way:** write the workbook's stream version of `searchByName` (p. 95) as a second method, and compare the console. Which one sends a `where` to the database, and which one loads every candidate into Java first? Which would you want with a million candidates?
- **The Insomnia exercises on 8a pp. 76–79:** POST, PUT and DELETE candidates, then the bonus challenge for internships. Do these **last**: Exercises 11 and 12 change and delete Jan de Vries, and this page's counts need him.
- **8a p. 98, Adding to the Data Model:** a new field on a model, and what `ddl-auto=update` does with it.
- **8a p. 100, Changing the Model and Working with Config Values.**

## Are you done?

- [ ] `/search/name/jan` and `/search/name/JAN` both give **2** candidates
- [ ] Requests 1–5 give the answers in the table
- [ ] Your own search by email (Step 5) works
- [ ] Your answers to the workbook's three questions are in `reflection.md`
- [ ] Committed and pushed to your `demo-backend` repo
