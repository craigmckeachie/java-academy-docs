---
publish: true
title: Database Passwords
section: SQL
order: 6
---

<!-- Instructor note: published for Week 9 (Wed 12/9, the first JDBC demo). Decided 11/19: environment variables plus the course password. -->

# Keep Your Database Password Out of GitHub

Your repositories are **public**. Anything you commit, anyone can read, and it stays in the history even after you delete it. From Week 9 on, your programs connect to MySQL, and that means a password. Two rules keep it safe.

## Rule 1: use the course password for MySQL

Your MySQL password is the course one from the install guide (ask your instructor if you've forgotten it). Never use a password you use anywhere else (email, bank, school).

> [!NOTE] Why this matters most
> MySQL runs on your own computer, and nobody on the internet can reach it. So if the course password ever ends up on GitHub by mistake, it can't hurt you. A personal password can.

## Rule 2: the password never goes in your code

Your code asks for an **environment variable** named `DB_PASSWORD` instead.

An **environment variable** is a name and a value that live **outside** your code: your computer (here, IntelliJ) hands them to your program when it starts. Your code knows the **name**; only your computer knows the **value**. It's like a locker: the code says "open locker `DB_PASSWORD`," and only you have what's inside. The value stays in IntelliJ's settings on your computer, and those are never committed (see [Ignore IntelliJ Files](/handouts/git-ignore-idea)).

| What | Where | Committed? |
|---|---|---|
| The name, `DB_PASSWORD` | your code or `application.properties` | Yes, and that's safe |
| The password itself | IntelliJ's run configuration | No |

### In JDBC code (Week 9)

The workbook (p. 115) types the password into the code. Instead of that:

```java
dataSource.setPassword("password");
```

ask for the environment variable:

```java
dataSource.setPassword(System.getenv("DB_PASSWORD"));
```

`System.getenv("DB_PASSWORD")` returns the value IntelliJ set, as a `String`.

### In the MangoMusic workshop

MangoMusic reads its password from `application.properties`. Change one line in `DatabaseConfig`:

```java
dataSource.setPassword(System.getenv("DB_PASSWORD"));
```

Then leave `db.password` in `application.properties` empty.

### In Spring Boot (Weeks 10–12)

In `src/main/resources/application.properties`:

```properties
spring.datasource.password=${DB_PASSWORD}
```

`${DB_PASSWORD}` means "use the environment variable `DB_PASSWORD` here." The Capstone 3 starter already does this.

## Set the variable in IntelliJ

The value goes in your program's **run configuration**: the settings IntelliJ uses when you click **Run** (which class to start, and with what). Each program you run has its own, so do this once per program.

### 1. Make the run configuration

Run the program once (the green **▶** next to `main`). It's fine if it fails to connect: running it is what creates its run configuration.

### 2. Open it

Either way works:

- **Run → Edit Configurations…**
- At the top of the window, click the **name of your program** next to the **▶** button, then **Edit Configurations…**

![The run configuration menu at the top of IntelliJ, opened from App, with Edit Configurations at the bottom](/images/database-passwords/run-config-menu.png){.screenshot}

The **Run/Debug Configurations** window opens. On the left, under **Application**, click your program (it has the same name as the class with `main`, like `App`).

### 3. Find the Environment variables box

On the right, find the box labeled **Environment variables**. Until you fill it in, it shows gray placeholder text.

![The Run/Debug Configurations window with App selected on the left and the empty Environment variables box on the right](/images/database-passwords/run-config-window.png){.screenshot}

Not there? Click **Modify options** (above the boxes, on the right; or **Alt+M** / **Option+M**), and under **Operating System** pick **Environment variables**. The box appears.

### 4. Add `DB_PASSWORD`

Click the small **list icon** at the right end of the Environment variables box. A table opens:

1. Click **+**.
2. **Name:** `DB_PASSWORD` (exactly that: capitals, underscore).
3. **Value:** your MySQL password.
4. Click **OK**.

![The Environment Variables table with the + button and one row: Name DB_PASSWORD, Value your-password-here](/images/database-passwords/env-var-table.png){.screenshot}

The box now shows `DB_PASSWORD=` followed by your password. (You can also type that straight into the box. More than one variable? Separate them with `;`.)

### 5. Don't store it as a project file

At the top of the window, leave **Store as project file** **unticked**. Ticking it saves the configuration, password included, in a file inside your project, where it would get committed.

![The Run/Debug Configurations window with Store as project file unticked and the Environment variables box showing DB_PASSWORD=your-password-here](/images/database-passwords/env-var-filled.png){.screenshot}

### 6. Run it

Click **OK**, and run the program again. It connects.

> [!TIP] Several programs in one project?
> Each `main` class gets its own run configuration, and each one needs `DB_PASSWORD`. To set it once for every **new** one in this project: in the Run/Debug Configurations window, click **Edit configuration templates…** (bottom left), pick **Application**, and add `DB_PASSWORD` there. Configurations that already exist don't change: set those one at a time.

> [!NOTE] Check that it's set
> Not sure the variable reaches your program? Add this line at the top of `main`, run, then delete it:
> ```java
> System.out.println("DB_PASSWORD set: " + (System.getenv("DB_PASSWORD") != null));
> ```
> `true` means it's set. It prints only whether it's set, never the password itself.
>
> ![The Run window showing DB_PASSWORD set: true](/images/database-passwords/env-var-check.png){.screenshot}

## Before you push

Search your whole project for the password: **Edit → Find → Find in Files** (**Cmd+Shift+F** / **Ctrl+Shift+F**), type your MySQL password. You should get **no results**.

## Stuck?

| Problem | Fix |
|---|---|
| `Access denied for user 'root'@'localhost' (using password: NO)` | The variable isn't set for this run configuration. Check the steps above, for the program you're running: look at the name next to the **▶** at the top. |
| It works for one class, but not another | Each `main` class has its own run configuration. Set `DB_PASSWORD` in that one too (or use the template tip above for new ones). |
| JDBC (`System.getenv`): `Access denied ... (using password: YES)` | The variable is set, but the value is wrong. Check for typos and spaces. |
| Spring Boot: `Access denied ... (using password: YES)` | Either the value is wrong, or `DB_PASSWORD` isn't set in this run configuration at all. When it's missing, Spring sends the text `${DB_PASSWORD}` itself as the password, so the message looks the same. Check the run configuration first. (The last line of the error says `Unable to determine Dialect without JDBC metadata`; `Access denied` is higher up.) |
| You already pushed a password | Tell your instructor. Replace it with `System.getenv("DB_PASSWORD")` or `${DB_PASSWORD}`, and commit. If it was a personal password, change that password. |
