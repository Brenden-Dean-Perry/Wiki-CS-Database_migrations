# Expand and Contract

[← Database Migrations](../README.md) | [Previous: Changing a Live Database](03-Changing-a-Live-Database.md) | [Next: Migrations in a Team →](05-Migrations-in-a-Team.md)

Some changes are fast for the database but break the application. **Expand and contract**, also called **parallel change**, makes them safe by splitting one breaking change into several harmless ones.

## The problem

Suppose you want to rename `name` to `full_name`. The database can do it almost instantly:

```sql
-- PostgreSQL
ALTER TABLE customers RENAME COLUMN name TO full_name;

-- SQL Server
EXEC sp_rename 'customers.name', 'full_name', 'COLUMN';
```

But the database and the code can't change at exactly the same instant. In a **rolling deployment**, servers are updated one at a time, so old and new code run side by side for a while. Whichever goes first, something fails:

| Order | What breaks |
| --- | --- |
| Migrate first | Old code still asks for `name`, which is gone |
| Deploy first | New code asks for `full_name`, which doesn't exist yet |

## The idea

- **Expand:** add the new structure beside the old one.
- **Move:** shift the data and the code across gradually.
- **Contract:** remove the old structure once nothing uses it.

It is like replacing a bridge by building the new one alongside, moving the traffic over, and only then demolishing the old one. The comparison leaves out one thing: while both columns exist, they must hold the same data, so the code has to write to both.

## The rename, step by step

Seven steps alternate between migrations, which change the database, and deployments, which change the code. There are four versions of the code:

| Code version | Writes | Reads |
| --- | --- | --- |
| **A** (original) | `name` | `name` |
| **B** | both | `name` |
| **C** | both | `full_name` |
| **D** (final) | `full_name` | `full_name` |

### Expand

**Step 1, migration: add the new column.** It must be nullable, because version A doesn't know about it and won't fill it in.

```sql
ALTER TABLE customers ADD full_name VARCHAR(100) NULL;
```

### Move

**Step 2, deployment: version B writes to both columns.** For example:

```sql
INSERT INTO customers (id, name, full_name)
VALUES (501, 'Ana Silva', 'Ana Silva');
```

Wait until B is running on *every* server. If one server still runs A, it can add or change a customer after the next step has passed that row, and `full_name` will be missing or out of date.

**Step 3, migration: copy the old rows, then require a value.** New rows are now correct, but those from before step 2 are not. [Backfill in batches](03-Changing-a-Live-Database.md#backfilling-in-batches), then [make `full_name` `NOT NULL`](03-Changing-a-Live-Database.md#adding-rules-to-existing-data).

**Step 4, deployment: version C reads `full_name`.** It still writes to both columns. If C has a bug, you can go back to B, and `name` will be up to date.

### Contract

**Step 5, migration: make the old column optional.** `name` is still `NOT NULL`, so without this step, version D's first insert would fail.

```sql
-- PostgreSQL
ALTER TABLE customers ALTER COLUMN name DROP NOT NULL;

-- SQL Server
ALTER TABLE customers ALTER COLUMN name VARCHAR(100) NULL;
```

**Step 6, deployment: version D stops using `name`.**

```sql
INSERT INTO customers (id, full_name)
VALUES (502, 'Ben Okafor');
```

**Step 7, migration: drop the old column.** Wait first, perhaps for days. This is the only step that destroys data.

```sql
ALTER TABLE customers DROP COLUMN name;
```

## Which versions are safe at each point?

The method works because each schema supports the code running before *and* after the next deployment:

| Schema after | A | B | C | D | Why |
| --- | --- | --- | --- | --- | --- |
| Step 1 | ✅ | ✅ | ❌ | ❌ | C and D would find old rows with no `full_name` |
| Step 3 | ❌ | ✅ | ✅ | ❌ | A's inserts have no `full_name`. D's have no `name` |
| Step 5 | ❌ | ✅ | ✅ | ✅ | D's inserts are now allowed |
| Step 7 | ❌ | ❌ | ❌ | ✅ | `name` is gone |

The table also shows how far you can go back. **Returning one version is safe until step 7. Returning further needs preparation:**

- **To A, after step 3:** first allow `NULL` in `full_name` again, or A's inserts will fail. You will also have to repeat the backfill later.
- **To B, after D has run:** customers added by D have no `name`, and those it changed have an old one. First return to C, then copy `full_name` back to `name`.

Make the same kind of table for your own plan. If a deployment's old and new versions don't both have a ✅ in the row before it, the plan is missing a step.

## Before you use it

- **Code that doesn't name its columns can break even in step 1.** In SQL Server, `INSERT INTO customers VALUES (…)` fails when a column is added, because the number of values no longer matches. In both databases, `SELECT *` returns one more column than before. List the columns explicitly.
- **It is a lot of work for a rename.** A short maintenance window, or keeping the old name, may be the better decision. The benefit is greater when you change a column's type, split a column, or move data to another table, and the same steps apply.

[← Database Migrations](../README.md) | [Previous: Changing a Live Database](03-Changing-a-Live-Database.md) | [Next: Migrations in a Team →](05-Migrations-in-a-Team.md)
