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

Do this once for each program you run (each run configuration has its own variables).

1. Run the program once, so IntelliJ creates its run configuration. It's fine if it fails to connect.
2. Choose **Run → Edit Configurations…**, and select your program on the left.
3. Find **Environment variables**. If you don't see it, click **Modify options → Environment variables**.
4. Type:
   ```
   DB_PASSWORD=your-mysql-password
   ```
   Put your real MySQL password after the `=`.
5. Leave **Store as project file** unticked. Ticking it saves the configuration, password included, into your project, where it would get committed.
6. Click **OK**, and run the program again.

## Before you push

Search your whole project for the password: **Edit → Find → Find in Files** (**Cmd+Shift+F** / **Ctrl+Shift+F**), type your MySQL password. You should get **no results**.

## Stuck?

| Problem | Fix |
|---|---|
| `Access denied for user 'root'@'localhost' (using password: NO)` | The variable isn't set for this run configuration. Check the steps above, for the program you're running. |
| `Could not resolve placeholder 'DB_PASSWORD'` (Spring Boot) | The same: set `DB_PASSWORD` in this program's run configuration. |
| `Access denied ... (using password: YES)` | The variable is set, but the value is wrong. Check for typos and spaces. |
| You already pushed a password | Tell your instructor. Replace it with `System.getenv("DB_PASSWORD")` or `${DB_PASSWORD}`, and commit. If it was a personal password, change that password. |
