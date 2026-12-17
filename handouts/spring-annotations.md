---
publish: true
title: Spring Annotations
section: Spring
order: 4
---

# Spring Annotations by Layer

An **annotation** is a label that starts with `@`, written just above a class, a method or a parameter. It doesn't run any code itself. It tells Spring what that piece is for, and Spring does the work: `@GetMapping` tells Spring "send GET requests here", so you never write the code that reads requests yourself.

This page lists the annotations you'll use, grouped by **layer**: the part of the app they belong to. Each section says when you meet it, so don't worry about the ones you haven't reached yet.

## The layers

A request comes in on the left and works its way to the database. The answer comes back the same way. Follow the numbers:

<a href="/java-academy-docs/diagrams/spring-layers.png" target="_blank"><img src="/diagrams/spring-layers.png" alt="One GET /api/actors request in 8 steps. 1: the client (Insomnia or a web browser) sends GET /api/actors to the controller. 2: the controller calls getAllActors() on the service. 3: the service calls findAll() on the repository. 4: the repository sends a SELECT to the database. 5: the database returns rows of the table. 6: the repository returns a List of Actor to the service. 7: the service returns it to the controller. 8: the controller answers the client with 200 OK and JSON."></a>

**Too small to read?** Click the picture to open it full size in a new tab.

| Layer | Look for | What it does |
|---|---|---|
| **Controller** | `@RestController` | Reads the request, picks the method, returns the answer |
| **Service** | `@Service` | Holds the app's rules |
| **Repository** | `JpaRepository` | Talks to the database for you |

The **model** (`Actor`, `Product`) is the data that travels between the layers. From Monday it's also an **entity**: a class that matches a table.

### Sending data: POST and PUT

With a GET, the data only travels back. With a POST or a PUT, the client **sends** data too, as JSON in the request's body, so an `Actor` travels in both directions. Both use the same repository method, `save()`. What decides between adding and changing is whether the `Actor` has an **ID**.

**POST adds a new one.** The `Actor` goes in with no ID and comes back with the one the database picked:

<a href="/java-academy-docs/diagrams/spring-layers-post.png" target="_blank"><img src="/diagrams/spring-layers-post.png" alt="One POST /api/actors request in 8 steps. 1: the client sends POST /api/actors with JSON. 2: the controller calls addActor() on the service with an Actor that has no ID. 3: the service calls save() on the repository with the same Actor. 4: the repository sends an INSERT to the database. 5: the database returns the new ID. 6 and 7: the Actor, now with its ID, goes back to the service and then the controller. 8: the controller answers with 201 Created and JSON."></a>

**PUT changes one that's already there.** The ID comes from the URL, and the new values come from the JSON:

<a href="/java-academy-docs/diagrams/spring-layers-put.png" target="_blank"><img src="/diagrams/spring-layers-put.png" alt="One PUT /api/actors/&#123;id&#125; request in 8 steps. 1: the client sends PUT /api/actors/&#123;id&#125; with JSON. 2: the controller calls updateActor() on the service with the ID and an Actor. 3: the service puts the ID on the Actor and calls save() on the repository. 4: the repository sends an UPDATE to the database. 5: the database answers that 1 row was updated. 6 and 7: the Actor goes back to the service and then the controller. 8: the controller answers with 200 OK and JSON. If the actor does not exist, the controller answers 404 before step 2."></a>

The PUT picture leaves one thing out: in the console you'll also see `select` statements before the `update`. The app checks that the actor exists, and loads its row before changing it.

## Startup

Week 10. start.spring.io writes it for you.

| Annotation | What it does |
|---|---|
| `@SpringBootApplication`<br>on the class with `main` | Starts Spring, and tells it to look for your other classes in **this package and the packages inside it** |

That second part is why your `controller` and `model` packages must sit **inside** the package that holds this class. A controller outside it is never found, and its URLs give a Whitelabel 404.

## Controller (the web layer)

```java
@RestController
@RequestMapping("/api/actors")
public class ActorController {

    @GetMapping("/{id}")
    public Actor getActorById(@PathVariable int id) { ... }

    @PostMapping
    public Actor addActor(@RequestBody Actor actor) { ... }
}
```

Week 10, all of them.

