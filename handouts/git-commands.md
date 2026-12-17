---
publish: true
title: Git Commands
section: "Git & GitHub"
order: 8
---

# Git Commands: From a New Folder to GitHub

Every Git button in IntelliJ runs a command. This page has the commands, next to the buttons you know. They work for any project: a Java app, your Spring APIs, or a folder of `.sql` files. (Workbook 5b pp. 44–74, 5c)

> [!TIP] The four you'll type most
> ```bash
> git status
> git add .
> git commit -m "Add product search"
> git push
> ```

| I want to... | Go to |
|---|---|
| put a project on GitHub for the first time | [Start a project](#start-a-project-once) |
| save my work | [Save your work](#save-your-work-every-time) |
| fix a bug on its own branch | [Work on a branch](#work-on-a-branch) |
| get a repo that's already on GitHub | [Copy a repo to your computer](#copy-a-repo-to-your-computer) |
| find a command | [All the commands](#all-the-commands) |

## The big picture

A change goes through three places on its way to GitHub:

```text
your files   ── git add ───▶   staged   ── git commit ───▶   your repo
(you edit)                    (picked)                  (on your computer)

your repo    ── git push ──▶   GitHub
```

It's like mailing a package: **add** puts things in the box, **commit** seals it and writes the label, and **push** sends it. A commit you haven't pushed is still only on your computer.

## Open a terminal in your project

In IntelliJ: **View → Tool Windows → Terminal** (**Option+F12** on a Mac, **Alt+F12** on Windows). It starts in your project's folder.

**Windows:** use **Git Bash**, not PowerShell ([one-time setup](/handouts/intellij-terminal-git-bash)).

Check where you are before your first command:

```bash
pwd
```

It should end in your project's name, like `workbook-8/northwind-api`. If it doesn't, go there: `cd ~/pluralsight/workbook-8/northwind-api`.

## Start a project (once)

For a project that isn't a repo yet, like a Spring project you just unzipped. (Did you check **Create Git repository** in IntelliJ's New Project window? Then skip step 1.)

**1. Make the folder a repo.**

```bash
git init
```

**2. See what Git sees.**

```bash
git status
```

Your files are in red, under **Untracked files**. That's new to Git: in your folder, but in no commit.

> [!WARNING] Look for target/ and .idea/ in the list
> Don't commit them: `target/` is the built app, and `.idea/` is your IntelliJ settings. Add both to a file named `.gitignore` in the project's top folder, one per line, and run `git status` again. They're gone from the list.

**3. Stage everything, and check.**

```bash
git add .
git status
```

The dot means "everything in this folder." The files are green now, under **Changes to be committed**.

**4. Commit.**

```bash
git commit -m "Initial commit"
```

**5. Make an empty repo on GitHub.** On [github.com](https://github.com){target="_blank"}: **+** → **New repository**. Use your project's name, choose **Public**, and leave the README, .gitignore and license **off**. Then **Create repository**.

**6. Connect and push.** GitHub shows these three lines under **"…or push an existing repository from the command line"**. Copy them from there, so the address is yours:

```bash
git remote add origin https://github.com/your-name/northwind-api.git
git branch -M main
git push -u origin main
```

| Line | What it does |
|---|---|
| `git remote add origin <url>` | Saves GitHub's address under the short name **origin** |
| `git branch -M main` | Names your branch `main` (it usually is already) |
| `git push -u origin main` | Sends your commits, and remembers where, so next time it's just `git push` |

**7.** Refresh the page on GitHub to see your files. Then add the link to the **class GitHub sheet**.

## Save your work (every time)

Each time one piece works:

```bash
git status
git add .
git commit -m "Add product search by name"
git push
```

Run `git status` first, so you know what the dot will pick up. To pick just one file, name it:

```bash
git add pom.xml
```

**Good messages** finish the sentence *"If applied, this commit will..."*: a capital letter, an instruction, no period.

| ✅ | ❌ |
|---|---|
| `Add product search by name` | `stuff` |
| `Fix 404 for a missing product` | `fixed it.` |

### Look before you commit

```bash
git diff
```

It shows the lines you changed but haven't staged: **green** with a `+` is new, **red** with a `-` is gone. Press **q** if it fills the window.

### Staged the wrong file?

```bash
git restore --staged pom.xml
```

It takes the file out of the next commit. Your changes stay in the file.

> [!CAUTION] Don't leave out --staged
> `git restore pom.xml`, without `--staged`, **throws away your changes** to that file. There's no undo.

## Work on a branch

One branch for each bug or feature, so `main` always works. This is [StagePass](/handouts/stagepass)'s Step 4, as commands:

```bash
git switch main
git switch -c bug-01
```

`-c` means **create**: make the branch and move to it. Now fix the bug, run the app, and test it. Then commit:

```bash
git add .
git commit -m "Fix BUG-01: return 201 Created from POST"
```

Bring it into `main`, and push:

```bash
git switch main
git merge bug-01
git push
```

You always merge **into** the branch you're on, so switch to `main` first. Not sure where you are? `git branch` lists your branches, with a `*` next to the one you're on.

> [!NOTE] git checkout does the same job
> The workbook and many websites use the older command: `git checkout main` is `git switch main`, and `git checkout -b bug-01` is `git switch -c bug-01`.

## Copy a repo to your computer

For a repo that's on GitHub but not on your computer. On GitHub: **Code** → **HTTPS** → copy the address. Then go to the folder you want it **in**:

```bash
cd ~/pluralsight/workbook-8
git clone https://github.com/your-name/northwind-api.git
```

It makes a `northwind-api` folder, already a repo and already connected. Open that folder in IntelliJ.

Already have the repo, and GitHub has something new? Bring it down:

```bash
git pull
```

## All the commands

| Command | What it does | In IntelliJ |
|---|---|---|
| `git init` | Makes this folder a repo (once) | **VCS → Create Git Repository** |
| `git status` | Shows what changed and what's staged | the **Commit** window's file list |
| `git add .` | Stages everything | check all the files (or **+**) |
| `git add file` | Stages one file | check that file (or **+**) |
| `git restore --staged file` | Unstages a file, and keeps your changes | uncheck it (or **−**) |
| `git diff` | Shows the lines you changed | double-click a file in the **Commit** window |
| `git commit -m "Message"` | Saves the staged files as a commit | the message box and **Commit** |
| `git log --oneline` | Lists the commits, newest first (**q** to leave) | **Git → Log** |
| `git remote add origin <url>` | Connects your repo to GitHub (once) | **Git → Manage Remotes** |
| `git remote -v` | Shows the GitHub address it's connected to | **Git → Manage Remotes** |
| `git push` | Sends your commits to GitHub | **Git → Push** |
| `git pull` | Brings down GitHub's new commits | **Git → Update Project** |
| `git clone <url>` | Copies a repo from GitHub to your computer | **Clone Repository** |
| `git branch` | Lists your branches | **Git → Branches** |
| `git switch name` | Moves to a branch | the branch → **Checkout** |
| `git switch -c name` | Makes a branch and moves to it | **Git → New Branch** |
| `git merge name` | Brings that branch into the one you're on | the branch → **Merge** |
| `git branch -d name` | Deletes a branch you've merged | the branch → **Delete** |

**Mix them as you like.** Commit in IntelliJ and push with a command, or the other way around: it's the same repo.

Want to practice? The [Git Command Line](/handouts/git-command-line-exercise) exercise goes through the main ones, one step at a time.

## Stuck?

| What you see | Fix |
|---|---|
| `fatal: not a git repository` | You're in the wrong folder: `pwd`, then `cd` to your project. Or the project isn't a repo yet: `git init`. |
| `nothing to commit, working tree clean` | Everything is committed. Expected a change? Save the file, then `git status`. |
| `nothing added to commit but untracked files present` | You skipped `git add .` |
| A screen full of text opens after `git commit` | You left off `-m "..."`. Type `:q!` and press **Enter**, then commit again with a message. |
| A screen full of text opens after `git merge` | Git wants a message for the merge, and it already wrote one. Type `:wq` and press **Enter** to keep it. |
| `error: remote origin already exists` | It's already connected. Check the address with `git remote -v`, then push. |
| `error: src refspec main does not match any` | There's no commit yet. Commit first, then push. |
| `! [rejected]` | GitHub has a commit you don't. See [Push Rejected](/handouts/push-rejected). |
| `CONFLICT` after `git merge` or `git pull` | Both sides changed the same lines. Ask your instructor. To go back to before the merge: `git merge --abort`. |
| `Your local changes ... would be overwritten` | Commit what you changed, then switch branches again. |
| `git push` asks for a **username** and **password** | GitHub doesn't take your account password here. Press **Ctrl+C**, and use **Git → Push…** in IntelliJ. |
| `Author identity unknown` or `Please tell me who you are` | Do Step 1 of [Git & GitHub Setup](/handouts/git-github-setup). |

**Next:** broke something that used to work? See [Working Code Back](/handouts/get-working-code-back).
