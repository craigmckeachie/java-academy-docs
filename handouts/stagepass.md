---
publish: true
title: StagePass
section: "Exercises & Workshops"
group: Week 10
order: 11
---

# StagePass: Find and Fix the Bugs

**StagePass** (Workbook 8w) is a Spring Boot API for booking concert tickets, written by someone else, with **5 bugs** hiding in different layers. Your job: find and fix them, one at a time. The bug tickets (BUG-01 to BUG-05) are **required**. The feature requests after them are a **bonus**.

**You'll practice:** opening someone else's project, following a request through the layers, reading bug tickets, using the debugger, and one commit per fix.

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
2. This project has no `.gitignore`, so Git would upload the `target` folder (the built app). Right-click the **`debug-project`** folder at the top of the Project window → **New → File** → `.gitignore`, and put one line in it:

   ```text
   target/
   ```

   If IntelliJ asks whether to add the file to Git, choose **Add**.
3. **Git → GitHub → Share Project on GitHub**. IntelliJ fills in `debug-project` as the **Repository name**: change it to **`stagepass`**. Leave **Private** unchecked, so it's public.
4. Put the link on the **class GitHub sheet**, in the StagePass row.

## Step 4: Fix the bugs, one at a time

Make an Insomnia folder **stagepass**. Then, for each ticket, **in order**:

1. **Reproduce it:** follow the ticket's "How to reproduce" in Insomnia, and see the wrong answer yourself.
2. **Find the layer and the line:** the ticket names the layer. Put a breakpoint in that method, start with **Debug**, send the request again, and step through.
3. **Fix it**, restart, and send the request again: does it now meet the ticket's acceptance criteria?
4. **Commit** with the ticket in the message, for example `Fix BUG-01: return 201 Created from POST`, and push.

| Ticket | After your fix, you should get |
|---|---|
| **BUG-01** | `POST /api/bookings` → **201 Created**. The POSTs for artists, venues and concerts too: for their bodies, copy one item from a GET and delete its `id`. |
| **BUG-02** | `GET /api/concerts/3` shows 5994 available seats. Book 2 tickets for concert 3, then `GET` it again: **5992**. |
| **BUG-03** | `DELETE /api/bookings/1` → **204 No Content**, with no body. The other deletes too: delete an artist, venue or concert **you POSTed**, since the seed ones are still used by concerts or bookings. |
| **BUG-04** | Book **3** tickets for concert 3 (65.00 each): the response's `totalPrice` is **195.00**. |
| **BUG-05** | `GET /api/bookings/concert/3` → **2** bookings (Jan de Vries, Sophie Bakker). `/concert/4` → **1** (Emma Jansen). |

The counts assume a fresh start (restart the app if you've changed things). The POST body for a booking is on 8w p. 7.

> [!TIP] Derived queries follow relationships
> In the @ManyToOne demo, `findByCountryName` read city → its `country` → that country's `name`. A derived query can follow any `@ManyToOne` field the same way.

**You're done when** BUG-01 to BUG-05 meet the acceptance criteria, each fix is its own commit with the ticket in the message, and it's all pushed to your `stagepass` repo.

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
| Your test data disappeared | That's the restart: the data resets every time (the tip in Step 2). |
| `/api/concerts/upcoming` or `/api/concerts/3/summary` doesn't work | Not bugs: those are bonus features (FEAT-03, FEAT-04). |

## Finished early? The bonus features

After **all five** bugs, try the feature requests on 8w pp. 11–17, in order: each one is harder than the last.

- **FEAT-01, Overbooking protection:** the `exception` package already has `InsufficientSeatsException` and a `GlobalExceptionHandler`. It's like the try/catch from the **Your Own Exception** demo, written once for every controller. Read them first.
- **FEAT-02 to FEAT-05:** concerts by artist, upcoming concerts, a booking summary, and input validation.

One commit per feature, with its ticket in the message.
