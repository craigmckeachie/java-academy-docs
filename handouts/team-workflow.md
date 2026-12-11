---
publish: true
title: Team Workflow (Extra)
section: "Git & GitHub"
order: 7
---

# Team Workflow: Branches and Pull Requests (Extra)

> [!TIP] Optional
> You don't need this for class or for Capstone 3: your capstones are solo. It's for later, when you join a **team** at an internship or a job, where several people change the same repo every day.

In Weeks 6 and 7 you made branches and merged them **on your own** ([Branching: Practice](/handouts/branching-exercise)). On a team it works the same way, with two new steps: a **pull request** (asking teammates to review your branch before it goes into `main`), and pulling your teammates' new work into your branch before you ask.

## Watch it

**[Open the Git team workflow animation](https://craigmckeachie.github.io/academy-resources/reference/git-flow-animation.html){target="_blank"}** (on your instructor's other course site; it opens in a new tab).

- **→** and **←** step forward and back
- **1** and **2** jump to Phase 1 or Phase 2
- **R** replays, and **F** goes full screen

## What to watch for

**Phase 1: starting the work**

1. One person **owns** the repo on GitHub. They add the others as **collaborators** and **lock `main`**, so nobody can push to it directly.
2. Each developer **clones** the repo: their own copy on their laptop.
3. Each one makes a **branch** for their feature (`home-page`, `posts-page`) and works only there.
4. They **push** the branch to GitHub. The first time, `git push -u origin home-page` tells Git where the branch lives on GitHub.

**Phase 2: getting the work into `main`**

1. Before asking to merge, pull the latest `main` into your branch: `git pull origin main`.
2. **Nothing new on `main`?** No conflicts. Push, and open a **pull request** on GitHub. A teammate reviews it, and it's merged into `main`.
3. **A teammate merged first?** Their changes come into your branch now. If you both changed the same lines, Git shows a **merge conflict**: you pick what the code should be (IntelliJ's merge tool helps), then commit, push, and open your pull request.
4. `git pull` is really two steps: **fetch** (download what's new) and **merge** (combine it with your branch).

> [!TIP] It's the same as Push Rejected, on a bigger scale
> GitHub has commits your computer doesn't, so you bring them in first, then send yours. See [Push Rejected](/handouts/push-rejected).

## Try it (optional)

With a classmate: one of you makes a small repo and adds the other as a collaborator on GitHub (**Settings → Collaborators**). Each of you makes a branch, changes a **different** file, and opens a pull request. Then do it again, both changing the **same line** of one file, and fix the merge conflict together.
