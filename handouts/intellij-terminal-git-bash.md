---
publish: true
title: "Terminal: Git Bash"
section: IntelliJ
order: 4
group: Setup
---

# Use Git Bash in IntelliJ's Terminal (Windows, One Time)

**Windows only.** On a Mac, IntelliJ's terminal already uses your Mac's normal shell (zsh), so there's nothing to do.

## Why

On Windows, IntelliJ's terminal starts **PowerShell**. Git commands work there, but the class uses **Git Bash** commands, and some of them act differently in PowerShell. For example, `ls -a` gives an error, and hidden folders like `.git` don't show. With Git Bash, every command on the course pages works the same on Windows and Mac.

## Steps

1. Open IntelliJ **Settings**: **File → Settings** (**Ctrl+Alt+S**).
2. Go to **Tools → Terminal**.
3. **Shell path:** open the drop-down and pick **Git Bash**.
   Not in the list? Type it in, with the quotes:
   ```
   "C:\Program Files\Git\bin\bash.exe" --login -i
   ```
4. Click **OK**.
5. Close any open terminal tab (click its **×**), then open a new one: **View → Tool Windows → Terminal** (**Alt+F12**). The setting only applies to new tabs.

## Check it worked

The prompt in the new tab ends in **`$`** and shows a path like `/c/Users/you/...`. A PowerShell prompt starts with **`PS`**.

Type:

```bash
ls -a
```

You see the files, including the hidden ones that start with a dot.

## Stuck?

| Problem | Fix |
|---|---|
| The prompt still starts with `PS` | Close **every** terminal tab, and open a new one. Still `PS`? Check that you clicked **OK** in Settings. |
| `bash.exe` not found | Git may be installed somewhere else. In File Explorer, find **Git → bin → bash.exe** (try `C:\Program Files\Git\bin`), and use that path. |
| Only one project uses Git Bash | Some IntelliJ versions save this per project. Set it again in that project, or use **File → New Projects Setup → Settings for New Projects… → Tools → Terminal** once for all new projects. |
