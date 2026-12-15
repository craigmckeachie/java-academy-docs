---
publish: true
title: Derived Queries
section: Spring
group: "Spring Data"
order: 6
---

# Derived Queries: The Method Name Is the Query

A **derived query** is a repository method with no body and no SQL. Spring reads the method's **name** when the app starts, and writes the SQL for you. (Workbook 9a p. 36.)

```java
public interface ActorRepository extends JpaRepository<Actor, Integer> {

    List<Actor> findByLastNameContainingIgnoreCase(String lastName);
}
```

That one line does what a whole DAO method did in Week 9: the connection, the `PreparedStatement`, the loop and copying each column into an object.

Not sure this is what you need? See [Which one do I need?](/handouts/repository-methods#which-one-do-i-need)

## Reading a name

Split the name into pieces. Each piece becomes part of the SQL:

| Piece | Called the | Means | SQL, roughly |
|---|---|---|---|
| `findBy` | **subject** (the action) | find the rows where... | `SELECT ... FROM actor WHERE` |
| `LastName` | **property** (the field) | ...the `lastName` field... | `last_name` |
| `Containing` | **keyword** (the comparison) | ...contains the text... | `LIKE '%berg%'` |
| `IgnoreCase` | **modifier** | ...upper or lower case, it doesn't matter | `UPPER(last_name) LIKE UPPER(?)` |

Everything after `By` together is called the **predicate**: the condition, like a `WHERE`. These are the names the Spring documentation uses, so they help when you search or read an error message (`No property ... found`).

**Where's the entity?** It isn't in the name. Spring knows it's `Actor` from `JpaRepository<Actor, Integer>`.

The parameter, `String lastName`, fills in the `?`. Spring always uses a `PreparedStatement`, so derived queries are safe from SQL injection.

## The rules

1. **Start with `findBy`.** (`countBy` and `existsBy` also work: see [Other starts](#other-starts).)
2. **Use the Java field name, not the column name.** The field is `lastName`, so the method says `LastName` with a capital first letter. `Last_name` or `Lastname` won't work.
3. **One parameter for each value, in the same order** as the fields in the name. `findByFirstNameAndLastName(String firstName, String lastName)` takes the first name first.
4. **Pick the return type:**
   - `List<Actor>` when many rows can match. No matches gives an empty list, never `null`.
   - `Optional<Actor>` when at most one row can match, like a unique title.
5. **The method goes in the repository interface.** The service calls it, and the controller calls the service.

## Keywords

The examples use two classes from the Sakila database:
- `Actor`, with the fields `firstName` and `lastName`
- `Film`, with the fields `title`, `length` (in minutes) and `rentalRate`

### Matching text

| Keyword | Example | SQL, roughly |
|---|---|---|
| *(none)* | `findByLastName(String lastName)` | `WHERE last_name = ?` |
| `Containing` | `findByLastNameContaining(String text)` | `WHERE last_name LIKE '%text%'` |
| `StartingWith` | `findByLastNameStartingWith(String text)` | `WHERE last_name LIKE 'text%'` |
| `EndingWith` | `findByLastNameEndingWith(String text)` | `WHERE last_name LIKE '%text'` |
| `IgnoreCase` | `findByLastNameIgnoreCase(String lastName)` | `WHERE UPPER(last_name) = UPPER(?)` |
| `Not` | `findByFirstNameNot(String firstName)` | `WHERE first_name <> ?` |

You add the `%` signs yourself in SQL. With `Containing`, `StartingWith` and `EndingWith`, Spring adds them.

### Comparing numbers

| Keyword | Example | SQL, roughly |
|---|---|---|
| `LessThan` | `findByLengthLessThan(int length)` | `WHERE length < ?` |
| `LessThanEqual` | `findByLengthLessThanEqual(int length)` | `WHERE length <= ?` |
| `GreaterThan` | `findByLengthGreaterThan(int length)` | `WHERE length > ?` |
| `GreaterThanEqual` | `findByLengthGreaterThanEqual(int length)` | `WHERE length >= ?` |
| `Between` | `findByLengthBetween(int min, int max)` | `WHERE length BETWEEN ? AND ?` (both ends included) |

### More than one condition

| Keyword | Example | SQL, roughly |
|---|---|---|
| `And` | `findByFirstNameAndLastName(String firstName, String lastName)` | `WHERE first_name = ? AND last_name = ?` |
| `Or` | `findByFirstNameOrLastName(String firstName, String lastName)` | `WHERE first_name = ? OR last_name = ?` |

Each condition can have its own keyword: `findByRentalRateAndLengthLessThan(BigDecimal rentalRate, int length)`.

### Following a relationship

When a field is another entity (a `@ManyToOne`), the name can walk into it: the field's name, then a field of that entity.

| Example | Reads as | SQL, roughly |
|---|---|---|
| `findByCountryName(String name)` in `CityRepository` | a city → its `country` → that country's `name` | `LEFT JOIN country ... WHERE country.country = ?` |

A name can't load the related rows **with** the list in one query. For that, write a `LEFT JOIN FETCH` in [JPQL](/handouts/jpql#the-one-you-ll-need-most-left-join-fetch).

### Empty values

| Keyword | Example | SQL, roughly |
|---|---|---|
| `IsNull` | `findByShippedDateIsNull()` | `WHERE shipped_date IS NULL` |
| `IsNotNull` | `findByShippedDateIsNotNull()` | `WHERE shipped_date IS NOT NULL` |

No parameter: there's nothing to compare with.

### Sorting and limiting

| Keyword | Example | SQL, roughly |
|---|---|---|
| `OrderBy...Asc` | `findByLastNameOrderByFirstNameAsc(String lastName)` | `WHERE last_name = ? ORDER BY first_name` |
| `OrderBy...Desc` | `findByTitleContainingOrderByLengthDesc(String text)` | `... ORDER BY length DESC` |
| `Top` | `findTop5ByOrderByLengthDesc()` | `ORDER BY length DESC LIMIT 5` |

`OrderBy` always comes **last** in the name. To sort every row with no `WHERE`, write `findAllByOrderByTitleAsc()`.

### Other starts

| Start | Example | Returns |
|---|---|---|
| `countBy` | `long countByLastName(String lastName)` | how many rows match: `SELECT COUNT(...)` |
| `existsBy` | `boolean existsByLastName(String lastName)` | `true` if at least one row matches |
| `deleteBy` | `void deleteByLastName(String lastName)` | nothing: deletes **every** row that matches. The service method that calls it needs `@Transactional` |

## When the name is wrong

Spring checks every derived query **when the app starts**, so a mistake stops the app before any request comes in. Read the console from the first `Caused by:`:

```text
No property 'lastname' found for type 'Actor'; Did you mean 'lastName'
```

- **`No property 'lastname' found`:** the name doesn't match a field. Check the spelling and the capital letters against the field in your model class, not the column in the database.
- **The app starts but returns the wrong rows:** read the SQL that Spring prints in the console (with `spring.jpa.show-sql=true`). It shows exactly what your name turned into.

> [!TIP] Case in our MySQL
> Our MySQL databases already compare text without caring about case, so `findByLastName("guiness")` finds GUINESS even without `IgnoreCase`. Add `IgnoreCase` anyway when case shouldn't matter: other databases do care.

## Keep names short

A name with one or two conditions is easy to read. If it grows past that, like `findByFirstNameContainingIgnoreCaseAndLastNameStartingWithOrderByLastNameAsc`, think about whether the API really needs it. If it does, write it in [JPQL](/handouts/jpql) and give the method a short name.

## More information

The official Spring Data JPA documentation has every keyword and more examples:

- [JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html){target="_blank"}: the full keyword table, with the SQL each one becomes
- [Defining Query Methods](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html){target="_blank"}: how Spring reads a method name, plus sorting and limiting
- [Repository Query Keywords](https://docs.spring.io/spring-data/jpa/reference/repositories/query-keywords-reference.html){target="_blank"}: a short list of every start (`findBy`, `countBy`, `existsBy`...) and keyword
