---
publish: true
title: Capstone 3 Setup
section: Capstones
group: Capstone 3
order: 7
---

<!-- Instructor note: Drafted 12/18, ready to publish 12/23. Reviewed 12/18 (student experience, technical, consistency). Checked on 12/18 against the starter zip: the database script, DB_NAME, DB_PASSWORD, the API on Java 17, /products, /login, Swagger, the real error messages below, and that a double-clicked index.html stays blank (the website needs a web server). NOT checked yet: the website opened from the free IntelliJ (Step 8; it's the way the Running the Website PDF gives, but JavaScript support is a paid feature in the unified IntelliJ, so try it without a subscription), and the starter issues appearing after the first push (Step 9). Step 7 uses the class's copy of the tests (12/21, `classroom/capstone-3-insomnia-tests/`): checked with a script that runs the folders like Insomnia, against a scratch record shop with Phase 1 built and both bugs fixed (all green twice, product 1 kept). Not yet imported into the Insomnia app itself. -->

# Capstone 3 Setup: the Store, the API and the Website

**Do this once, before any Capstone 3 code.** We do it together in class on Wednesday 12/23. Didn't finish? Finish here on your own, one step at a time.

**You're done when:** your store's API runs, the store's website shows its products, and your API is in a **public** GitHub repository with a project board. The checklist is at the bottom: [Are you done?](#are-you-done)

**About 1 hour in class; on your own, plan 1½ hours.** The download is big (about 120 MB), so start it first.

## Before you start

- **Stop every Spring app** in IntelliJ (the red ■). The Capstone API uses port **8080** too.
- **Commit and push** whatever you were working on.
- Have the **Capstone 3 documents** open (in the LMS, Week 12): the main one (its page 4 is this setup), **Running the Website** and **Testing with Insomnia**.

## Step 1: Pick your store

All five stores have **the same API work**: the same code, the same bugs, the same features. Only the products and the look of the website change: EasyShop sells a bit of everything, the Record Store sells vinyl and record players. Pick the one you like.

| Store | Your project's name | Website folder | Database |
|---|---|---|---|
| **EasyShop** | `easyshop-api` | `capstone-client-easyshop` | `easyshop` |
| **Record Store** | `record-shop-api` | `capstone-client-recordshop` | `recordshop` |
| **Grocery Store** | `grocery-store-api` | `capstone-client-grocerystore` | `grocerystore` |
| **Clothing Store** | `clothing-store-api` | `capstone-client-clothingstore` | `clothingstore` |
| **Video Game Store** | `video-game-store-api` | `capstone-client-videogamestore` | `videogamestore` |

Each store's database script is `create_database_` plus its database name, like `create_database_recordshop.sql`. Keep your row in mind: every step below uses it. The examples on this page use **the Record Store**.

## Step 2: Unzip the starter

1. Download **`capstone-starter-files.zip`** from the course materials (Week 12).
2. Unzip it into your **`capstones`** folder, next to your Capstone 1 and 2 projects:
   - **Mac:** move the zip into `capstones` in Finder, then double-click it there.
   - **Windows:** right-click the zip → **Extract All…** → **Browse** to `capstones`. Check the path: it must end in `\capstones`. If it ends in `\capstone-starter-files`, delete that part, so it doesn't make a folder inside a folder.
3. Rename **`capstone-starter-files`** to **`capstone-3`**.
4. Inside it, rename **`capstone-api-starter`** to **your project's name** from the table in Step 1, like `record-shop-api`. This becomes your **repository's** name, and employers see it, so don't use `capstone-3` or `capstone-api-starter`.

You end up with this (with your store and your name):

```text
capstones/
└── capstone-3/
    ├── record-shop-api/                  ← your repository
    ├── capstone-web-applications/        ← the websites
    └── capstone-insomnia-collection.yaml ← not used
```

Only the API goes on GitHub. The websites stay next to it, **not inside it**. (The Insomnia file is an older copy of the tests: Step 7 has the one to use.)

## Step 3: Create your store's database

1. In MySQL Workbench, click **+** (top right) → **Open Script…** → `record-shop-api/database/` → **your store's script**, like `create_database_recordshop.sql`.
2. Run the whole file: click the blue **Run** button, or press **Cmd+Enter** (Mac) / **Ctrl+Enter** (Windows).
3. Hover over the **SCHEMAS** heading and click the **refresh** icon. Your store's database is there, with tables like `categories`, `products`, `users` and `shopping_cart`.

The script makes three users you can log in as: **`user`**, **`admin`** and **`george`**. Their password is **`password`** (that's their real password, in this practice store).

> [!TIP] Your reset button
> The script starts by **deleting** your store's database, then builds it again. If your testing ever messes up the data, run it again: everything goes back to the way it started.

> [!NOTE] Workbench is fine for this one
> Northwind froze Workbench because it has over 3,000 statements. Your store's script has about 20. If Workbench freezes anyway, force-quit it and run your store's script from the command line, [the same way you loaded Northwind](/handouts/mysql-workbench#run-the-northwind-script-from-the-command-line): `cd` into `record-shop-api/database` and use your script's name in place of `Northwind.MySQL8.sql`.

## Step 4: Open the API in IntelliJ

1. **File → Open…** → your **`record-shop-api`** folder (the one with `pom.xml` in it) → **Open**.
2. Set Maven to **Bundled** ([how](/handouts/spring-boot-maven)): this project has a `.mvn` folder, like your start.spring.io projects.
3. If IntelliJ says **Project JDK is not defined**, choose your Java 17.

The first time, Maven downloads a lot of libraries. Give it a few minutes, until the red in the code goes away.

**Look around:** under `src/main/java/org/yearup` you'll find **`controllers`**, **`models`**, **`repository`** and **`service`**: the same four layers as your `northwind-api` (two of the names are plural here). There's also **`security`**: the login and tokens, already built ([JWT](/handouts/jwt#in-capstone-3)).

## Step 5: Point it at your store's database

Open `src/main/resources/application.properties`. The first lines are:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/${DB_NAME:easyshop}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:password}
```

`${DB_NAME:easyshop}` means "use the environment variable `DB_NAME`; if there isn't one, use `easyshop`." The word after the colon is the **default**.

1. **Not EasyShop?** Change `easyshop` in the first line to **your store's database name** (Step 1), for example `${DB_NAME:recordshop}`. Anyone who clones your project then gets the right database without setting anything.
2. **Leave the password line exactly as it is.** It already reads `DB_PASSWORD`, like your `northwind-api`. Never type your real password over `password`: this file goes to a public repository ([Database Passwords](/handouts/database-passwords)).

## Step 6: Run it

1. Open `ECommerceApplication` (in `src/main/java/org/yearup`) and run it (the green ▶ next to `main`). It fails, and that's expected: there's no `DB_PASSWORD` yet, so Spring tried the default, `password`. Scroll **up** to the first red line: **`Access denied for user 'root'@'localhost' (using password: YES)`**. The run also made the run configuration you need next.
2. **Run → Edit Configurations… → ECommerceApplication → Environment variables** → add **`DB_PASSWORD`** with your MySQL root password → **OK** ([how, with pictures](/handouts/database-passwords#set-the-variable-in-intellij)).
3. Run it again, and look for **`Started ECommerceApplication`** in the console.
4. In Chrome, open `http://localhost:8080/products`: your store's products, as JSON.
5. Open `http://localhost:8080/swagger-ui/index.html` (**Swagger**, from the *Testing with Insomnia* document): a web page that lists every endpoint the **finished** API will have. The Phase 1 to 5 ones give 404 until you build them.

> [!NOTE] `/categories` doesn't work yet
> `http://localhost:8080/categories` gives **404**. That's not a setup problem: building it is **Phase 1**, your first job.

## Step 7: Import the Insomnia tests

The starter comes with an Insomnia collection, **Capstone 3 API Tests**. Each request checks its own answer, like the StagePass tests. **Use the class's copy instead of the one in the zip:** it has the same tests, but you can run every folder again and again without resetting your database. (The one in the zip turns product 1 into EasyShop's Smartphone in every store, and needs a reset after every run.)

1. Download <a href="/java-academy-docs/downloads/capstone-3-api-tests.yaml" download>capstone-3-api-tests.yaml</a>.
2. In Insomnia, click the **⋯** next to your **project's** name (not a collection's), and choose to import **From File**.
3. Go to your **Downloads** folder, choose **`capstone-3-api-tests.yaml`**, and click **Scan**. Leave **Select API Collection** on **New API Collection**, and click **Import**.
4. Open the folder **0 - Setup (Run First)** and send its three requests in order: **0.1** registers a test user, **0.2** and **0.3** log in and save the user's and the admin's tokens for the other requests.
5. Open **2 - Phase 2: Bug Fixes (Required)** and send **2.1**. Look at its test results.

**Most tests fail right now, and that's expected.** The failing ones are your to-do list: Phase 1 isn't built yet, and Phase 2's bugs aren't fixed. Each one turns green as you finish that part.

> [!TIP] Run the tests as often as you like
> Every folder puts back what it changes, so you don't need to reset your database between runs. From the second run on, **0.1** answers **400** (its test user already exists), and its test still passes.

## Step 8: Open your store's website

The website calls your API, exactly like Insomnia does. It needs a small **web server**: double-clicking `index.html` opens a **blank page**, because Chrome won't let a page opened from a file load the website's other files. IntelliJ has a web server built in (the *Running the Website* document shows these steps).

1. **First, tell IntelliJ to open projects in a new window.** Otherwise the website can replace your API in the same window.
   - Open **Settings** (**Cmd+,** / **Ctrl+Alt+S**) → **Appearance & Behavior → System Settings**.
   - Under **Project**, set **Open project in** to **New window**, and click **OK**.
2. With the API running, in IntelliJ: **File → Open…** → `capstone-3/capstone-web-applications/` → **your store's website folder** (Step 1) → **Open**. You now have two IntelliJ windows: the API and the website.
3. Open **`index.html`**. Point at the top right of the editor, and click the **Chrome** icon. No icon? Right-click `index.html` → **Open In → Browser → Chrome**.
4. Chrome opens the store at an address that starts with `http://localhost:63342/`. It works while IntelliJ's website window is open: to open the store another day, open the website in IntelliJ and click the Chrome icon again (a bookmark won't work).
5. Check: the store's products are there. Log in as **`user`** / **`password`**.

> [!TIP] Did the website replace your API?
> Set **Open project in** to **New window** (step 1 above), then choose **File → Open Recent** and pick your API project. It opens in its own window. Run the API again if it stopped.
>
> **Mac:** do you see both projects as **tabs** at the top of one window? That works too: both are open. Click a tab to switch, or pick the project at the bottom of the **Window** menu. Want two windows? Drag one tab down, out of the row of tabs.

**Expect gaps** until you build the API's missing parts: the categories list is empty until Phase 1, and the cart and profile don't work until the optional phases. That's the job.

### Fix one label

The website has a mistake in its price filter: **both** sliders say **Minimum Price**. The second one should say **Maximum Price**. We fix it together:

1. In your **website's** IntelliJ project, open the **`templates`** folder, then **`home.html`**.
2. Go to **line 17**. Two lines in this file say `Minimum Price`. You want the one with **`max-price`** in it:

   ```html
   <label for="max-price" class="form-label">Minimum Price: $ ...
   ```

3. Change the word **`Minimum`** to **`Maximum`**. Don't change anything else on the line:

   ```html
   <label for="max-price" class="form-label">Maximum Price: $ ...
   ```

4. Save (**Cmd+S** / **Ctrl+S**), go back to Chrome, and refresh the page. The second slider says **Maximum Price**. Still the old word? Do a hard refresh: **Cmd+Shift+R** / **Ctrl+Shift+R**.

There's nothing to commit: the website isn't in your repository, so this fix stays on your computer.

> [!WARNING] That's the only website change
> The document says you may change the store's name or colors. In this class, **website changes earn no credit**. Spend your time on the API: that's where you practice what you've learned, and it's what's graded.

## Step 9: Put the API on GitHub

1. Check `application.properties` once more: the password line still says `${DB_PASSWORD:password}`.
2. The starter's `.gitignore` already ignores `target/` and `.idea`. Nothing to add.
3. In your **API's** IntelliJ window: **Git → GitHub → Share Project on GitHub**. The **Repository name** is your folder's name (`record-shop-api`). Leave **Private** unchecked, so it's public. Keep every file checked, including the **`.github`** folder.
4. On GitHub, open your repository's **Issues** tab. Within a minute, the first push creates **two issues**, one for each bug you need to fix, labeled `capstone`. They're your first cards. (Each one lists "Add a unit test" as a task: in this class that's a stretch goal. The [Guide](/handouts/capstone-3-guide#what-you-build) says what counts instead.)
5. Put the repository's link on the **class GitHub sheet**, in the Capstone 3 row.

## Step 10: Make your project board

Like Capstones 1 and 2 ([Projects & Issues](/handouts/github-projects-and-issues)):

1. Create a **project board** (GitHub → your profile → **Projects** → **New project** → **Board**), named after your store. Make it **public**.
2. Set its **default repository** to your API ([how](/handouts/github-projects-and-issues#set-a-default-repository)).
3. Add the two bug issues to the board by hand: **+ Add item** → type `#` → pick your repository → pick the issue. Do it twice. (The document mentions **Auto-add**: it only adds issues made **after** you turn it on, so it misses these two.)
4. Add a card for **each Phase 1 endpoint** (the six in the document). The [Capstone 3 Guide](/handouts/capstone-3-guide#your-board) says which cards need a user story.

## Stuck?

| What you see | What to check |
|---|---|
| `Web server failed to start. Port 8080 was already in use.` | Another Spring app is still running (StagePass? `northwind-api`?). Stop it (the red ■), then run again. |
| `Access denied for user 'root'@'localhost' (using password: YES)` | `DB_PASSWORD` isn't in **this** project's run configuration, or its value is wrong (Step 6). The last red line says `Unable to determine Dialect without JDBC metadata`: scroll **up** for the real problem. |
| `Unknown database 'easyshop'`, but you picked another store | The first line of `application.properties` still says `easyshop` (Step 5). |
| `Unknown database 'recordshop'` (your store's name) | Your store's script hasn't been run yet, or you ran another store's (Step 3). |
| `Cannot compile module ... JVM target 5`, `No implementation for ArtifactHandlerManager`, or red `import org.springframework` lines | Maven isn't set to **Bundled** (Step 4), or it's still downloading. |
| No `src` folder in IntelliJ, just another folder inside | The zip made a folder inside a folder, or you opened `capstone-3` instead of your API's folder. Open the folder that has `pom.xml` in it. |
| `/categories` gives **404** | Expected: that's Phase 1. |
| The website is a **blank page** | You opened `index.html` from Finder or File Explorer. Open it from IntelliJ (Step 8): the address must start with `http://localhost:63342/`. |
| The website's address gives **404** | IntelliJ's website window is closed, or the address is from another day. Do Step 8 again. |
| The website shows no products, or says it can't connect | The API isn't running, or it's on another port. Start the API, then refresh the page. |
| **0.1 Register New User** fails with `expected 400 to equal 201` | The test user already exists, and you have an older copy of the tests. **0.2** and **0.3** still log in, so you can keep going, or [fix test 0.1](#fix-test-0-1). |
| Most Insomnia tests fail | Expected before Phases 1 and 2 (Step 7). Check that the **0 - Setup** requests ran first. |
| Every Insomnia request that needs a login gives **401** | Run the whole **0 - Setup** folder again: it saves new tokens. |
| In your store, product 1 is EasyShop's **Smartphone** | You ran the tests from the zip. Run your store's database script again (Step 3), and import the class's copy (Step 7). |
| Insomnia's variables are missing after the import | You imported into a collection you already had. Import again as a **New API Collection**. |
| No issues appear on GitHub after the first push | Open the repository's **Actions** tab (GitHub's page for automatic jobs), and check that **Bootstrap Capstone Project** ran. If it shows an error, tell your instructor. |
| Your password is in `application.properties` on GitHub | Tell your instructor right away. Changing the file isn't enough: the old version is still in the history. |

### Fix test 0.1

Only needed if **0.1** fails because its test user already exists. The class's copy of the tests (Step 7) already has this fix, so importing it is the better choice if you're using the one from the zip: that one also changes product 1 in your store.

1. In Insomnia, open **0 - Setup (Run First)**, then **0.1 Register New User**.
2. Click the **Scripts** tab, then **After-response**.
3. Delete everything in the box, and paste this:

```javascript
const code = insomnia.response.code;

// The first run registers the test user (201). After that, it already exists (400),
// and 0.2 still logs in with it, so both are fine.
insomnia.test("Registration returns 201 Created (or 400: the test user already exists)", function() {
    insomnia.expect(code === 201 || code === 400).to.equal(true);
});

if (code === 201) {
    const response = insomnia.response.json();

    insomnia.test("Response should contain user details", function() {
        insomnia.expect(response).to.have.property('id');
        insomnia.expect(response).to.have.property('username');
        insomnia.expect(response.username).to.equal(insomnia.variables.get("newUserName"));
    });

    insomnia.test("Response should NOT contain password", function() {
        insomnia.expect(response).to.not.have.property('password');
    });
}
```

4. Send **0.1** again. It still answers **400**, but its tests now pass.

## Are you done?

- [ ] Your store's database is in Workbench, and `application.properties` points to it
- [ ] `application.properties` still says `${DB_PASSWORD:password}`, **not** your password
- [ ] The API runs, and `http://localhost:8080/products` shows your store's products
- [ ] The Insomnia tests are imported, and **0 - Setup** logs in
- [ ] Your store's website opens from IntelliJ and shows its products, and its second price slider says **Maximum Price**
- [ ] Your API is a **public** repository with a good name, and linked on the class GitHub sheet
- [ ] The bug issues are on your **public** project board, with a card for each Phase 1 endpoint
