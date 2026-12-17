---
publish: true
title: "Git Command Line"
section: "Exercises & Workshops"
order: 3
group: Week 9
---

# Git on the Command Line

You've used Git through IntelliJ's buttons for weeks. **Every button runs a Git command for you.** Today you type the commands yourself, and watch IntelliJ show the result. Some steps you do in IntelliJ first, then with the command, so you see that they're the same thing.

**We do this together, one step at a time.** Your instructor goes first, and you do the same in your own folder.

> [!CAUTION] Instructor only: watch, don't type
> Red boxes like this are your instructor's steps. **Just watch.** Then do the steps below the box.

At the end of each step: **done?** React 👍 in chat. **Stuck?** React 🆘. Missed class? Skip the red boxes and do the rest on your own.

You use your [SQL exercises](/handouts/sql-exercises-repo) folder. It isn't a repo yet, so you make it one, commit your files, and put it on GitHub, all with commands. **From now on, `sql-exercises` is committed this way.** Your Java projects stay in IntelliJ.

## The commands

| IntelliJ | Command | What it does |
|---|---|---|
| **VCS → Create Git Repository** | `git init` | Makes this folder a Git repo (once per repo) |
| the **Commit** window's file list | `git status` | Shows what changed, and what's ready to commit |
| **Stage** (the **+** next to a file) | `git add file.sql` | Picks a file for the next commit |
| the message box and **Commit** | `git commit -m "Message"` | Saves the picked files as a commit, with a message |
| the **Git → Log** tab | `git log --oneline` | Lists the commits, newest first |
| **Git → Publish to GitHub** (older versions: **Share Project on GitHub**) | Steps 6 and 7 together | Makes the GitHub repo, connects it, and pushes, in one go |
| **Git → Manage Remotes** | `git remote add origin <url>` | Tells your repo where its GitHub copy lives (once per repo) |
| **Git → Push** | `git push` | Sends your commits to GitHub |

Branches, cloning and the rest: [Git Commands](/handouts/git-commands).

## Before you start

