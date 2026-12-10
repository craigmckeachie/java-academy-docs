---
publish: true
title: "MangoMusic (Optional)"
section: "Exercises & Workshops"
order: 4
group: Week 9
---

# Workshop: MangoMusic (Optional)

**MangoMusic** (Workshop 7w) is a music app that's already built, and mostly works. Your job is the one most developers do every day: open someone else's code, find what's broken, and fix it. It uses everything from this week: SQL, JDBC, and the PreparedStatement.

> [!NOTE] Optional
> We're not doing MangoMusic in class. Next week's StagePass workshop practices the same skill, finding and fixing bugs in someone else's code, in Spring Boot, like Capstone 3. Want more JDBC practice first? Do it on your own.

**Time:** about 25 minutes of setup, then about 2 hours. The table below says where to start.

| Ticket | Workshop page | Order |
|---|---|---|
| Setup | p. 3 | First |
| **Bug #2**: View Artist Albums (Critical) | p. 6 | First: the quick win |
| **Bug #5**: Find Albums by Genre, SQL injection (Critical) | p. 7 | Next |
| **Bug #3**: User Search, parameter binding (Medium) | p. 6 | Next |
| Bugs #4, #1, #6 | pp. 6–7 | Optional, in that order |
| Feature #1: Album Performance Leaderboard | p. 8 | Optional, after the bugs |
| Features #2–#4, Bonus #1–#2 | pp. 8–11 | Skip for now. |

## Setup (about 25 minutes)

- [ ] Download **`mangomusic-cli-broken.zip`** from the Week 9 materials in Brightspace and unzip it into your `workbook-7` folder.
- [ ] In IntelliJ: **File → Open…**, pick the **`mangomusic-cli-broken`** folder, and wait for Maven to finish.
- [ ] **Create the database from the command line**, the same way you loaded Northwind on Monday ([how](/handouts/mysql-workbench#run-the-northwind-script-from-the-command-line)). The script is `db/mangomusic_dbdump.sql` (15 MB), too big to open in Workbench. Open Terminal (Mac) or Git Bash (Windows), `cd` into the project's `db` folder, and run:

    | Mac (Terminal) | Windows (Git Bash) |
    |---|---|
    | `/usr/local/mysql/bin/mysql -u root -p < mangomusic_dbdump.sql` | `"/c/Program Files/MySQL/MySQL Server "*/bin/mysql.exe -u root -p < mangomusic_dbdump.sql` |

    When it asks for a password, type the **MySQL root password**: the one you made when you installed MySQL Server, **not** your computer's login password (nothing shows while you type). No output means it worked. Then in Workbench, click the refresh icon by **SCHEMAS**: `mangomusic` appears.
- [ ] **The password.** The workshop says to type your password into `application.properties`. **Don't.** In `config/DatabaseConfig.java`, change one line:
  ```java
  dataSource.setPassword(props.getProperty("db.password"));
  ```
  to:
  ```java
  dataSource.setPassword(System.getenv("DB_PASSWORD"));
  ```
  Then set `DB_PASSWORD` in `Main`'s run configuration ([how](/handouts/database-passwords#set-the-variable-in-intellij)).
- [ ] Run **`Main`**. The home menu appears. Click through the menus once.
- [ ] Put it on GitHub before you change anything else: **Git → GitHub → Share Project on GitHub** (public), first commit `Add MangoMusic starter`.

**Check:** the app starts at the home menu, with no connection error.

## How to work a bug (p. 4)

1. **Read the whole ticket** first.
2. **Make the bug happen**: use the menu the ticket names, and see it break.
3. **Find the class and method** the ticket names.
4. **Read the error message.** A `SQLException` usually says exactly what's wrong.
5. **Compare the Java with the real tables** in Workbench: column names, types.
6. **Fix it**, then **make the bug happen again**: it shouldn't.
7. **Commit**, one commit per bug: `Fix artist albums column name`.

## The first three bugs: where to look

These point you in a direction. The fix is yours.

**Bug #2, View Artist Albums** (`AlbumDao.getAlbumsByArtist()`). Read the exception's message: which column can't it find? Now look at the `SELECT`: what name does that column have **there**? (Hint: look for `as`.)

**Bug #5, Find Albums by Genre** (`AlbumDao.getAlbumsByGenre()`). Find the `+` that glues the user's text into the SQL. You fixed exactly this in Wednesday's [SafeSearchDemo](https://github.com/craigmckeachie/java-academy-demos/blob/main/src/main/java/com/pluralsight/workbook7a/preparedstatements/solutions/SafeSearchDemo.java): a `?`, a `PreparedStatement`, and a setter. Test it: a normal genre like `rock` or `jazz` works, and `rock' OR '1'='1` finds nothing.

**Bug #3, User Search** (`UserDao.searchUsers()`). Count the `?`s in the SQL. Then read each `setString` line carefully: which `?` does each one fill?

## Stuck?

| What you see | Fix |
|---|---|
| `Access denied ... (using password: NO)` | `DB_PASSWORD` isn't set in **`Main`**'s run configuration, or `DatabaseConfig` still reads `db.password`. |
| `Unknown database 'mangomusic'` | The database script didn't finish. Run it again (or use the command line above). |
| Maven errors, red imports everywhere | Wait for Maven to finish, then click the Maven reload icon. |
| The dump takes forever in Workbench | Use the command line above. |
| Something else | Screenshot the whole window and post it in the class chat, or bring it to the [Help Desk](/handouts/help-desk). |
