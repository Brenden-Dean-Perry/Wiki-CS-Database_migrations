# How Migrations Work

[← Database Migrations](../README.md) | [Next: Writing Migrations →](02-Writing-Migrations.md)

Migration tools differ in commands and file formats, but most share the same three parts:

1. **Migration files**, stored in version control with the application code
2. **A history table**, stored in the database being changed
3. **A runner**, which compares the two and applies what is missing

Flyway, Liquibase, Entity Framework Core, and Rails migrations all follow this model. Some use SQL files. Others use code that generates SQL.

Some tools vary it. Alembic, for example, stores only the *latest* revision in the database. Each of its files names the one before it, so the tool can follow those links to work out what is missing.

## The history table

The **history table** records which migrations this particular database has received. A simplified one looks like this:

| version | description | checksum | applied_at |
| --- | --- | --- | --- |
| 001 | create customers | `9f2c…` | 2026-03-02 09:14 |
| 002 | add customer email | `41ab…` | 2026-03-09 16:40 |

The **checksum** is a short fingerprint calculated from a file's contents. If the file changes, so does its checksum. Not every tool stores one.

The table lives in the database, not with the code, because each database may have received different migrations. The files say what *should* happen. The history table says what *has* happened here.

A migration that has a file but no history row is **pending**.

## What happens during a run

```mermaid
flowchart TD
    A[Take the migration lock] --> B[Read the history table]
    B --> C{Do applied files still<br/>match their checksums?}
    C -- No --> X[Report an error]
    X --> Z
    C -- Yes --> D{Any pending<br/>migrations?}
    D -- No --> Z[Release the lock]
    D -- Yes --> E[Run the next one]
    E --> F{Succeeded?}
    F -- Yes --> G[Add its history row]
    G --> D
    F -- No --> Y[Report an error.<br/>Later migrations do not run]
    Y --> Z
```

Not every tool does all of this. Two steps need explaining:

- **The migration lock** stops two runners from working at once. Without it, two servers starting together could both see `V003` as pending and both try to run it.
- **The checksum comparison** detects an applied file that was edited later. Its checksum no longer matches the stored one, so the tool stops. The next section explains why that matters.

## Never edit an applied migration

Suppose `V002` added `email` as `VARCHAR(255)`, and production has already run it. You then edit the file to say `VARCHAR(320)`.

| Database | What happens | Result |
| --- | --- | --- |
| Production | `V002` is already in its history, so it is skipped | `VARCHAR(255)` |
| New developer's machine | Runs the edited file | `VARCHAR(320)` |

The two databases now differ, even though both report version 2. To avoid this, treat a migration as **immutable** (never changed) once it has run anywhere other than your own machine. Make the correction in a new migration, `V003`, which every database will run.

## When a migration fails

A migration may contain several statements. If the third fails, you don't want to keep the first two.

A **transaction** groups statements so that either all of them take effect or none do. SQL Server and PostgreSQL both support **transactional DDL**, meaning that most schema changes can be part of a transaction. (**DDL**, Data Definition Language, is the part of SQL that changes structure, such as `CREATE` and `ALTER`.) The tool can put the migration and its history row in one transaction:

**PostgreSQL**

```sql
BEGIN;

ALTER TABLE customers ADD COLUMN phone VARCHAR(30) NULL;
INSERT INTO migration_history (version, description, checksum, applied_at)
VALUES ('003', 'add customer phone', 'c07e…', CURRENT_TIMESTAMP);

COMMIT;
```

**SQL Server**

```sql
SET XACT_ABORT ON;  -- roll back the whole transaction on a run-time error
BEGIN TRANSACTION;

ALTER TABLE customers ADD phone VARCHAR(30) NULL;
INSERT INTO migration_history (version, description, checksum, applied_at)
VALUES ('003', 'add customer phone', 'c07e…', SYSUTCDATETIME());

COMMIT TRANSACTION;
```

If either statement fails, the column and the history row both disappear. The history therefore never claims something that didn't happen.

There are limits:

- **Some statements can't run inside a transaction.** One example is PostgreSQL's `CREATE INDEX CONCURRENTLY`, covered in [Changing a Live Database](03-Changing-a-Live-Database.md#building-indexes). Put such a statement in a migration of its own, and use your tool's option to turn off the transaction.
- **Some databases don't have transactional DDL.** MySQL, for example, commits each schema change immediately. A failed migration there can be left half applied, and someone must repair it by hand.

This is one reason to keep each migration small: there is less to untangle when something goes wrong.

## Migration-based and state-based approaches

Everything so far is **migration-based** (also called *change-based*): you write the steps. The alternative is **state-based**: you write the schema you want, and a tool compares it with the real database and generates the steps.

It is the difference between giving someone directions and giving them the destination.

| | Migration-based | State-based |
| --- | --- | --- |
| You write | Each change | The final schema |
| Steps are worked out | By you, in advance | By the tool, when it compares |
| Main strength | You control exactly what runs, including changes to data | The full schema is easy to read in one place |
| Main weakness | The current schema is spread over many files | The tool sees *what* differs, not *why* |

That last weakness matters. If `name` is gone and `full_name` has appeared, was the column renamed, or was one dropped and an unrelated one added? The two schemas look the same either way. A wrong guess means dropping a column full of data. Some state-based tools let you record that a change is a rename, but you have to know to do it.

Many tools mix the two. Entity Framework Core, for example, compares your model with its last snapshot to *generate* a migration, which you then review, edit, and commit. The rule for generated migrations is simple: **read them before you run them.**

[← Database Migrations](../README.md) | [Next: Writing Migrations →](02-Writing-Migrations.md)