- [ ] Both files are saved from Workbench, in `pluralsight/workbook-7/sql-exercises`: `basic-queries.sql` and `aggregates-and-grouping.sql`.
- [ ] Nothing is committed yet. (Already made a `sql-exercises` repo some other way? See the note at the end of [Stuck?](#stuck).)

## Step 1: Open the folder in IntelliJ

- [ ] One time: turn on [Show the Staging Area](/handouts/intellij-staging-area) (**Settings → Version Control → Git → Enable staging area**). Then IntelliJ's Commit window shows your files the same way `git status` does.
- [ ] IntelliJ: **File → Open…**, pick the **`sql-exercises`** folder, and click **Open**. If it asks, click **Trust Project**.
- [ ] Your two `.sql` files are in the **Project** panel. (IntelliJ can open any folder, not just Java projects.)
- [ ] **Windows, one time:** make IntelliJ's terminal use Git Bash instead of PowerShell: **Settings → Tools → Terminal → Shell path: Git Bash** ([steps](/handouts/intellij-terminal-git-bash)). **Mac:** nothing to do.
- [ ] Open IntelliJ's terminal: **View → Tool Windows → Terminal** (**Option+F12** / **Alt+F12**). It opens **in this folder** already. On Windows, the prompt ends in `$`, not `PS ...>`.
- [ ] Type `pwd`: it ends in `sql-exercises`. Type `ls`: your two `.sql` files (and maybe `.idea`, IntelliJ's settings folder).

> [!TIP] Terminal or Git Bash?
> IntelliJ's terminal is the easiest: it starts in your project folder. The Terminal app (Mac) or Git Bash (Windows) work too: first `cd ~/pluralsight/workbook-7/sql-exercises`.

**Done?** 👍 in chat. **Stuck?** 🆘.

## Step 2: Make the folder a repo

Until now, **IntelliJ made the repo for you.** **Publish to GitHub** (older versions: **Share Project on GitHub**) and **VCS → Create Git Repository…** (in the newer menus **☰ → VCS**) both run `git init` behind the scenes.

> [!CAUTION] Instructor only: watch, don't type
> 1. **VCS → Create Git Repository…** makes the repo the IntelliJ way. `git status` sees it: `No commits yet`.
> 2. `ls -a` shows hidden files: a folder named **`.git`**. **That folder is the repo.** Every commit lives in it.
> 3. Delete `.git`, and `git status` says `fatal: not a git repository`. The `.sql` files are fine, but Git has forgotten the folder.
>
> **Never delete `.git` yourself:** it throws away every commit, with no undo.

Now you make the repo with the command. Don't click the menu item.

- [ ] `git status`. You get `fatal: not a git repository`. That's expected: Git doesn't know this folder yet.
- [ ] `git init`. It says `Initialized empty Git repository`.
- [ ] `ls -a` (show hidden files too). There's a new folder, **`.git`**. **That folder is the repo:** every commit you make lives in it.
- [ ] **Look at IntelliJ:** your file names turn **red** (Git sees them, but they aren't in a commit), and a **Git** tool window appears. If a box says **Unregistered VCS root detected**, click **Add root**.

**Done?** 👍 in chat. **Stuck?** 🆘.

## Step 3: See what changed

**In IntelliJ:** open the **Commit** window (**Cmd+K** / **Ctrl+K**). Your two files are under **Unversioned Files**.

- [ ] `git status`. The same two files, in **red**, under **Untracked files**.
- [ ] Is `.idea/` in the list too? **Don't add it.** Do the one-time [Ignore IntelliJ Files](/handouts/git-ignore-idea) setup (two commands), then `git status` again: `.idea/` is gone.

**Done?** 👍 in chat. **Stuck?** 🆘.

## Step 4: Stage and unstage in IntelliJ

Picking the files for the next commit is called **staging**. Do it in IntelliJ, and watch `git status` see it.

- [ ] In the Commit window, point at `basic-queries.sql` and click **+** (or right-click it → **Stage**). It moves up to **Staged**.
- [ ] `git status`. `basic-queries.sql` is **green**, under **Changes to be committed**. The other is still red, under **Untracked files**. Same repo, same answer.
- [ ] Back in IntelliJ, point at `basic-queries.sql` under **Staged** and click **−** (or right-click → **Unstage**). It moves back down.
- [ ] `git status`. Both files are red again.

**Done?** 👍 in chat. **Stuck?** 🆘.

## Step 5: Two commits, one each way

You make two commits: `basic-queries.sql` in IntelliJ, then `aggregates-and-grouping.sql` with commands.

**In IntelliJ:**

- [ ] In the Commit window, click **+** on `basic-queries.sql`. It's under **Staged**.
- [ ] Type the message `Add basic queries`, and click **Commit**.
- [ ] `git status`. Only `aggregates-and-grouping.sql` is left, in red.
- [ ] `git log --oneline`. One commit: the one IntelliJ made. (If it fills the window and shows `:` at the bottom, press **q** to get back.)

**With commands:**

- [ ] `git add aggregates-and-grouping.sql`
- [ ] `git status`. That file is **green**, under **Changes to be committed**.
- [ ] **Look at IntelliJ:** it's under **Staged** in the Commit window. (If it hasn't moved yet, click inside the Commit window.)
- [ ] `git commit -m "Add aggregate and grouping queries"`
- [ ] `git status`: `nothing to commit, working tree clean`.
- [ ] `git log --oneline`: **two** commits, newest first.
- [ ] **Look at IntelliJ:** the Commit window is empty, and **Git → Log** (**Cmd+9** / **Alt+9**, then **Log**) shows the same two commits.

`git add` is the **+**, and `git commit -m` is the message box and the **Commit** button. Git can't tell which commit came from where. Both are only on your computer so far.

**Done?** 👍 in chat. **Stuck?** 🆘.

## Step 6: Make an empty repo on GitHub

> [!CAUTION] Instructor only: watch, don't type
> In IntelliJ, Steps 6 and 7 are one menu item: **Git → Publish to GitHub** (older versions: **Git → GitHub → Share Project on GitHub**). It makes the GitHub repo, connects your folder to it, and pushes. That's how your Java projects got onto GitHub. Your instructor opens it, then clicks **Cancel**: today you do each part yourself.

- [ ] On [github.com](https://github.com){target="_blank"}: **+** (top right) → **New repository**.
- [ ] Name it **`sql-exercises`**. Choose **Public**. Leave everything else **off**: no README, no .gitignore, no license. The repo has to be empty. Click **Create repository**.

GitHub shows a page of commands. Keep it open.

**Done?** 👍 in chat. **Stuck?** 🆘.

## Step 7: Connect and push

> [!CAUTION] Instructor only: watch, don't type
> Publish to GitHub did this step in two parts. **Git → Manage Remotes…** connects the folder to GitHub, and **Git → Push…** (**Cmd+Shift+K** / **Ctrl+Shift+K**) sends your commits. Your instructor opens each one, then clicks **Cancel**: you do both with commands.

- [ ] On GitHub's page, find **"…or push an existing repository from the command line"**. Click its **copy** button, paste the three lines into the terminal, and press **Enter**:
  ```bash
  git remote add origin https://github.com/your-name/sql-exercises.git
  git branch -M main
  git push -u origin main
  ```
  (Your copy has your GitHub name in the address.)
- [ ] **Windows:** the first push may open a browser window to sign in to GitHub. Sign in, and the push finishes. **Mac:** if it asks for a **username** and **password**, see [Stuck?](#stuck).
- [ ] Refresh the repo on GitHub: your two files and both commits are there.
- [ ] **Look at IntelliJ:** open **Git → Manage Remotes…**: `origin` is listed, with your GitHub address. Click **Cancel**.
- [ ] Add the repo link to the **class GitHub sheet**.

`-u origin main` tells Git to remember where to push. From now on, plain `git push` is enough.

**Done?** 👍 in chat. **Stuck?** 🆘.

## Commit as you go

For every commit from now on, in the `sql-exercises` folder:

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
| `git status` lists `.idea/` | Don't add it. Do the one-time [Ignore IntelliJ Files](/handouts/git-ignore-idea) setup. |
| The terminal prompt starts with `PS`, or `ls -a` gives an error | That's PowerShell. Switch to [Git Bash](/handouts/intellij-terminal-git-bash), then close the terminal tab and open a new one. |
| The Commit window has checkboxes, no **Staged** group | Turn on [Show the Staging Area](/handouts/intellij-staging-area). |
| `git status` says `On branch master` | Your Git setup is missing one line. It's fine for today: GitHub's three lines in Step 7 rename it to `main`. Later, run `git config --global init.defaultBranch main`. |
| `nothing to commit, working tree clean` | Everything is already committed, or you didn't save in Workbench. Save, then `git status`. |
| `git push` asks for a **username** and **password** | GitHub doesn't accept your account password here. Press **Ctrl+C**, then use **Git → Push…** in IntelliJ (IntelliJ signs in for you). Tell your instructor. |
| `error: remote origin already exists` | You ran `git remote add` twice. That's fine: go on to `git push -u origin main`. |
| `error: src refspec main does not match any` | No commit yet. Do [Step 5](#step-5-two-commits-one-each-way), then push again. |
| `! [rejected] ... (fetch first)` | The GitHub repo wasn't empty (a README was added). On GitHub, open its **Settings** and rename it `sql-exercises-old`. Make a new, empty `sql-exercises`, then run `git push -u origin main` again. |
| A screen full of text opens after `git commit` | You left off `-m "..."`, and Git opened a text editor. Type `:q!` and press **Enter** to leave it, then run the commit again with `-m "Your message"`. |
| `Please tell me who you are` | Git needs your name and email once. Ask your instructor, or use the commands in the message with your GitHub email. |
| Something else | Screenshot the whole window and post it in the class chat, or bring it to the [Help Desk](/handouts/help-desk). |

> [!NOTE] Already made a `sql-exercises` repo another way?
> - **With IntelliJ (Publish to GitHub, or Share Project on GitHub):** your repo is set up. Do Steps 3–4, commit your next file with commands, then `git push`, and use [Commit as you go](#commit-as-you-go).
> - **By uploading files on GitHub's website:** on GitHub, open that repo's **Settings**, rename it `sql-exercises-old`, and start at Step 1.
