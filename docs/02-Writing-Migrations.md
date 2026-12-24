# Writing Migrations

[← Database Migrations](../README.md) | [Previous: How Migrations Work](01-How-Migrations-Work.md) | [Next: Changing a Live Database →](03-Changing-a-Live-Database.md)

A good migration does one thing, works on tables that already contain data, and has a plan for when it goes wrong.

## Do one thing per migration

`V004__add_orders_table.sql` is easy to review, and if it fails you know what failed. `V004__march_changes.sql`, with twelve unrelated changes, is neither.

"One thing" means one *logical* change, not one statement. Creating a table together with its foreign key is a single change.

## Remember the existing rows

The most common mistake is testing a migration on an empty table. This works when `customers` has no rows and fails when it has any:

```sql
ALTER TABLE customers ADD status VARCHAR(20) NOT NULL;
```

`NOT NULL` says that every row must have a value, but the statement doesn't say what value the existing rows should get. The database can only refuse. There are two ways to fix it.

### One value for every row: use a default

```sql
-- PostgreSQL
ALTER TABLE customers ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'active';

-- SQL Server
ALTER TABLE customers
    ADD status VARCHAR(20) NOT NULL
    CONSTRAINT df_customers_status DEFAULT 'active';
```

SQL Server stores a default as a constraint with its own name. If you don't choose the name, SQL Server generates one, such as `DF__customers__statu__3B75D760`, which can be different in every database. A later migration can't easily refer to it, so name it yourself.

**The default doesn't only fill in old rows. It stays, and applies to every future insert that leaves out `status`.** Sometimes you want that. If you don't, it can hide a bug: code that forgets to set the status gets `active` instead of an error. In that case, remove the default once all the application code supplies a value:

```sql
-- PostgreSQL
ALTER TABLE customers ALTER COLUMN status DROP DEFAULT;

-- SQL Server
ALTER TABLE customers DROP CONSTRAINT df_customers_status;
```

### A different value for each row: use three steps

Add the column as nullable, fill it in, then add the rule. Here, customers with an email address prefer email, and the rest prefer post.

**PostgreSQL**

```sql
ALTER TABLE customers ADD COLUMN contact_method VARCHAR(10) NULL;

UPDATE customers
SET contact_method = CASE WHEN email IS NULL THEN 'post' ELSE 'email' END;

ALTER TABLE customers ALTER COLUMN contact_method SET NOT NULL;
```

**SQL Server**

```sql
ALTER TABLE customers ADD contact_method VARCHAR(10) NULL;
GO

UPDATE customers
SET contact_method = CASE WHEN email IS NULL THEN 'post' ELSE 'email' END;

ALTER TABLE customers ALTER COLUMN contact_method VARCHAR(10) NOT NULL;
```

`GO` matters in the SQL Server version. SQL Server compiles a whole **batch** (a group of statements sent together) before running it. Without `GO`, it checks the `UPDATE` while `contact_method` doesn't exist yet, and reports `Invalid column name`. `GO` ends the batch. It is not a T-SQL statement but an instruction to the client program, so check that your migration tool understands it.

## Schema changes and data changes

The `UPDATE` above is a **data migration**: it changes rows, not structure. Filling in a new column for existing rows is called a **backfill**.

| | Schema migration | Data migration |
| --- | --- | --- |
| Changes | Tables, columns, constraints, indexes | The rows inside them |
| Typical statements | `CREATE`, `ALTER`, `DROP` | `INSERT`, `UPDATE`, `DELETE` |
| Running time depends on | The kind of change, and sometimes the table size | The number of rows |

On a small table, one migration can do both. On a large one, separate them, because a long `UPDATE` in the same transaction makes the schema change hold its locks for longer. [Changing a Live Database](03-Changing-a-Live-Database.md#backfilling-in-batches) shows how.

Write data migrations in plain SQL where you can, instead of calling your application's own classes. A migration must still work years later, when a new developer runs all of them from the start. The application code will have changed by then. The SQL in the file won't have.

## Undoing a migration

Many tools let you pair each migration (the **up**) with one that reverses it (the **down**):

**PostgreSQL**

```sql
-- up
ALTER TABLE customers ADD COLUMN loyalty_points INT NOT NULL DEFAULT 0;

-- down
ALTER TABLE customers DROP COLUMN loyalty_points;
```

**SQL Server**

```sql
-- up
ALTER TABLE customers
    ADD loyalty_points INT NOT NULL
    CONSTRAINT df_customers_loyalty_points DEFAULT 0;

-- down
ALTER TABLE customers DROP CONSTRAINT df_customers_loyalty_points;
ALTER TABLE customers DROP COLUMN loyalty_points;
```

SQL Server won't drop a column while a constraint still depends on it, so the default has to go first.

This is useful during development. In production it has a serious limit: **a down migration can restore the structure, but not the data.**

| Up | Down | What is lost |
| --- | --- | --- |
| Add a column | Drop it | Everything written to the column since |
| Drop a column | Add it again | Everything it held. It comes back empty |
| Merge `first_name` and `last_name` | Split them again | The boundary. Is "Mary Ann Lee" `Mary Ann` + `Lee`, or `Mary` + `Ann Lee`? |

For this reason, many teams **roll forward** in production. They leave the faulty migration in the history and fix the problem with a new one. The fix then goes through the same review and testing as any other change, while a down migration is easy to write and never try.

Rolling forward doesn't bring back deleted data either. Only a backup, or a copy made beforehand, can do that. So before a destructive migration, make sure that a recent backup exists *and that you have practiced restoring it*. Better still, delay the destructive step until you are sure nothing needs the data, as [Expand and Contract](04-Expand-and-Contract.md) explains.

## Checklist

- [ ] It makes one logical change, and the name says what
- [ ] It works on a table with existing rows, including `NULL`s and duplicates
- [ ] It has been run on a copy with realistic data, not only an empty database
- [ ] Any generated SQL has been read
- [ ] If it deletes anything, there is a tested way to get it back

[← Database Migrations](../README.md) | [Previous: How Migrations Work](01-How-Migrations-Work.md) | [Next: Changing a Live Database →](03-Changing-a-Live-Database.md)
