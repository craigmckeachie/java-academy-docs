---
publish: true
title: "Demo Backend: Setup"
section: "Exercises & Workshops"
group: Week 10
order: 7
---

# Demo Backend: Setup and the Architecture

Until now you built your own API, one layer at a time. Now you open **someone else's**: the workbook's `demo-backend`, an internships API. It has the same four layers you built, written by someone else. That's what Capstone 3 starts with.

**This page goes with two workbook exercises:**
- **Spinning up the Backend** (8a p. 37): get it running, with one change to keep your password off GitHub.
- **Draw the Architecture** (8a p. 69): draw its layers.

**I do, then you do:** your instructor sets up this same project in the **Open Someone Else's App** demo. Watch first, then do the same steps here on your computer. The finished demo code is [demo-backend-1-setup](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/demo-backend-1-setup){target="_blank"}.

**Read:** Workbook 8a pp. 33–38 (running the backend) and pp. 55–68 (the layers and the request flow).

## Before you start

**Stop every other Spring app** in IntelliJ (the red ■). `demo-backend` uses port **8080** too, and only one app can have it.

> [!NOTE] A different Spring Boot version
> `demo-backend` uses Spring Boot **3.4.3**; your `northwind-api` uses 4.0.10. Leave it as it is. Everything on this page, Change an Endpoint and Add an Endpoint works the same in both.

## Step 1: Unzip and open

1. Find **`demo-backend.zip`** in the course materials (Week 10) and download it.
2. Unzip it into your **`workbook-8`** folder, where `northwind-api` is:
   - **Mac:** move the zip into `workbook-8` in Finder, then double-click it there.
   - **Windows:** right-click the zip → **Extract All…** → **Browse** to `workbook-8`. Then delete `demo-backend` from the end of the path Windows suggests, so it doesn't make a folder inside a folder.
3. Check you have **`workbook-8\demo-backend\src`** (Mac: `workbook-8/demo-backend/src`), not `demo-backend` inside another `demo-backend`. If there's a folder inside a folder of the same name, move the inner one up a level and delete the empty outer one.
4. In IntelliJ: **File → Open…** → the **`demo-backend`** folder (the one with `pom.xml` in it) → **Open**.
5. Set Maven to **Bundled** and reload, as for every new project: **Settings → Build, Execution, Deployment → Build Tools → Maven → Maven home path: Bundled (Maven 3)** → **OK**. If `import org.springframework...` is still red when the progress bar finishes, click **Reload All Maven Projects** (the circling arrows in the **Maven** panel, the **m** on the right edge).

The first time, Maven downloads a lot of libraries. Give it a few minutes, until the red in the code goes away.

**Look around:** under `src/main/java/com/pluralsight/demo/internship` you'll find **`controller`**, **`model`**, **`repository`** and **`service`**. The same four packages as your `northwind-api`.

## Step 2: Create the database

1. In MySQL Workbench: **File → Open SQL Script…** → `demo-backend/setup.sql`.
2. Run it (the lightning bolt, which runs the whole file).
3. Refresh the **Schemas** panel (the circular arrows). You now have an **`internships`** database, with no tables yet.

Leave the `INSERT` lines commented out for now: there are no tables to insert into until the app has run once.

## Step 3: Keep your password off GitHub

The workbook says to type your password into `application.properties`. Don't. You'll push this project to a **public** GitHub repo, and anyone could read it. Do what your `northwind-api` does instead:

1. Open `src/main/resources/application.properties` and change this line:

   ```properties
   spring.datasource.password=root
   ```

   to:

   ```properties
   spring.datasource.password=${DB_PASSWORD}
   ```

2. Run `InternshipManagerApplication` once (the green ▶ next to `main`). It fails, and that's expected: there's no `DB_PASSWORD` yet, so Spring tried the text `${DB_PASSWORD}` as the password. The run also creates the run configuration you need for the next step.
   - **The last line** of the red text says `Unable to determine Dialect without JDBC metadata`. Scroll **up** to the first red `ERROR` line: **`Access denied for user 'root'@'localhost' (using password: YES)`**. That's the real problem; the rest follows from it.
   - **It started instead?** Your run configuration template already sets `DB_PASSWORD`. Skip point 3.
3. **Run → Edit Configurations… → InternshipManagerApplication → Environment variables** → add **`DB_PASSWORD`** with your MySQL root password → **OK**.

