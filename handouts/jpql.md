---
publish: true
title: JPQL
section: Spring
group: "Spring Data"
order: 7
---

# JPQL: Writing Your Own Query

**JPQL** (Java Persistence Query Language) looks like SQL, but it talks about your **Java classes and fields** instead of tables and columns. You write it in `@Query`, above a repository method, when a method name can't say what you need.

> [!TIP] Try the easier ways first
> Is it a ready-made method, or a simple search? Then you don't need JPQL: see [Which one do I need?](/handouts/repository-methods#which-one-do-i-need)

## SQL or JPQL?

The same question, asked both ways: which actors have the last name GUINESS?

| SQL (in Workbench) | JPQL (in `@Query`) |
|---|---|
| `SELECT * FROM actor a WHERE a.last_name = 'GUINESS'` | `SELECT a FROM Actor a WHERE a.lastName = :lastName` |

What's different:

| | SQL | JPQL |
|---|---|---|
| After `FROM` | the **table**: `actor` | the **class**: `Actor`, with its capital letter |
| In `WHERE` | the **column**: `last_name` | the **field**: `lastName` |
| To get everything | `SELECT *` | `SELECT a`: the whole object, by its nickname |
| A value to fill in | `?` (in JDBC) | `:lastName`, a name with a colon |
| What comes back | rows and columns | Java objects: a `List<Actor>` |

`WHERE`, `AND`, `OR`, `LIKE`, `ORDER BY` and `COUNT` work the way you know them.

## The parts

```java
public interface ActorRepository extends JpaRepository<Actor, Integer> {

    @Query("SELECT a FROM Actor a WHERE a.lastName = :lastName")
    List<Actor> findWithLastName(String lastName);
}
```

| Part | Means |
|---|---|
| `@Query("...")` | Run this query when the method is called. Import it from `org.springframework.data.jpa.repository`. |
| `Actor a` | The class, and a nickname for one actor. Every field needs the nickname in front: `a.lastName`. |
| `SELECT a` | Give back whole `Actor` objects. |
| `:lastName` | A blank. The method's `lastName` parameter fills it in, so the **names must match**. |
| `findWithLastName` | Any name you like: with `@Query`, Spring doesn't read the name. |

Spring fills in the blanks with a `PreparedStatement`, so a `:name` is safe from SQL injection. **Never** build the query by joining strings with `+`.

## Examples

`Actor` has `firstName` and `lastName`. `City` has `name` and `country` (a `@ManyToOne`), and `Country` has `name`.

**Contains some text,** sorted:

```java
    @Query("SELECT a FROM Actor a WHERE a.lastName LIKE %:text% ORDER BY a.firstName")
    List<Actor> searchByLastName(String text);
```

**One word, two fields:** the same blank can be used twice.

```java
    @Query("SELECT a FROM Actor a WHERE a.firstName LIKE %:text% OR a.lastName LIKE %:text%")
    List<Actor> searchBothNames(String text);
```

**Count:**

```java
    @Query("SELECT COUNT(a) FROM Actor a WHERE a.lastName = :lastName")
    long countWithLastName(String lastName);
```

**Follow a relationship:** walk from the city to its country with a dot. No `JOIN ... ON` needed: Spring knows the columns from `@JoinColumn`, and adds the join to the SQL.

```java
    @Query("SELECT c FROM City c WHERE c.country.name = :countryName ORDER BY c.name")
    List<City> findInCountry(String countryName);
```

## The one you'll need most: LEFT JOIN FETCH

A list of cities, each with its country, normally costs one query for the cities and then one more per country (the **N+1 problem**). A **fetch join** gets everything in one:

```java
    @Query("SELECT c FROM City c LEFT JOIN FETCH c.country")
    List<City> findAllWithCountry();
```

| Part | Means |
|---|---|
| `c.country` | the field with `@ManyToOne` on it |
| `FETCH` | fill in each city's `country` from this same query |
| `LEFT` | keep a city even if it has no country. Without `LEFT`, it would disappear from the list |

You can add a `WHERE`, too:

```java
    @Query("SELECT c FROM City c LEFT JOIN FETCH c.country WHERE c.country.name = :countryName")
    List<City> findInCountryWithCountry(String countryName);
```

**This is something a derived query can't do,** so it's the usual reason to write JPQL. See it working in the demo [sakila-api-8-fetch-join](https://github.com/craigmckeachie/java-academy-demos/tree/main/spring/sakila-api-8-fetch-join){target="_blank"}.

## When the query is wrong

Spring checks every `@Query` when the app **starts**. A mistake stops the app, so read the last `Caused by:` in the console:

| The console says | What to check |
|---|---|
| `Could not resolve root entity 'actor'` | Use the **class** name, `Actor`, not the table name. |
| `Could not resolve attribute 'last_name'` | Use the **field** name, `lastName`, not the column name. |
| `At 1:7 and token '*', extraneous input '*'` | There's no `SELECT *`. Write the nickname: `SELECT a`. |
| `No argument for named parameter ':lastName'` | The method's parameter must have the same name as the blank. |
| `At 1:29 and token 'WERE', mismatched input 'WERE'` | A spelling mistake, or a missing space. `1:29` means line 1, position 29 in your query, and the token is the word where it got lost. |

## Good to know

- Want to see the real SQL? With `spring.jpa.show-sql=true`, the console prints what your JPQL turned into.
- You may see `@Query(value = "...", nativeQuery = true)` in other projects. That's **real SQL**, with tables and columns. You won't need it here.

## More information

- [JPA Query Methods: Using @Query](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html#jpa.query-methods.at-query){target="_blank"}, in the Spring Data documentation
