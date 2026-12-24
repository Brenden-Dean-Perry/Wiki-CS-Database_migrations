# Database Migrations

A **database migration** is a small, versioned change to a database, saved as a file and applied in a fixed order.

If you have used Git, the idea is familiar. Git records how your code changed, one commit at a time. Migrations record how your database changed, one file at a time. Start with an empty database, apply every migration in order, and you get the current structure.

The comparison breaks down in one important way. You can check out an old commit at any time, because Git only replaces files. A database holds live data, so a migration changes it **in place**, and some changes cannot be undone.

> **Two meanings of "migration".** The term can also mean moving a whole database to another server or product, such as from Oracle to PostgreSQL. This guide covers the first meaning, sometimes called **schema migration**.

## What problem do migrations solve?

A database's **schema** is its structure. It includes tables, columns, and types, but also **constraints** (rules the data must follow, such as "every customer needs a name") and **indexes** (structures that make searches faster). Application code depends on it. If the code reads `customers.email`, that column must exist in every database the code runs against: each developer's machine, the test server, and production.

| Without migrations | With migrations |
| --- | --- |
| Someone runs `ALTER TABLE` by hand on production | The change is a file, reviewed and committed with the code |
| "Did anyone add that column to the test server?" | Each database records which changes it has received |
| A new developer asks for a copy of someone's database | A new developer runs every migration and gets the same schema |
| Changes are applied in a different order in each place | Every database follows the same order |

## Why were they created?

When a schema rarely changes, making each change by hand is manageable. It becomes a problem when a team releases software in small, frequent steps, because the schema then has to change almost as often as the code. Migrations bring the habits already used for code to the database: version control, review, automation, and repeatability.

## A first example

Here are two migrations. This SQL runs in both SQL Server and PostgreSQL.

**`V001__create_customers.sql`**

```sql
CREATE TABLE customers (
    id   INT          NOT NULL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

**`V002__add_customer_email.sql`**

```sql
ALTER TABLE customers ADD email VARCHAR(255) NULL;
```

- **The version** (`V001`, `V002`) sets the order. `V002` changes a table that `V001` creates, so it must run second.
- **The description** tells people what the file does. Naming rules vary by tool, but nearly all of them combine a version with a description.
- **The content** is the *change*, not the final result. `V002` doesn't repeat the table definition. It only says what is different.
- **`NULL`** lets existing customers have no email. The table may already contain rows, and the migration has to work for those too.

A **migration tool** applies the files. It keeps a list of applied versions in a table inside the database, and runs only what is missing:

| Database | Already applied | The tool runs |
| --- | --- | --- |
| New developer's machine | nothing | `V001`, then `V002` |
| Production | `V001` | `V002` |
| Test server | `V001`, `V002` | nothing |

All three finish with the same schema, although they started in different places. That is the central idea of migrations.

## Guide

Read the first two pages in order. Pages 3 and 4 matter once the database has real users, and page 5 once several people are changing it.

1. [How Migrations Work](docs/01-How-Migrations-Work.md): the history table, what happens during a run, failures, and the alternative state-based approach
2. [Writing Migrations](docs/02-Writing-Migrations.md): schema and data changes, existing rows, and how to undo a change
3. [Changing a Live Database](docs/03-Changing-a-Live-Database.md): why migrations block other queries, and how to change large tables
4. [Expand and Contract](docs/04-Expand-and-Contract.md): making breaking changes, such as a rename, without downtime
5. [Migrations in a Team](docs/05-Migrations-in-a-Team.md): version conflicts, testing, deployment, and drift
