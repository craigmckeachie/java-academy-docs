---
publish: true
title: Fix Maven Builds
section: IntelliJ
order: 2
---

# Fix Maven Build Problems in IntelliJ

Your project worked yesterday, you didn't change much, and today it won't build or run. Often your code is fine, and IntelliJ and Maven have gotten out of step.

**Maven** is the tool that reads `pom.xml`, downloads your dependencies (the libraries you use, like Spring), and builds your project into the **`target`** folder. IntelliJ runs your app from `target`, not from `src`.

> [!TIP] The short version
> Work **down** the list, and **run your app again after each step**. Stop as soon as it works. The quick, safe fixes come first.
> 1. **Read** the error
> 2. **Wait** for the progress bar, and **trust** the project
> 3. **Reload** Maven
> 4. **Rebuild** the project
> 5. Check the **Java version** (17)
> 6. Check that Maven is **Bundled**
> 7. **Clean** and **compile** with Maven
> 8. **Reopen** the project fresh

## 1. Read the error first

Find the **first** error in the Build window, or the **Description** or last **Caused by** line in the Run window. Reloading only fixes build problems.

| What you see | Go to |
|---|---|
| `import org.springframework...` is red, or `package ... does not exist` | Step 3, then Step 6 |
| `Cannot compile module ... JVM target 5`, or `No implementation for ArtifactHandlerManager` | Step 6 |
| `Project JDK is not defined`, `invalid target release`, or `release version ... not supported` | Step 5 |
| `Failed to configure a DataSource: 'url' attribute is not specified` | [The properties file is missing](#the-properties-file-is-missing) |
| Your change doesn't show up when you run | Stop the app and run it again. Still old? Step 4 |
| `Could not transfer artifact` or `Could not resolve dependencies` | Check your internet and the spelling in `pom.xml`, then Step 3 |
| `Port 8080 was already in use` | Not a build problem: stop the other app (the red ■) |
| `Access denied for user` or `Unknown database` | Not a build problem: check your password or database name |
| `cannot find symbol` or `';' expected` in **your** class | Usually your code: go to that line and fix it |

## 2. Wait, and trust the project

- **Progress bar** at the bottom right? Let it finish. Many things don't work until it does.
- **Safe Mode** banner at the top? Click **Trust Project**. Maven is off in Safe Mode.
- A **Load Maven Project** message? Click it, and wait again.

## 3. Reload Maven

*Makes IntelliJ read `pom.xml` again and load the dependencies.*

1. Open the **Maven** panel: the **m** icon on the right edge.
2. Click **Reload All Maven Projects** (the circling arrows, the first button at the top).
3. Wait for the progress bar.

**No Maven panel, or your project isn't in it?** Right-click `pom.xml` in the Project panel → **Add as Maven Project**.

**Project is greyed out in the panel?** Right-click it. If the menu says **Unignore Projects**, click that.

## 4. Rebuild the project

*Makes IntelliJ compile everything again, instead of only what changed.*

1. Stop your app (the red ■).
2. In the top menu: **Build → Rebuild Project**.
3. Look at the **Build** window. Errors there tell you which file and line to look at.

## 5. Check the Java version

We use **Java 17** everywhere. Check these two places:

1. **File → Project Structure… → Project**: **SDK** is a **17**, and **Language level** is **SDK default** or **17**.
2. **`pom.xml`** says 17 too. Spring Boot projects have `<java.version>17</java.version>`. Other projects have `<maven.compiler.source>17</maven.compiler.source>` and `<maven.compiler.target>17</maven.compiler.target>`.

Changed something? Reload Maven (Step 3).

## 6. Check that Maven is Bundled

**Bundled** means the Maven that comes inside IntelliJ. Projects with a **`.mvn`** folder (everything from start.spring.io) ask for a different one, and that can break the build.

1. Open **Settings** (**Cmd+,** / **Ctrl+Alt+S**).
2. Go to **Build, Execution, Deployment → Build Tools → Maven**.
3. Set **Maven home path** to **Bundled (Maven 3)**, and click **OK**.
4. Reload Maven (Step 3).

The full explanation is in [Set Maven for Spring Boot](/handouts/spring-boot-maven).

## 7. Clean and compile with Maven

***Clean** deletes the `target` folder. **Compile** builds it again from your code.*

1. Stop your app.
2. In the Maven panel, open your project → **Lifecycle**.
3. Double-click **clean**. The Run window should end with `BUILD SUCCESS`.
4. Double-click **compile**. Look for `BUILD SUCCESS` again.

> [!TIP] Did clean do anything?
> It only takes a second or two. If it worked, the `target` folder is gone from the Project panel.
>
> The gear icon next to **clean** is always grey, so ignore it. Click **clean** once and look at the ▶ at the top of the Maven panel: green means you can run it.

**Nothing happens?** Do the same thing by hand: right-click the **`target`** folder → **Delete**, then **Build → Rebuild Project**. Deleting `target` is safe, because it's rebuilt from `src`.

## 8. Reopen the project fresh

*Makes IntelliJ forget what it knew about this project and set it up again.*

> [!WARNING] Before you start
> - **Never delete `src` or `pom.xml`.** Those are your work. Commit and push first if you can.
> - You'll lose this project's **run configuration**, including your `DB_PASSWORD` value, and its **Bundled** setting. You'll put both back in steps 4 and 5.

1. **File → Close Project**.
2. In Finder or File Explorer, open the project's folder and delete the **`.idea`** and **`target`** folders. On a Mac, press **Cmd+Shift+.** to see `.idea`.
3. In IntelliJ: **File → Open…**, pick the project's **`pom.xml`**, and choose **Open as Project**. Click **Trust Project** if it asks.
4. Set Maven to **Bundled** again (Step 6), and wait for the progress bar.
5. Does the project use `DB_PASSWORD`? Add it to the run configuration again: [Database Passwords](/handouts/database-passwords).
6. Run your app.

## The properties file is missing

`'url' attribute is not specified` means Spring couldn't find your database settings.

1. Open **`src/main/resources/application.properties`**. Check the name, the folder, and that the `spring.datasource.url` line is there with no `#` in front.
2. Now look for **`target/classes/application.properties`**. That's the copy your app reads.
3. In `src` but not in `target`? The build didn't copy it. Do Steps 3 and 4, and check again. Still missing? Do Steps 7 and 8.
4. Gone from `src` too? Get it back from Git: [Get Working Code Back](/handouts/get-working-code-back).

## Windows: is your project inside OneDrive?

OneDrive can lock files while Maven is building. If the path at the top of the Run window has `OneDrive` in it:

- **Right now:** pause syncing from the OneDrive icon in the taskbar, then try again.
- **For good:** push your project to GitHub, then clone it into a folder outside OneDrive, like `C:\Users\<your name>\pluralsight`.

## Still stuck?

Ask for help, and bring:

- the **first error message**, copied as text (take out any passwords)
- a **screenshot** of the whole IntelliJ window, with the Project and Maven panels open
- **which steps** you tried
