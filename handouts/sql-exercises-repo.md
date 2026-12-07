---
publish: true
title: SQL Exercises Repo
section: "Exercises & Workshops"
order: 2
group: Week 9
---

# Your SQL Exercises Repo

This week's SQL exercises all go in **one repository**, `sql-exercises`, with **one `.sql` file per exercise**:

```
sql-exercises/
├── README.md
├── basic-queries.sql
├── aggregates-and-grouping.sql
├── joins.sql
└── insert-update-delete.sql
```

The workbook suggests a file per question, or a repo per exercise uploaded on GitHub's website. We're doing one file per exercise in one repo: it's quicker, and you commit the way you always do.

It isn't a Java project, so the setup is a little different. **Part 1** (Monday) uses Workbench and IntelliJ. **Part 2** (Tuesday) commits with Git commands on the command line.

## Part 1: Set up the repo (Monday, about 10 minutes)

### Save your first file from Workbench, in a new folder

- [ ] In Workbench, open a new query tab, and type the top of your first file:
  ```sql
  -- Basic Queries (Workbook 7a, p. 50)
  USE northwind;
  ```
- [ ] **Cmd+S** / **Ctrl+S**. In the Save window, go to your `pluralsight` class folder.
- [ ] No `workbook-7` folder yet? Click **New Folder**, name it `workbook-7`, and open it.
- [ ] Click **New Folder** again, name it **`sql-exercises`**, and open it.
- [ ] Name the file **`basic-queries.sql`** and click **Save**.

**Check:** the file is in `pluralsight/workbook-7/sql-exercises`.

From now on, **Cmd+S** / **Ctrl+S** saves it again (the dot on the tab means unsaved changes). Each new exercise is a new tab, saved as its own file in the same folder. ([How to lay out a file](/handouts/mysql-workbench#_8-save-your-queries).)

### Open the folder in IntelliJ, and put it on GitHub

- [ ] In IntelliJ: **File → Open…**, pick the **`sql-exercises`** folder (the folder, not a file in it), and click **Open**. Choose **This Window** or **New Window**, either is fine. If IntelliJ asks whether to trust the project, click **Trust Project**.
- [ ] Add a `README.md`: right-click `sql-exercises` in the **Project** window → **New → File** → `README.md`. One line is enough for now: `# SQL Exercises` and a sentence on what's in the repo.
- [ ] **Git → GitHub → Share Project on GitHub** (on some versions: **VCS → Share Project on GitHub**). Uncheck **Private**, so the repo is **public**. Click **Share**.
- [ ] IntelliJ asks which files go in the first commit. Check **`basic-queries.sql`** and **`README.md`**. If you see anything in a **`.idea`** folder, leave it **unchecked** (and see [Ignore IntelliJ Files](/handouts/git-ignore-idea)). Commit message: `Add basic queries`. Click **Add**.
- [ ] Open the repo on GitHub (IntelliJ shows a link). Add the link to the **class GitHub sheet**.

**Check:** on GitHub you see `basic-queries.sql` and `README.md`, and no `.idea` folder.

### Commit as you go (Monday)

Write your queries in **Workbench**, save the file, then commit in **IntelliJ** as usual (**Cmd+K** / **Ctrl+K**, then **Commit and Push**). IntelliJ notices the changes because the file is in the folder it has open.

> [!TIP] Workbench writes, IntelliJ commits
> Keep both open. Workbench is where you write and run SQL. IntelliJ (and tomorrow the command line) is where you commit. If IntelliJ doesn't show your change, save in Workbench first.

## Part 2: Commit with Git commands (Tuesday)

You've committed with IntelliJ's buttons for weeks. Each button runs a **Git command** for you. Today you type the commands yourself, in the command line. **From now on, commit `sql-exercises` this way.** Your Java projects stay in IntelliJ.

| Command | What it does | IntelliJ does the same with |
|---|---|---|
| `git status` | Shows what changed, and what's ready to commit | the **Commit** window's file list |
| `git add file.sql` | Picks a file for the next commit | checking a file's box |
| `git commit -m "Message"` | Saves the picked files as a commit, with a message | **Commit** |
| `git push` | Sends your commits to GitHub | **Push** |
| `git log --oneline` | Lists the commits, newest first | the **Git → Log** tab |

### Steps

Save `aggregates-and-grouping.sql` from Workbench first, and **don't commit it in IntelliJ**: it's your practice file.

- [ ] Open the command line (Terminal or Git Bash) and go to the repo: `cd ~/pluralsight/workbook-7/sql-exercises`
- [ ] `pwd`: it ends in `sql-exercises`.
- [ ] `git status`. Your new file is listed in **red**, under **Untracked files**: Git sees it, but it isn't in a commit yet.
- [ ] `git add aggregates-and-grouping.sql`
- [ ] `git status` again. The file is **green** now, under **Changes to be committed**.
- [ ] `git commit -m "Add aggregate queries"`
- [ ] `git push`
- [ ] Refresh the repo on GitHub: the file and your commit are there.
- [ ] `git log --oneline`: your commits, newest at the top. (If it fills the window and shows `:` at the bottom, press **q** to get back.)

The rhythm, for every commit from now on:

```bash
git status
git add joins.sql
git commit -m "Add join queries 1-3"
git push
```

Changed more than one file? `git add .` picks every changed file in this folder. Run `git status` first, so you know what "every" means.

> [!NOTE] Commit messages
> Same rules as always: Sentence case, says what the commit does, no period. `Add join queries 1-3`, `Fix the seafood query`.

## Stuck?

| What you see | Fix |
|---|---|
| `fatal: not a git repository` | You're in the wrong folder. `cd ~/pluralsight/workbook-7/sql-exercises`, then `pwd`. |
| `nothing to commit, working tree clean` | Everything is already committed, or you didn't save in Workbench. Save, then `git status`. |
| `git status` lists `.idea/` | Don't add it. Do the one-time [Ignore IntelliJ Files](/handouts/git-ignore-idea) setup. |
| `git push` asks for a **username** and **password** | GitHub doesn't accept your account password here. Push from IntelliJ this time (**Git → Push**) and tell your instructor. |
| A screen full of text opens after `git commit` | You left off `-m "..."`, and Git opened a text editor. Type `:q!` and press **Enter** to leave it, then run the commit again with `-m "Your message"`. |
| `Please tell me who you are` | Git needs your name and email once. Ask your instructor, or use the commands in the message with your GitHub email. |
| IntelliJ shows no changes after you save | Make sure IntelliJ opened the **`sql-exercises`** folder, and the file is saved inside it. |
| Something else | Screenshot the whole window and post it in the class chat, or bring it to the [Help Desk](/handouts/help-desk). |
