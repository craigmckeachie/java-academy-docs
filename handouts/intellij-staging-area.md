---
publish: true
title: Show the Staging Area
section: "Git & GitHub"
order: 3
group: Setup
---

# Show the Staging Area in IntelliJ (One Time)

Do this **once**. It makes IntelliJ's **Commit** window show your files the way Git does, so what you see in IntelliJ matches what `git status` prints.

## Why

Git doesn't commit every changed file. First you **stage** the files you want (`git add`), then you **commit** what's staged. The files in between are in the **staging area**.

IntelliJ hides that step by default: you tick boxes in the Commit window instead. With the staging area turned on, the Commit window shows the same three groups as `git status`:

| IntelliJ's Commit window | `git status` | Color |
|---|---|---|
| **Staged** | Changes to be committed | green |
| **Changes** | Changes not staged for commit | red |
| **Unversioned Files** | Untracked files | red |

## Steps

1. Open IntelliJ **Settings**:
   - **Mac:** **IntelliJ IDEA → Settings** (**Cmd+,**)
   - **Windows:** **File → Settings** (**Ctrl+Alt+S**)
2. In the left menu, expand **Version Control** and select **Git**.
3. Under **Commit**, check **Enable staging area**.
4. If IntelliJ says changelists will be turned off, that's fine: we don't use them. Click **Apply**, then **OK**.

## Check it worked

Open the **Commit** window (**Cmd+0** / **Alt+0**) in a project that is a Git repo. The checkboxes are gone. Instead, you see **Staged** at the top, then **Changes** and **Unversioned Files**.

## Stage and unstage

- **Stage a file** (`git add`): in the Commit window, point at the file and click **+**, or right-click it → **Stage**.
- **Unstage a file:** point at it under **Staged** and click **−**, or right-click it → **Unstage**. The file stays changed; it's just not in the next commit.
- **Commit:** type the message and click **Commit**. Only the **Staged** files go in.

## Stuck?

| Problem | Fix |
|---|---|
| No **Enable staging area** checkbox | Make sure you're on **Version Control → Git**, not **Version Control** itself. |
| The Commit window still has checkboxes | Click **Apply**, then close and reopen the Commit window. |
| No **Staged** group, and nothing to stage | The folder isn't a Git repo yet, or nothing changed. Run `git status` in the terminal. |
