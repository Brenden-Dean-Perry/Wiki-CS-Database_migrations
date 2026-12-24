# Changing a Live Database

[← Database Migrations](../README.md) | [Previous: Writing Migrations](02-Writing-Migrations.md) | [Next: Expand and Contract →](04-Expand-and-Contract.md)

A migration that takes a moment on your machine can still stop a production system. There are two separate reasons:

1. **Locks:** the migration blocks other queries while it runs. This page covers that problem.
2. **Compatibility:** the migration succeeds, but the application code running at that moment doesn't match the new schema. [Expand and Contract](04-Expand-and-Contract.md) covers that one.

If you can stop the application during the change, neither matters much. A short maintenance window is often the simplest option. These two pages are for when you can't.

## Why migrations block queries

A **lock** is how a database stops two operations from interfering with each other. Most `ALTER TABLE` statements need the strongest kind, which even blocks reading. PostgreSQL calls it `ACCESS EXCLUSIVE`, and SQL Server calls it a **schema modification** (`Sch-M`) lock.

The time the statement *holds* the lock is only half of the problem. The time it *waits* for the lock matters too:

| Time | Event | Effect |
| --- | --- | --- |
| 0 s | A report starts reading `customers`. It will take 10 minutes | Others can still read and write |
| 5 s | `ALTER TABLE customers …` starts. It must wait for the report | The migration is queued |
| 6 s | A web request reads `customers` | It queues **behind the migration** |
| 7 s and on | More requests arrive | They queue too. The site appears to be down |

The `ALTER TABLE` itself might need only a few milliseconds. It is like a queue at a shop counter: the person at the front is waiting for something from the back room, and everyone behind them waits too, even those with a quick question.

The protection is a **lock timeout**, which makes the migration give up after waiting for a set time. The queue behind it is then held up for three seconds here, not ten minutes, and you can try again at a quieter moment.

```sql
-- PostgreSQL
SET lock_timeout = '3s';

-- SQL Server (milliseconds)
SET LOCK_TIMEOUT 3000;
```

## Which changes are slow?

What matters is whether the database only updates its description of the table (its **metadata**) or must also read or rewrite every row.

| Change | Work needed | On a large, busy table |
| --- | --- | --- |
| Add a nullable column with no default | Metadata only | Fast once it has the lock |
| Add a `NOT NULL` column with a constant default, such as `0` | PostgreSQL: metadata only. SQL Server: depends on the edition | Check your SQL Server edition first |
| Add a column with a different default for each row, such as a random ID | Writes every row | Add it as nullable, then [backfill in batches](#backfilling-in-batches) |
| Add `NOT NULL` to an existing column | Reads every row to check it | See [Adding rules to existing data](#adding-rules-to-existing-data) |
| Create an index | Reads every row | Use the [online form](#building-indexes) |
| Change a column's type | Often rewrites every row | Use [expand and contract](04-Expand-and-Contract.md) |
| Rename or drop a column | Metadata only | Fast, but **breaks running code**. Use [expand and contract](04-Expand-and-Contract.md) |

### Building indexes

A normal `CREATE INDEX` blocks writes to the table until it finishes. Both databases can build an index while writes continue, at the cost of taking longer overall:

```sql
-- PostgreSQL: cannot run inside a transaction
CREATE INDEX CONCURRENTLY ix_customers_email ON customers (email);

-- SQL Server: Enterprise edition, Azure SQL Database, and Azure SQL Managed Instance
CREATE INDEX ix_customers_email ON customers (email) WITH (ONLINE = ON);
```

If PostgreSQL's concurrent build fails, it leaves behind an index marked `INVALID`. Drop it before you try again.

### Backfilling in batches

One `UPDATE` across ten million rows keeps all of them locked until it commits. SQL Server may go further. When one statement collects about 5,000 locks on a table, it can swap them for a single lock on the **whole table**, which is called **lock escalation**.

The answer is to work in **batches**: update a small group of rows, commit, and repeat. Each lock is short, and other work can happen in between. These examples copy `name` into a new column, `full_name`, 1,000 `id` values at a time. That stays well below SQL Server's limit.

**PostgreSQL**

```sql
DO $$
DECLARE
    batch_start INT := 0;
    max_id      INT;
BEGIN
    SELECT COALESCE(MAX(id), 0) INTO max_id FROM customers;

    WHILE batch_start < max_id LOOP
        UPDATE customers
        SET full_name = name
        WHERE id > batch_start AND id <= batch_start + 1000;

        COMMIT;
        batch_start := batch_start + 1000;
    END LOOP;
END $$;
```

**SQL Server**

```sql
DECLARE @batch_start INT = 0;
DECLARE @max_id INT = (SELECT COALESCE(MAX(id), 0) FROM customers);

WHILE @batch_start < @max_id
BEGIN
    -- Outside a transaction, each UPDATE commits by itself
    UPDATE customers
    SET full_name = name
    WHERE id > @batch_start AND id <= @batch_start + 1000;

    SET @batch_start += 1000;
END;
```

- **Both assume positive `id` values.**
- **Run them outside a transaction.** If the migration tool wraps the script in one, PostgreSQL rejects the `COMMIT`, and SQL Server keeps every lock until the end, which defeats the purpose.
- **They are idempotent**, meaning that running them twice gives the same result as running them once. If one stops halfway, you can start it again.

### Adding rules to existing data

Once the backfill is done, `full_name` can become `NOT NULL`. Normally the database checks every row while holding a strong lock. PostgreSQL can split the work in two: enforce the rule for new writes now, then check the old rows under a weaker lock that allows reads and writes.

```sql
-- PostgreSQL 18 and later

-- 1. Enforce for new writes. Skips existing rows, so it is fast
ALTER TABLE customers
    ADD CONSTRAINT nn_customers_full_name NOT NULL full_name NOT VALID;

-- 2. Check existing rows while reads and writes continue
ALTER TABLE customers VALIDATE CONSTRAINT nn_customers_full_name;
```

- **Commit step 1 before starting step 2.** A lock is held until its transaction ends. In one transaction, the strong lock from step 1 would last through the slow check in step 2.
- **Backfill first.** `NOT VALID` only skips the check of rows that nobody touches. Any `UPDATE` to a row that breaks the rule fails, even if it changes a different column.

Earlier PostgreSQL versions don't accept `NOT VALID` here. They can reach the same result with a temporary `CHECK (full_name IS NOT NULL) NOT VALID` constraint: validate it, run `SET NOT NULL`, then drop it.

SQL Server can change the column **online**, in the editions that support online indexes. In other editions, leave out `WITH (ONLINE = ON)` and run it at a quiet time.

```sql
-- SQL Server
ALTER TABLE customers
    ALTER COLUMN full_name VARCHAR(100) NOT NULL WITH (ONLINE = ON);
```

## References

- PostgreSQL: [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html) and [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
- SQL Server: [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql), [online index operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/perform-index-operations-online), and [lock escalation](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/resolve-blocking-problems-caused-lock-escalation)

[← Database Migrations](../README.md) | [Previous: Writing Migrations](02-Writing-Migrations.md) | [Next: Expand and Contract →](04-Expand-and-Contract.md)
