---
publish: true
title: "Command Line: Practice"
section: "Exercises & Workshops"
order: 1
group: Week 9
---

# Exercise: Files and Folders on the Command Line

The **command line** is a window where you type commands instead of clicking. Developers use it every day, and on Tuesday you'll use it to commit your SQL work with Git. Today is only about **moving around and working with files and folders**. No Git yet.

**Time:** about 30 minutes. Check off each step as you go. At the end you find the `sql-exercises` folder you made this afternoon, from the command line.

## Open the command line

| Mac | Windows |
|---|---|
| **Terminal**: press **Cmd+Space**, type `Terminal`, press **Enter**. | **Git Bash**: press the **Windows key**, type `Git Bash`, press **Enter**. (It came with Git. Use it, not Command Prompt or PowerShell, so your commands match the Mac ones.) |

You'll see a **prompt**: a line ending in `$` (or `%` on a Mac). It's waiting for a command. Type one, press **Enter**, and it runs.

> [!TIP] Three keys that save typing
> - **Tab** finishes a folder or file name: type `cd pl` and press **Tab**.
> - **↑** brings back the command you ran before.
> - `clear` empties the window when it gets crowded.

## The commands

| Command | Say it | What it does |
|---|---|---|
| `pwd` | print working directory | Shows the folder you're in right now. |
| `ls` | list | Lists what's in this folder. |
| `cd folder` | change directory | Goes into a folder. `cd ..` goes up one. `cd ~` goes home. |
| `mkdir folder` | make directory | Makes a new folder. |
| `touch file.txt` | touch | Makes a new, empty file. |
| `cp from to` | copy | Copies a file. |
| `mv from to` | move | Moves **or renames** a file. |
| `rm file.txt` | remove | Deletes a file. **There's no Trash: it's gone.** |
| `rmdir folder` | remove directory | Deletes an **empty** folder. |

**Folder** and **directory** mean the same thing.

## Step 1: Where am I?

- [ ] Type `pwd` and press **Enter**. It prints your **home folder**, something like `/Users/ana` (Mac) or `/c/Users/ana` (Git Bash).
- [ ] Type `ls`. You see the same folders as in Finder or File Explorer: `Desktop`, `Documents`, `Downloads`...
- [ ] Go into your class folder: `cd pluralsight` (use **Tab**). Then `pwd` again.
- [ ] `ls`: your `workbook-` folders are here.

**Check:** `pwd` ends in `/pluralsight`. (Keep your class work somewhere else? Use that folder instead, here and below.)

## Step 2: Make a practice folder

- [ ] `mkdir command-line-practice`
- [ ] `cd command-line-practice`
- [ ] `mkdir recipes`, then `mkdir recipes/desserts`
- [ ] `ls`, then `ls recipes`

**Check:** `ls recipes` shows `desserts`.

> [!TIP] See it in a window
> `open .` (Mac) or `explorer .` (Git Bash) opens **this** folder in Finder or File Explorer. The `.` means "the folder I'm in." Leave the window open next to the command line, and watch it change as you work.

## Step 3: Make files

- [ ] `cd recipes`
- [ ] `touch pancakes.txt tacos.txt`
- [ ] `touch desserts/brownies.txt`
- [ ] `ls`, then `ls desserts`

**Check:** `ls` shows `desserts  pancakes.txt  tacos.txt`, and `ls desserts` shows `brownies.txt`.

## Step 4: Copy, rename, move

- [ ] Copy a file: `cp tacos.txt nachos.txt`
- [ ] Rename a file (`mv` with a new name, same folder): `mv pancakes.txt waffles.txt`
- [ ] Move a file into a folder: `mv nachos.txt desserts`
- [ ] `ls`, then `ls desserts`

**Check:** `recipes` has `desserts`, `tacos.txt` and `waffles.txt`. `desserts` has `brownies.txt` and `nachos.txt`.

Nachos aren't a dessert. Move them back up one folder:

- [ ] `mv desserts/nachos.txt .` (the `.` means "here")

## Step 5: Delete

- [ ] `rm waffles.txt`, then `ls`. It's gone, and **not** in the Trash.
- [ ] Go up one folder: `cd ..`, then `pwd`. You're in `command-line-practice` again.
- [ ] Make an empty folder and delete it: `mkdir old`, then `rmdir old`.

> [!WARNING] Be careful with `rm`
> The command line doesn't ask "Are you sure?" and has no undo. Check `pwd` and the file name before you press **Enter**. You won't need to delete folders that have files in them this week.

## Step 6: Find your SQL folder

This afternoon you made `sql-exercises` in Workbench's Save window. Tomorrow you commit it from here, so find it now.

- [ ] Go back to your class folder: `cd ..`, then `pwd` (it ends in `/pluralsight`)
- [ ] `cd workbook-7`, then `ls`: you see `sql-exercises`
- [ ] `cd sql-exercises`, then `pwd`
- [ ] `ls`: you see `basic-queries.sql` and `README.md`

**Check:** `pwd` ends in `/pluralsight/workbook-7/sql-exercises`. No folder? Ask for help: it's where tomorrow starts.

## Finished early?

- [ ] Delete the practice folder once you're done with it: `cd ~/pluralsight`, then `rm command-line-practice/recipes/*.txt command-line-practice/recipes/desserts/*.txt`, then `rmdir` each empty folder, deepest first. (`*.txt` means "every file ending in `.txt`".)
- [ ] Try `ls -l` (a long list with sizes and dates) and `ls -a` (shows hidden files, whose names start with a `.`).
- [ ] Workbook 5b, pp. 6–19, explains the same commands in more detail.

## Stuck?

| What you see | Fix |
|---|---|
| `No such file or directory` | You're in a different folder than you think, or the name is misspelled. Run `pwd` and `ls`, and use **Tab** to finish names. |
| `cd pluralsight` fails | Your class folder has another name or place. `ls` in your home folder and look for it. |
| `command not found` | A typo in the command, or (Windows) you're in Command Prompt or PowerShell. Open **Git Bash**. |
| A name with a space, like `my folder` | Put it in quotes: `cd "my folder"`. Better: don't use spaces in names. |
| Something else | Screenshot the whole window and post it in the class chat, or bring it to the [Help Desk](/handouts/help-desk). |