Look at the other lines while you're there:
- **`spring.jpa.hibernate.ddl-auto=update`**: different from your project. It lets Spring **create the tables** to match the model classes. Your `northwind-api` uses `none`, because Northwind's tables already exist.
- **`internships.auto-publish=false`**: a setting the app made up for itself. The service reads it. (8a p. 89 is about this, if you're curious.)

## Step 4: Run it and add data

1. Run `InternshipManagerApplication` again. In the console, look for **`Started InternshipManagerApplication`**.
2. In Workbench, refresh **Schemas**: `internships` now has two tables, **`candidates`** and **`internships`**. Spring made them from the model classes.
3. In Chrome, go to `http://localhost:8080/api/candidates`. You get **`[]`**: the app works, and the tables are empty.
4. Back in `setup.sql`, uncomment the `INSERT` statements:
   - Select from the first `-- INSERT` line to the end of the file. Leave the two comment lines above it (`-- Optional: ...` and `-- Note: ...`) as they are.
   - Press **Cmd+/** (Windows: **Ctrl+/**).
   - Click once in the editor so nothing is selected (with lines selected, the lightning bolt runs only those), then run the whole file with the lightning bolt.
5. Refresh Chrome: **3** candidates. Then try `http://localhost:8080/api/internships`.

> [!NOTE] Count the internships
> `setup.sql` inserts **4** internships, but the API returns **3**. That's on purpose: the instructor's demo shows why.

## Step 5: The frontend (optional)

8a p. 38, Step 7: the workbook also has a small website for this API.
1. Unzip **`demo-frontend.zip`** (next to `demo-backend.zip` in the Week 10 materials) into `workbook-8`, **next to** `demo-backend`, not inside it. You end up with two folders side by side:

   ```text
   workbook-8/
   ├── demo-backend/
   └── demo-frontend/
   ```
2. With the backend running, open `demo-frontend/index.html` in Chrome.
3. It lists the internships and candidates from **your** database, by calling your API, just like Insomnia does.

Adding or deleting through the website changes your data, and then the counts on Change an Endpoint won't match. Look, but don't change anything.

## Step 6: Put it on GitHub

1. Check `application.properties` once more: it says `${DB_PASSWORD}`, not your password.
2. Share the project on GitHub as a **public** repo named **`demo-backend`**: **Git → GitHub → Share Project on GitHub**. Leave **Private** unchecked.
3. Put the link on the **class GitHub sheet**, in the `demo-backend` row.

Every change you make to `demo-backend` from now on is a commit in this repo.

## Running the project's tests (optional)

`demo-backend` comes with its own tests, in `src/test/java` (Workbook 8a, Module 4). We don't use them in class. If you run them or write your own, make this change to `pom.xml` first. Find `<properties>` near the top, and add the `byte-buddy.version` line:

```xml
<properties>
    <java.version>17</java.version>
    <byte-buddy.version>1.17.5</byte-buddy.version>
</properties>
```

Then click **Load Maven Changes** (the small "m" with arrows, top right of the editor).

**Why:** the tests use a library called Byte Buddy to make stand-in objects. The version this project comes with doesn't work on **Java 25**, so the tests fail there. On Java 17 they pass either way.

Only change `demo-backend`. Your `northwind-api` already has a newer version.

## Draw the Architecture (8a p. 69)

Draw the four layers of `demo-backend` and how a request moves through them. Use whatever you like: paper, Excalidraw, Paint. Follow the workbook's list: each layer's name and job, the real class names (`InternshipController`, `CandidateService`…), where the database goes, and where the client (Chrome, Insomnia, the frontend) goes.

Then:
- **Check yours** against the layers picture on [Spring Annotations by Layer: The layers](/java-academy-docs/handouts/spring-annotations#the-layers){target="_blank"}. Did you put the model in the right place? (The workbook's last hint is about that.)
- **Save it into the project's top folder**, next to `pom.xml`, as `architecture.png` or `architecture.jpg`. A phone photo of paper is fine. From Excalidraw: **Export image → PNG**. Drag the file from Finder or File Explorer onto the project name in IntelliJ, then commit and push it.

**Done?** Check the list at the bottom: [Are you done?](#are-you-done)

## Stuck?

| What you see | What to check |
|---|---|
| `Web server failed to start. Port 8080 was already in use.` | Another app is still running, probably your `northwind-api`. Stop it (the red ■ in its Run window), then run again. |
| `Access denied for user 'root'@'localhost' (using password: YES)`, or a last line saying `Unable to determine Dialect without JDBC metadata` | `DB_PASSWORD` isn't in **this** project's run configuration (Step 3), or its value is wrong. Every project needs its own. Check **Run → Edit Configurations…** |
| `Unknown database 'internships'` | `setup.sql` hasn't been run yet (Step 2). |
| In Workbench: `Table 'internships.internships' doesn't exist` | You ran the `INSERT`s before the app had run once. Run the app first (Step 4), then the inserts. |
| In Workbench: `Error Code: 1046. No database selected` | Only the `INSERT` lines ran. Click in the editor so nothing is selected, then run the whole file: it starts with `USE internships;`. |
| A test fails with `Java 25 (69) is not supported by the current version of Byte Buddy` | Add the `byte-buddy.version` line to `pom.xml`: [Running the project's tests](#running-the-project-s-tests-optional). |
| Every candidate appears twice | The inserts ran twice. Delete the extras in Workbench (keep IDs 1–3), or your counts on Change an Endpoint will be off. |
| Lots of red in the code, and `pom.xml` has errors | Maven is still downloading, or isn't set to Bundled (Step 1, point 5). Reload the Maven projects. |
| No `src` folder in IntelliJ, just another `demo-backend` folder | The zip made a folder inside a folder (Step 1, point 3). Close the project, fix the folders, then open the inner `demo-backend`. |

## Are you done?

- [ ] `/api/candidates` gives **3** candidates
- [ ] `/api/internships` gives **3** internships, and you know why not 4
- [ ] `application.properties` says `${DB_PASSWORD}`, **not** your password
- [ ] `demo-backend` is a **public** repo on GitHub, and linked on the class GitHub sheet
- [ ] Your architecture picture (`architecture.png` or `.jpg`) is in the project's top folder, committed and pushed
