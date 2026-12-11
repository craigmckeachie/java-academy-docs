---
publish: true
title: "Interview API: Annotations"
section: "Exercises & Workshops"
group: Week 10
order: 3
---

# Interview API: Add the Annotations

A warm-up on the controller annotations from Friday, plus two new ones. All the Java is already written. Your job is only the **annotations**: the labels that tell Spring which method answers which request. About **30 minutes**.

**You'll practice:** `@RestController`, `@RequestMapping`, `@GetMapping`, `@PathVariable`, `@PostMapping`, `@RequestBody`, and new today: `@DeleteMapping` and `@RequestParam`.

Keep [Spring Annotations by Layer](/handouts/spring-annotations) open: it has every annotation you need, with an example of each.

## Step 1: Make the project

1. **[Make interview-api on start.spring.io](https://start.spring.io/#!type=maven-project&language=java&platformVersion=4.0.10&packaging=jar&configurationFileFormat=properties&jvmVersion=17&groupId=com.pluralsight&artifactId=interview-api&name=interview-api&packageName=com.pluralsight.interviewapi&dependencies=web){target="_blank"}**: Spring Boot **4.0.10**, Java 17, the **Spring Web** dependency, all filled in. Click **Generate**.
2. Unzip it into your **`workbook-8`** folder, then **File → Open…** in IntelliJ and wait for Maven. (If the first run says *JVM target 5*, set IntelliJ's Maven to **Bundled**: see [Northwind API Part 1's Stuck? table](/handouts/northwind-api-part-1#stuck).)
3. Inside `com.pluralsight.interviewapi`, make two packages: **`model`** and **`controller`**.

## Step 2: Paste the starter code

**`model/Interview.java`**: paste it as is. Nothing to change here.

```java
package com.pluralsight.interviewapi.model;

public class Interview {
    private Long id;
    private String candidateName;
    private String position;
    private String status; // "Scheduled", "Completed" or "Canceled"

    public Interview() {
    }

    public Interview(Long id, String candidateName, String position, String status) {
        this.id = id;
        this.candidateName = candidateName;
        this.position = position;
        this.status = status;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getCandidateName() {
        return candidateName;
    }

    public void setCandidateName(String candidateName) {
        this.candidateName = candidateName;
    }

    public String getPosition() {
        return position;
    }

    public void setPosition(String position) {
        this.position = position;
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }
}
```

**`controller/InterviewController.java`**: paste it, then do the tasks below. Notice it's a plain Java class: no annotations yet, so Spring ignores it.

```java
package com.pluralsight.interviewapi.controller;

import com.pluralsight.interviewapi.model.Interview;

import java.util.ArrayList;
import java.util.List;

// TODO Task 1: make this class a REST controller, mapped to /api/interviews
public class InterviewController {

    private final List<Interview> interviews = new ArrayList<>();

    public InterviewController() {
        interviews.add(new Interview(1L, "Alice Smith", "Java Developer Intern", "Scheduled"));
        interviews.add(new Interview(2L, "Bob Jones", "React Front-End Intern", "Completed"));
        interviews.add(new Interview(3L, "Charlie Brown", "DevOps Intern", "Scheduled"));
    }

    // TODO Task 2: answer GET requests at /api/interviews
    // BONUS Task 6: filter by an optional "status" query parameter
    public List<Interview> getAllInterviews() {
        return interviews;
    }

    // TODO Task 3: answer GET requests for one interview, like /api/interviews/1
    public Interview getInterviewById(Long id) {
        return interviews.stream()
                .filter(i -> i.getId().equals(id))
                .findFirst()
                .orElse(null);
    }

    // TODO Task 4: answer POST requests that schedule a new interview
    public Interview scheduleInterview(Interview newInterview) {
        // the next ID: one more than the biggest one in the list
        Long nextId = interviews.stream().mapToLong(Interview::getId).max().orElse(0L) + 1;
        newInterview.setId(nextId);
        interviews.add(newInterview);
        return newInterview;
    }

    // TODO Task 5: answer DELETE requests for one interview, like /api/interviews/1
    public String cancelInterview(Long id) {
        boolean removed = interviews.removeIf(i -> i.getId().equals(id));
        return removed ? "Interview canceled and removed successfully." : "Interview not found.";
    }
}
```

## Step 3: Your tasks

Add annotations only. Leave the code inside the methods alone (except in Task 6). IntelliJ adds each `import` when you press **Alt+Enter** (Mac: **Option+Return**) on a red annotation.

1. **Controller setup.** Make the class a REST controller whose URLs all start with `/api/interviews`.
   *Hint: two annotations on the class.*
2. **Get all.** `getAllInterviews()` answers **GET** `/api/interviews`.
3. **Get one.** `getInterviewById()` answers **GET** `/api/interviews/2`, with the `2` copied into `id`.
   *Hint: a `{id}` placeholder in the mapping, and an annotation on the parameter.*
4. **Schedule one.** `scheduleInterview()` answers **POST** `/api/interviews`, and the JSON body becomes `newInterview`.
5. **Cancel one.** `cancelInterview()` answers **DELETE** `/api/interviews/2`.
   *Hint: the same idea as Task 3, with a different verb.*
6. **Bonus: filter by status.** Give `getAllInterviews()` a `String status` parameter from the **query string**, so `/api/interviews?status=Scheduled` returns only the scheduled ones, and `/api/interviews` still returns them all.
   *Hint: `@RequestParam(required = false)`. When it's missing, `status` is `null`. Filter with a stream, like `getInterviewById()` does.*

## Step 4: Test it in Insomnia

Run `InterviewApiApplication`. In Insomnia, make a collection **Interview API** and save one request per row. Run them in order: they build on each other.

Every URL starts with `http://localhost:8080`.

| # | Request | You should get |
|---|---|---|
| 1 | GET `/api/interviews` | 200, three interviews |
| 2 | GET `/api/interviews/2` | 200, Bob Jones |
| 3 | POST `/api/interviews`, with the body below | 200, Dana with `"id": 4` |
| 4 | DELETE `/api/interviews/1` | 200, `Interview canceled and removed successfully.` |
| 5 | DELETE `/api/interviews/1` again | 200, `Interview not found.` |
| 6 | GET `/api/interviews?status=Scheduled` (bonus) | 200, Charlie and Dana only |

Request 3's body (**Body → JSON**):

```json
{ "candidateName": "Dana Lee", "position": "QA Intern", "status": "Scheduled" }
```

A request not working? Check the [REST Cheat Sheet](/handouts/rest-cheat-sheet), then the **Stuck?** table at the end of [Spring Annotations by Layer](/handouts/spring-annotations#stuck).

**You're done when** requests 1–5 match (and 6, if you did the bonus), and you've committed and pushed it as a **public** `interview-api` repo.

## Finished early?

- Send request 2 as a **POST** instead of a GET. What status code do you get, and why? (Spring Annotations by Layer's Stuck? table names it.)
- Return a **404** instead of an empty 200 when the ID isn't found: change `getInterviewById()` to return `ResponseEntity<Interview>`, with `ResponseEntity.ok(interview)` or `ResponseEntity.notFound().build()`.
- Add a **PUT** `/api/interviews/{id}` that changes an interview's `status`.
