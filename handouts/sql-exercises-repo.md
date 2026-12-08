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

It isn't a Java project, so the setup is a little different: you save the files from Workbench, then make the folder a Git repo with **Git commands**.

## Save your files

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

## Put it on GitHub

Workbench doesn't do Git. You make the folder a Git repo, commit, and push with commands: [Git on the Command Line](/handouts/git-command-line-exercise). That page also has the [commit-as-you-go](/handouts/git-command-line-exercise#commit-as-you-go) steps and a Stuck? table for Git errors.
