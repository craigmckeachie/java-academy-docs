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
├── basic-queries.sql
├── aggregates-and-grouping.sql
├── joins.sql
└── insert-update-delete.sql
```

The workbook suggests a file per question, or a repo per exercise uploaded on GitHub's website. We're doing one file per exercise in one repo: it's quicker, and there's only one repo to commit.

It isn't a Java project, so the setup is a little different. **Part 1** (Monday) saves your files from Workbench. **Part 2** (Tuesday) makes the folder a Git repo and puts it on GitHub, all with **Git commands** on the command line.

## Part 1: Save your files (Monday)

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

Don't commit anything yet. Tuesday you make the repo with Git commands.

## Part 2: Make the repo and put it on GitHub, with commands (Tuesday)

You've used Git through IntelliJ's buttons for weeks. Each button runs a **Git command** for you. Today you type the commands yourself, in the command line. **From now on, `sql-exercises` is done this way.** Your Java projects stay in IntelliJ.

| Command | What it does | IntelliJ does the same with |
|---|---|---|
| `git status` | Shows what changed, and what's ready to commit | the **Commit** window's file list |
| `git add file.sql` | Picks a file for the next commit | checking a file's box |
| `git commit -m "Message"` | Saves the picked files as a commit, with a message | **Commit** |
| `git push` | Sends your commits to GitHub | **Push** |
| `git log --oneline` | Lists the commits, newest first | the **Git → Log** tab |

Two more commands, used once per repo:

| Command | What it does |
|---|---|
| `git init -b main` | Makes this folder a Git repo, with a branch named `main` |
| `git remote add origin <url>` | Tells your repo where its GitHub copy lives |

> [!NOTE] Already set it up on Monday?
> - **With IntelliJ (Share Project on GitHub):** skip to [Commit as you go](#commit-as-you-go).
> - **By uploading files on GitHub's website:** on GitHub, open that repo's **Settings**, rename it `sql-exercises-old`, and follow the steps below.

### Make the folder a repo

- [ ] Save both files from Workbench: `basic-queries.sql` and `aggregates-and-grouping.sql`.
- [ ] Open the command line (Terminal or Git Bash) and go to the folder: `cd ~/pluralsight/workbook-7/sql-exercises`
- [ ] `pwd`: it ends in `sql-exercises`. `ls`: your two `.sql` files.
- [ ] `git status`. You get `fatal: not a git repository`. That's expected: Git doesn't know this folder yet.
- [ ] `git init -b main`. It says `Initialized empty Git repository`.
- [ ] `git status` again. Both files are listed in **red**, under **Untracked files**: Git sees them, but they aren't in a commit yet.

### Your first commit

- [ ] `git add basic-queries.sql`
- [ ] `git status`. That file is **green** now, under **Changes to be committed**. The other is still red.
- [ ] `git add aggregates-and-grouping.sql`, then `git status`: both green.
- [ ] `git commit -m "Add basic and aggregate queries"`
- [ ] `git log --oneline`: your commit. (If it fills the window and shows `:` at the bottom, press **q** to get back.)

The commit is only on your computer so far.

### Put it on GitHub

- [ ] On [github.com](https://github.com){target="_blank"}: **+** (top right) → **New repository**.
- [ ] Name it **`sql-exercises`**. Choose **Public**. Leave everything else **off**: no README, no .gitignore, no license. The repo has to be empty. Click **Create repository**.
- [ ] GitHub shows a page of commands. Find **"…or push an existing repository from the command line"**, click its **copy** button, paste the three lines into the command line, and press **Enter**:
  ```bash
  git remote add origin https://github.com/your-name/sql-exercises.git
  git branch -M main
  git push -u origin main
  ```
  (Your copy has your GitHub name in the address.)
- [ ] **Windows:** the first push opens a browser window to sign in to GitHub. Sign in, and the push finishes. **Mac:** if it asks for a **username** and **password**, see [Stuck?](#stuck).
- [ ] Refresh the repo on GitHub: your two files and your commit are there.
- [ ] Add the repo link to the **class GitHub sheet**.

`-u origin main` tells Git to remember where to push. From now on, plain `git push` is enough.

### Commit as you go

For every commit from now on:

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
| `fatal: not a git repository` | Before `git init`, that's expected. After it, you're in the wrong folder: `cd ~/pluralsight/workbook-7/sql-exercises`, then `pwd`. |
| `nothing to commit, working tree clean` | Everything is already committed, or you didn't save in Workbench. Save, then `git status`. |
| `git status` lists `.idea/` | Don't add it. Do the one-time [Ignore IntelliJ Files](/handouts/git-ignore-idea) setup. |
| `git push` asks for a **username** and **password** | GitHub doesn't accept your account password here. Press **Ctrl+C**. In IntelliJ: **File → Open…** the `sql-exercises` folder, then **Git → Push** (IntelliJ signs in for you). Tell your instructor. |
| `error: remote origin already exists` | You ran `git remote add` twice. That's fine: go on to `git push -u origin main`. |
| `error: src refspec main does not match any` | No commit yet. Do [Your first commit](#your-first-commit), then push again. |
| `! [rejected] ... (fetch first)` | The GitHub repo wasn't empty (a README was added). On GitHub, open its **Settings** and rename it `sql-exercises-old`. Make a new, empty `sql-exercises`, then run `git push -u origin main` again. |
| A screen full of text opens after `git commit` | You left off `-m "..."`, and Git opened a text editor. Type `:q!` and press **Enter** to leave it, then run the commit again with `-m "Your message"`. |
| `Please tell me who you are` | Git needs your name and email once. Ask your instructor, or use the commands in the message with your GitHub email. |
| Something else | Screenshot the whole window and post it in the class chat, or bring it to the [Help Desk](/handouts/help-desk). |