| Annotation | What it does | Example |
|---|---|---|
| `@RestController`<br>on the class | Makes it an API controller: what its methods **return** goes back as JSON | `@RestController` |
| `@RequestMapping`<br>on the class | The start of every URL in the class | `@RequestMapping("/api/actors")` |
| `@GetMapping`<br>on a method | Sends **GET** requests here. Extra path picks a different URL | `@GetMapping`<br>`@GetMapping("/{id}")` |
| `@PostMapping`<br>on a method | Sends **POST** requests here (add one) | `@PostMapping` |
| `@PutMapping`<br>on a method | Sends **PUT** requests here (change one) | `@PutMapping("/{id}")` |
| `@DeleteMapping`<br>on a method | Sends **DELETE** requests here (remove one) | `@DeleteMapping("/{id}")` |
| `@PathVariable`<br>on a parameter | Copies a piece of the **path** into the parameter. The name in `{ }` must match the parameter's | `/api/actors/2`<br>`@PathVariable int id` |
| `@RequestParam`<br>on a parameter | Copies a **query string** value (after `?`). Required unless you write `@RequestParam(required = false)`: then it's optional, and `null` when missing | `/api/actors/search?name=chase`<br>`@RequestParam String name` |
| `@RequestBody`<br>on a parameter | Turns the request's **JSON body** into a Java object | `@RequestBody Actor actor` |

> [!TIP] @PathVariable or @RequestParam?
> **Path** (`/actors/2`) picks **one** thing by its ID. **Query parameter** (`/actors/search?name=chase`) **filters** or searches a list. See [HTTP and REST §2](/handouts/http-and-rest#_2-the-parts-of-a-url).

**Not an annotation, but it lives here: `ResponseEntity`.** Return a `ResponseEntity<Actor>` instead of an `Actor` when you need to choose the **status code**: `ResponseEntity.ok(actor)` for 200, `ResponseEntity.notFound().build()` for 404, `ResponseEntity.status(HttpStatus.CREATED).body(actor)` for 201 (after a POST), and `ResponseEntity.noContent().build()` for 204 (after a DELETE; the method returns `ResponseEntity<Void>`). Week 10.

## Model and entity (the data)

```java
@Entity
@Table(name = "actor")
public class Actor {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "actor_id")
    private Integer actorId;

    @Column(name = "first_name")
    private String firstName;
    ...
}
```

Week 10, from Monday.

| Annotation | What it does | Example |
|---|---|---|
| `@Entity`<br>on the class | Says the class matches a **database table**: one object per row | `@Entity` |
| `@Table`<br>on the class | The table's name, when it isn't the class name | `@Table(name = "products")` |
| `@Id`<br>on a field | The **primary key** | `@Id` |
| `@IdClass`<br>on the class | The primary key is **two columns**: names the small class that holds both IDs (Week 11) | `@IdClass(OrderDetailId.class)` |
| `@GeneratedValue`<br>on the `@Id` field | The **database** picks the ID (`AUTO_INCREMENT`), so a new object has none until it's saved | `@GeneratedValue(`<br>`strategy = GenerationType.IDENTITY)` |
| `@Column`<br>on a field | The column's name, when Spring's guess is wrong | `@Column(name = "ProductName")` |
| `@ManyToOne`<br>on a field | This row points to **one** row of another table (many cities, one country) | `@ManyToOne`<br>`private Country country;` |
| `@JoinColumn`<br>with `@ManyToOne` | The column that holds the other row's ID (the foreign key) | `@JoinColumn(name = "country_id")` |
| `fetch = FetchType.LAZY`<br>inside `@ManyToOne` | Load the other row only when something calls its getter. Without it, `@ManyToOne` loads it right away (eager) | `@ManyToOne(fetch = FetchType.LAZY)` |
| `@JsonIgnoreProperties`<br>on the class | Leaves fields out of the JSON. With a lazy `@ManyToOne`, it hides Hibernate's placeholder field | `@JsonIgnoreProperties(`<br>`"hibernateLazyInitializer")` |

> [!WARNING] Northwind needs @Column on every field, plus one line
> Spring guesses column names by turning `productName` into `product_name`. Sakila's columns look like that, so its guesses work. Northwind's columns are `ProductID`, `ProductName`, and so on, so **every** field needs `@Column(name = "...")` with the exact column name.
>
> And by default Spring rewrites even those names (`ProductName` becomes `product_name`). This line in `application.properties` makes it use them exactly as written:
>
> ```properties
> spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
> ```
>
> A name Spring got wrong shows up as `Unknown column` in the console. Read the SQL just above it to see the name it used.

## Repository (the database layer)

```java
public interface ActorRepository extends JpaRepository<Actor, Integer> {
    List<Actor> findByLastName(String lastName);
}
```

There's **no annotation to write here**. A repository is an **interface** that `extends JpaRepository<Entity, IdType>`, and Spring writes the class for you, with `findAll()`, `findById()`, `save()` and `deleteById()` already in it: see [Repository Methods](/handouts/repository-methods), which also shows roughly what that class looks like. A method named like `findByLastName` is a **derived query**: Spring builds the SQL from the name (see [Derived Queries](/handouts/derived-queries)). (You may see `@Repository` on one; it does no harm, but it isn't needed.) Week 10, from Monday.

