---
publish: true
title: Set Maven for Spring Boot
section: IntelliJ
group: Setup
order: 20
---

# Set Maven for Every New Spring Boot Project

Do this **every time** you open a new project that has a **`.mvn`** folder in it. Every project you download from **start.spring.io** has one. It takes 30 seconds.

**Why:** the `.mvn` folder holds a **Maven wrapper**: a note saying which Maven version the project wants. IntelliJ follows that note instead of using its own Maven, and the version start.spring.io asks for is newer than IntelliJ can load yet. IntelliJ then can't read the project, and the first run fails. Picking **Bundled** tells IntelliJ to use its own Maven instead. Setting it once in **New Projects Setup** doesn't help, because the wrapper comes with each project. So the setting goes on **each** project.

> [!TIP] Not sure? Look for `.mvn`
> In IntelliJ's **Project** panel, look at the project's top folder, next to `src` and `pom.xml`.
> - **`.mvn` is there** (start.spring.io downloads, the **demo-backend** zip, the **Capstone 3** starter): do the steps below.
> - **No `.mvn`** (the **StagePass** zip): IntelliJ uses its own Maven already. Skip this page. If the errors in [Forgot?](#forgot-this-is-what-you-ll-see) show up anyway, do the steps.

## Steps

1. Unzip the project into your `workbook-8` folder, and open it: **File → Open…**, pick the project folder.
2. Open **Settings**:
   - **Mac:** **IntelliJ IDEA → Settings…** (**Cmd+,**)
   - **Windows:** **File → Settings…** (**Ctrl+Alt+S**)
3. On the left: **Build, Execution, Deployment → Build Tools → Maven**.
4. **Maven home path:** open the list and pick **Bundled (Maven 3)**. The line under it shows the version, **3.9** and something.
5. Click **OK**.
6. Wait for the progress bar at the bottom to finish. IntelliJ usually reloads the project by itself after **OK**.
7. **Check it worked:** open the **Maven** panel (the **m** icon on the right edge of IntelliJ). Your project shows **Lifecycle** and **Dependencies** under it, and `import org.springframework...` lines aren't red.
   - **Not yet?** Reload it yourself: click **Reload All Maven Projects** (the circling arrows, first button at the top of the Maven panel), and wait for the progress bar again.
8. Run the `...Application` class (the green ▶ next to `main`).

> [!TIP] Why step 7 is sometimes needed and sometimes not
> Changing the Maven setting usually makes IntelliJ reload the project on its own. Sometimes it doesn't, for example when the first load had already failed before you changed the setting. Clicking reload when you didn't need to does no harm.

## Forgot? This is what you'll see

| What you see | Fix |
|---|---|
| **Cannot compile module ... configured for JVM target 5** | Steps 2–7 on this project. |
| `import org.springframework...` is red everywhere | Steps 2–7. |
| **No implementation for ArtifactHandlerManager** in the Maven sync | Steps 2–7. |
| Still failing after the reload | **File → Close Project**, then open the folder again. Check that step 4 still says **Bundled**. |

## Troubleshooting: the Spring dependencies didn't sync

Sometimes IntelliJ doesn't load the dependencies by itself, even with Bundled set: `import org.springframework...` stays red, or the **Dependencies** list in the Maven panel is empty. Sync them by hand:

1. Click the **m** icon on the **right edge** of IntelliJ. The **Maven** panel opens.
2. At the top of the panel, click the **refresh icon** (the circling arrows, **Reload All Maven Projects**).
3. Wait for the progress bar at the bottom of IntelliJ to finish. It can take a minute the first time, while Maven downloads Spring.
4. Check: open **Dependencies** under your project in the Maven panel. It lists `spring-boot-starter-webmvc` and the other starters, and the red imports are gone.
5. Still red? Check that **Maven home path** is still **Bundled (Maven 3)** (Steps 2–5), then click the refresh icon again.
6. Still not working? Go through [Fix Maven Builds](/handouts/maven-build-problems), in order.

Added a dependency to `pom.xml` later (like Spring Data JPA on Monday)? It's the same: click the **m**, then the refresh icon. IntelliJ also shows a small floating **m** button with arrows in the top right of `pom.xml`: that does the same thing.

> [!NOTE] Only projects with a wrapper
> Your other Maven projects (made with IntelliJ's **New Project**) have no `.mvn` folder and already use Bundled. A project you open again tomorrow keeps the setting: it's only for each **new** project that has a `.mvn` folder.
