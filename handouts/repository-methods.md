---
publish: true
title: Repository Methods
section: Spring
group: "Spring Data"
order: 5
---

# Repository Methods: What Spring Writes for You

You write one line, and Spring gives you a whole class. This page shows the methods you get, and roughly what the code inside them looks like. (Workbook 8a p. 63)

## Which one do I need?

A repository gives you three ways to ask the database for something. Try them in this order:

| | Use it when | You write | Example |
|---|---|---|---|
| **1. A ready-made method** (this page) | You want all rows, one row by its ID, or to save or delete | nothing | `findById(2)` |
| **2. A [derived query](/handouts/derived-queries)** | You search by one or two fields | a method **name** | `findByLastName(String lastName)` |
| **3. [JPQL](/handouts/jpql) in `@Query`** | A name can't say it, or it would get too long. Most often: loading related rows in one query | the **query** | `SELECT c FROM City c LEFT JOIN FETCH c.country` |

## What you write

```java
public interface ActorRepository extends JpaRepository<Actor, Integer> {
}
```

`Actor` is the **entity** (which table), and `Integer` is the type of its **ID**. When the app starts, Spring reads this line and writes the class for you. You never see that class, and you never need to.

## What you get

It's as if you had written all of these:

```java
public interface ActorRepository extends JpaRepository<Actor, Integer> {

    // create and update
    Actor save(Actor actor);

    // read
    List<Actor> findAll();
    Optional<Actor> findById(Integer id);
    boolean existsById(Integer id);
    long count();

    // delete
    void deleteById(Integer id);
}
```

**Don't type these into your repository:** you already have them. (They're simplified a little here.) A `ProductRepository` gets the same six, with `Product` in place of `Actor`.

| Method | What it does | SQL, roughly | Used for |
|---|---|---|---|
| `findAll()` | Every row, as a list | `SELECT ... FROM actor` | `GET /api/actors` |
| `findById(id)` | One row, in an `Optional`: **empty** if that ID doesn't exist | `SELECT ... WHERE actor_id = ?` | `GET /api/actors/2` |
| `save(actor)`, the actor has **no ID** | Adds a row, and gives the actor its new ID | `INSERT INTO actor ...` | `POST /api/actors` |
| `save(actor)`, the actor **has an ID** | Changes that row | `UPDATE actor SET ... WHERE actor_id = ?` | `PUT /api/actors/201` |
| `deleteById(id)` | Deletes that row | `DELETE FROM actor WHERE actor_id = ?` | `DELETE /api/actors/201` |
| `existsById(id)` | `true` if that ID exists | `SELECT COUNT(*) ... WHERE actor_id = ?` | deciding on a **404** before a PUT or DELETE |
| `count()` | How many rows there are | `SELECT COUNT(*) FROM actor` | a total |

> [!TIP] One method, two jobs
> There's no `update` method. **`save`** looks at the ID: empty means a new row, filled in means change that row. That's why your service calls `setActorId(id)` before it saves a PUT.

## Roughly the code inside

This is **not the real code**. It's an approximation, written like the DAOs from the JDBC lesson, so you can see the work Spring does for you.

Spring gets the details from your own code: the table and column names from the entity (`@Table`, `@Column`, or the field names), and the connection from `application.properties`.

### findAll

```java
public List<Actor> findAll() {
    List<Actor> actors = new ArrayList<>();
    String sql = "SELECT actor_id, first_name, last_name FROM actor";

    try (Connection connection = dataSource.getConnection();
         PreparedStatement statement = connection.prepareStatement(sql);
         ResultSet results = statement.executeQuery()) {

        while (results.next()) {
            actors.add(readActor(results));
        }
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
    return actors;
}

// copies one row into one Actor object
private Actor readActor(ResultSet results) throws SQLException {
    Actor actor = new Actor();
    actor.setActorId(results.getInt("actor_id"));
    actor.setFirstName(results.getString("first_name"));
    actor.setLastName(results.getString("last_name"));
    return actor;
}
```

### findById

```java
public Optional<Actor> findById(Integer id) {
    String sql = "SELECT actor_id, first_name, last_name FROM actor WHERE actor_id = ?";

    try (Connection connection = dataSource.getConnection();
         PreparedStatement statement = connection.prepareStatement(sql)) {

        statement.setInt(1, id);
        try (ResultSet results = statement.executeQuery()) {
            if (results.next()) {
                return Optional.of(readActor(results));
            }
        }
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
    return Optional.empty();   // no actor with that ID
}
```

### save

```java
public Actor save(Actor actor) {
    if (actor.getActorId() == null) {
        insert(actor);   // no ID yet: a new row
    } else {
        update(actor);   // it has an ID: change that row
    }
    return actor;
}

private void insert(Actor actor) {
    String sql = "INSERT INTO actor (first_name, last_name) VALUES (?, ?)";

    try (Connection connection = dataSource.getConnection();
         // RETURN_GENERATED_KEYS: "tell me the ID you picked"
         PreparedStatement statement = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {

        statement.setString(1, actor.getFirstName());
        statement.setString(2, actor.getLastName());
        statement.executeUpdate();

        try (ResultSet keys = statement.getGeneratedKeys()) {
            keys.next();
            actor.setActorId(keys.getInt(1));   // now the actor knows its new ID
        }
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
}

private void update(Actor actor) {
    String sql = "UPDATE actor SET first_name = ?, last_name = ? WHERE actor_id = ?";

    try (Connection connection = dataSource.getConnection();
         PreparedStatement statement = connection.prepareStatement(sql)) {

        statement.setString(1, actor.getFirstName());
        statement.setString(2, actor.getLastName());
        statement.setInt(3, actor.getActorId());
        statement.executeUpdate();
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
}
```

### deleteById

```java
public void deleteById(Integer id) {
    String sql = "DELETE FROM actor WHERE actor_id = ?";

    try (Connection connection = dataSource.getConnection();
         PreparedStatement statement = connection.prepareStatement(sql)) {

        statement.setInt(1, id);
        statement.executeUpdate();
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
}
```

`existsById` and `count` work the same way, with a `SELECT COUNT(*)`.

## What the real one does differently

With `spring.jpa.show-sql=true`, the console shows the SQL that really runs. You may notice:

- **An extra `select` before an `update` or a `delete`.** Spring loads the row first. If nothing changed, it skips the `update`.
- **`deleteById` with an ID that doesn't exist does nothing**, and gives no error. That's why your controller checks `existsById` first, to answer **404**.
- **`save` with an ID that doesn't exist** doesn't add a row: it fails with a **500**, when the database picks the IDs. Leave the ID out of a POST.