When a name can't say it, write the query yourself in [JPQL](/handouts/jpql) (class and field names, not tables and columns):

| Annotation | What it does | Example |
|---|---|---|
| `@Query`<br>on a repository method | Runs the JPQL you write. `LEFT JOIN FETCH` loads the related rows in the same query, so there's no N+1 problem | `@Query("SELECT c FROM City c`<br>`LEFT JOIN FETCH c.country")`<br>`List<City> findAllWithCountry();` |

## Service (the app's rules)

```java
@Service
public class ActorService {
    private final ActorRepository actorRepository;

    public ActorService(ActorRepository actorRepository) {
        this.actorRepository = actorRepository;
    }
}
```

Week 10, from Tuesday.

| Annotation | What it does |
|---|---|
| `@Service`<br>on the class | Marks it as a service, so Spring makes **one** of it and hands it to any class that asks |
| `@Transactional`<br>on a method | Makes all the method's database changes **one** group: all saved, or, if it throws a `RuntimeException`, all undone (Week 11) |
| `@Autowired`<br>on a constructor | Tells Spring to fill the constructor's parameters. With only **one** constructor it's optional, so it's often left out |
| `@Autowired`<br>on a field, in a test class | Tells Spring to fill that field, for example with the repository the test checks |

Asking for what you need in the **constructor**, and letting Spring hand it over, is called **dependency injection**. The controller asks for the service the same way, and the service asks for the repository.

## Tests

| Annotation | What it does | You meet it |
|---|---|---|
| `@Test`<br>on a method | Marks a test method (JUnit) | Week 5 |
| `@DataJpaTest`<br>on a test class | Starts just the database layer, so a test can call a repository | Week 10 |

## Security (Week 11 and Capstone 3)

| Annotation | What it does | Example |
|---|---|---|
| `@PreAuthorize`<br>on a controller method | Lets the request in only if the user is allowed: otherwise **401** (not logged in) or **403** (logged in, wrong role) | `@PreAuthorize("hasRole('ROLE_ADMIN')")`<br>`@PreAuthorize("isAuthenticated()")`<br>`@PreAuthorize("permitAll()")` |
| `@EnableMethodSecurity`<br>on a settings class | Switches `@PreAuthorize` on. It's in the `SecurityConfig` class you're given | `@EnableMethodSecurity` |

How logging in works, and what a token is: [Logging In (JWT)](/handouts/jwt).

Capstone 3's starter already uses it on its products: anyone can read them, only an admin can add, change or delete one.

## Stuck?

| What you see | Look at |
|---|---|
| **Whitelabel 404** on a URL you wrote | `@RestController` on the class, the path in `@RequestMapping` and the method's mapping, and the package (inside the `@SpringBootApplication` one) |
| **405 Method Not Allowed** | The URL is right but the verb isn't: a POST sent to a method with only `@GetMapping` |
| **400** with a path ID | The URL has text where a number goes: `/api/actors/abc` |
| **500** on a URL with an ID | The name in `{ }` and the `@PathVariable` parameter's name don't match: `{id}` with `Long num`. The console says `Missing URI template variable` |
| A POST field comes back `null` | The JSON key doesn't match the field name exactly, or `@RequestBody` is missing |
| **Unknown column** | Read the SQL above the error for the name Spring used. Then the entity's `@Column` name, and (Northwind) the `physical-strategy` line in `application.properties` |
