---
publish: true
title: StagePass
section: "Exercises & Workshops"
group: Week 10
order: 11
---

# StagePass: Find and Fix the Bugs

**StagePass** (Workbook 8w) is a Spring Boot API for booking concert tickets, written by someone else, with **5 bugs** hiding in different layers. Your job: find and fix them, one at a time. The bug tickets (BUG-01 to BUG-05) are **required**. The feature requests after them are a **bonus**.

**You'll practice:** opening someone else's project, following a request through the layers, reading bug tickets, using the debugger, and a **feature branch** for each fix.

**Watch first:** the **@ManyToOne** demo and the **StagePass kickoff**. StagePass's `Concert` and `Booking` use `@ManyToOne` everywhere.

**Read:** Workbook 8w pp. 2–10: the description, getting started, the tips, the endpoint list, and the five bug tickets.

## Step 1: Unzip and open

1. Stop any Spring app that's running (the red ■): StagePass also uses port 8080.
2. Download **`debug-project.zip`** from the course materials (Week 10) and unzip it into your **`workbook-8`** folder, **next to** `northwind-api` and `demo-backend`, not inside them:

   ```text
   workbook-8/
   ├── debug-project/
   ├── demo-backend/
   └── northwind-api/
   ```

   (Windows: **Extract All…** → **Browse** to `workbook-8`, and delete `debug-project` from the end of the suggested path, so it doesn't make a folder inside a folder.)
3. In IntelliJ: **File → Open…** → `debug-project` (the folder with `pom.xml`) → **Open**.
4. Set Maven to **Bundled** and reload, as for every new project. If IntelliJ says **Project JDK is not defined**, choose your Java 17.

## Step 2: The database and the password

1. In MySQL Workbench, run:

   ```sql
   CREATE SCHEMA `stagepass`;
   ```

2. The workbook says to type your password into `application.properties`. **Don't:** this goes on a public GitHub repo. Change the line `spring.datasource.password=root` to:

   ```properties
   spring.datasource.password=${DB_PASSWORD}
   ```

3. Run `StagepassApplication` once (it fails with `Access denied`: no `DB_PASSWORD` yet). Then **Run → Edit Configurations… → StagepassApplication → Environment variables** → add **`DB_PASSWORD`** with your MySQL root password → **OK**. Run it again.

> [!TIP] Restarting resets the data
> `ddl-auto=create` makes the tables again at every start, and `data.sql` fills them with the same data: 3 artists, 3 venues, 6 concerts, 3 bookings. Test freely; a restart puts everything back.

## Step 3: Put it on GitHub

1. Check `application.properties` once more: it says `${DB_PASSWORD}`, not your password.
2. This project has no `.gitignore`, so Git would upload the `target` folder (the built app) and the `.idea` folder (your IntelliJ settings). Right-click the **`debug-project`** folder at the top of the Project window → **New → File** → `.gitignore`, and put these two lines in it:

   ```text
   target/
   .idea/
   ```

   `.idea` files on GitHub cause trouble when you switch branches (Step 4). You may already ignore `.idea` for your whole computer ([Ignore IntelliJ Files](/handouts/git-ignore-idea)); the line here makes sure.

   If IntelliJ asks whether to add the file to Git, choose **Add**.
3. **Git → GitHub → Share Project on GitHub**. IntelliJ fills in `debug-project` as the **Repository name**: change it to **`stagepass`**. Leave **Private** unchecked, so it's public.
4. Put the link on the **class GitHub sheet**, in the StagePass row.

## Step 4: Fix the bugs, one at a time

Make an Insomnia folder **stagepass**. Then, for each ticket, **in order**, work on its own **feature branch**, like the [Branching exercise](/handouts/branching-exercise) in Week 6. If a fix goes wrong, `main` still works, and you can start the branch over.

1. **Branch:** make sure you're on `main` (the branch name is at the top of IntelliJ). **Git → New Branch...**, name it after the ticket, like **`bug-01`**, keep **Checkout branch** checked, and click **Create**.
2. **Reproduce it:** follow the ticket's "How to reproduce" in Insomnia, and see the wrong answer yourself.
3. **Find the layer and the line:** the ticket names the layer. Put a breakpoint in that method, start with **Debug**, send the request again, and step through.
4. **Fix it**, restart, and send the request again: does it now meet the ticket's acceptance criteria? Then check it with the [Insomnia tests](#check-your-fixes-with-the-insomnia-tests).
5. **Commit** on the branch, with the ticket in the message, for example `Fix BUG-01: return 201 Created from POST`.
6. **Merge and push:** **Git → Branches...** → **`main`** → **Checkout**. Then **Git → Branches...** → **`bug-01`** → **Merge 'bug-01' into 'main'**. Push `main` (**Git → Push...**).

The next ticket starts again at 1, from `main`.

| Ticket | After your fix, you should get |
|---|---|
| **BUG-01** | `POST /api/bookings` → **201 Created**. The POSTs for artists, venues and concerts too: for their bodies, copy one item from a GET and delete its `id`. |
| **BUG-02** | `GET /api/concerts/3` shows 5994 available seats. Book 2 tickets for concert 3, then `GET` it again: **5992**. |
| **BUG-03** | `DELETE /api/bookings/1` → **204 No Content**, with no body. The other deletes too: delete an artist, venue or concert **you POSTed**, since the seed ones are still used by concerts or bookings. |
| **BUG-04** | Book **3** tickets for concert 3 (65.00 each): the response's `totalPrice` is **195.00**. |
| **BUG-05** | `GET /api/bookings/concert/3` → **2** bookings (Jan de Vries, Sophie Bakker). `/concert/4` → **1** (Emma Jansen). |

Each row expects fresh data: **restart the app before checking each row**, because the rows change each other's data (a POST books seats, a DELETE removes a booking). The POST body for a booking is on 8w p. 7.

> [!TIP] Derived queries follow relationships
> In the @ManyToOne demo, `findByCountryName` read city → its `country` → that country's `name`. A derived query can follow any `@ManyToOne` field the same way.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| `Port 8080 was already in use` | Another Spring app is still running. Stop it (the red ■). |
| `Unknown database 'stagepass'` (scroll up from the last red line) | Run the `CREATE SCHEMA` line from Step 2 in Workbench. |
| `Access denied for user 'root'@'localhost' (using password: YES)`, or a last red line saying `Unable to determine Dialect without JDBC metadata` | `DB_PASSWORD` is missing or wrong in the run configuration (Step 2). The Dialect line is only the last one: scroll up to the first red `ERROR` for the real problem. |
| `DELETE` of an artist, venue or concert gives **500** | Something still points at it (a concert or a booking). Delete one you POSTed yourself. |
| Red code everywhere, or `Project JDK is not defined` | Maven on **Bundled** and reloaded; Java 17 chosen as the project JDK. |
| POST booking gives **400**, **415** or **500** | Check the body against 8w p. 7: the concert is `"concert": { "id": 3 }`, not `"concertId": 3`. Body set to **JSON** in Insomnia. |
| Your fix "doesn't work" | Did you restart after changing the code? Then step through it with the debugger. |
| `Your local changes would be overwritten by checkout` | You changed something and didn't commit it. Click **Don't Checkout** (never **Force Checkout**: it throws your changes away), commit on the branch you're on, then switch. |
| No **Merge 'bug-01' into 'main'** option | You're not on `main`. Check out `main` first, then open **Git → Branches...** again. |
| Merged, but GitHub doesn't show the fix | Merging happens on your computer. Push `main`. |
| The `.idea` folder is on GitHub | It was committed before the `.gitignore` had `.idea/`. In IntelliJ's **Terminal**: `git rm -r --cached .idea`, then commit (`Stop tracking .idea`) and push. Your settings stay on your computer. |
| Your test data disappeared | That's the restart: the data resets every time (the tip in Step 2). |
| `/api/concerts/upcoming` or `/api/concerts/3/summary` doesn't work | Not bugs: those are bonus features (FEAT-03, FEAT-04). |

## Finished early? The bonus features

After **all five** bugs, try the feature requests on 8w pp. 11–17, in order: each one is harder than the last.

- **FEAT-01, Overbooking protection:** the `exception` package already has `InsufficientSeatsException` and a `GlobalExceptionHandler`. It's like the try/catch from the **Your Own Exception** demo, written once for every controller. Read them first.
- **FEAT-02 to FEAT-05:** concerts by artist, upcoming concerts, a booking summary, and input validation.

One branch and one commit per feature (`feat-01` and so on), with its ticket in the message.

## Check your fixes with the Insomnia tests

This Insomnia collection checks your fixes for you. It has one folder per bug, and each request checks its own answer. Capstone 3 comes with a collection like it.

**Use it to check a fix, not to find the bug.** Reproduce the bug by hand and fix it first (Step 4).

1. Download <a href="/java-academy-docs/downloads/stagepass-insomnia-tests.yaml" download>stagepass-insomnia-tests.yaml</a>.
2. In Insomnia, click the **⋯** next to your **project's** name (not a collection's), and choose to import **From File**.
3. Go to your **Downloads** folder, choose **`stagepass-insomnia-tests.yaml`**, and click **Scan**.
4. It should find **1 API Collection** and **19 Requests**. Leave **Select API Collection** on **New API Collection**, and click **Import**. You get a collection named **StagePass Tests**.
5. Restart StagePass, so it runs your latest code.
6. Run the folder of a bug you fixed, like **BUG-01** ([how to run a whole folder](/handouts/insomnia#run-a-whole-folder)). Run the whole folder, in order: some requests use a value saved by an earlier one.
7. **A test failed?** Read its message. `expected 200 to equal 201` means your app answered **200**, and the test wanted **201**.

The folders of bugs you haven't fixed yet fail. That's expected.

## Are you done?

StagePass takes more than one day. Today's checklist says how far to get.

- [ ] `application.properties` says `${DB_PASSWORD}`, **not** your password
- [ ] `.gitignore` has `target/` and `.idea/`
- [ ] `stagepass` is a **public** repo on GitHub, and linked on the class GitHub sheet
- [ ] **BUG-01** is fixed and merged into `main`
- [ ] **BUG-02** is fixed and merged into `main`
- [ ] **BUG-03** is fixed and merged into `main`
- [ ] **BUG-04** is fixed and merged into `main`
- [ ] **BUG-05** is fixed and merged into `main`
- [ ] Every row of the **After your fix** table (Step 4) matches, with a restart before each one
- [ ] Each fix is its own commit, with the ticket in the message, and `main` is pushed
