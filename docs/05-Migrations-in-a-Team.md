# Migrations in a Team

[← Database Migrations](../README.md) | [Previous: Expand and Contract](04-Expand-and-Contract.md)

Migrations are ordered, but people work in parallel. Most team problems come from that mismatch.

## When two people add a migration

Ana and Ben both branch from `main`, where the latest migration is `V007`. Each adds a `V008`:

```text
main:   … V007
Ana:    … V007, V008__add_invoices.sql
Ben:    … V007, V008__add_customer_notes.sql
```

The file names differ, so Git merges both branches without a conflict. The problem appears later, when the tool finds two migrations with the same version.

| Numbering | Example | Trade-off |
| --- | --- | --- |
| Sequential | `V008` | Easy to read. Collisions are common, but obvious |
| Timestamp | `V20260314_1102` | Collisions are rare, but migrations can arrive **out of order** |

*Out of order* means that a migration with an earlier version is merged after a later one has already run. If Ben's 11:02 migration is merged after Ana's 15:30 one has reached production, the tool finds a pending migration older than the current version. Depending on its settings, it reports an error, skips the file, or runs it late.

Running it late is harmless if the two are independent. It is not if they touch the same table, because production then runs them in one order and a new database in the other. With either scheme, the safest habit is the same: **before merging, update from `main` and give your unmerged migration the newest version.** This doesn't break the rule about [never editing an applied migration](01-How-Migrations-Work.md#never-edit-an-applied-migration), as long as it has run only on your machine. Reset your local database afterwards. If your tool generates migrations, remove yours and generate it again instead of renaming the file, because the generated files may also record what came before them.

## Testing in continuous integration

**Continuous integration** (CI) runs automated checks on each proposed change. Two checks catch different mistakes:

| Check | Catches |
| --- | --- |
| Run every migration on an empty database | Syntax errors, duplicate versions, wrong order |
| Run only the new migrations on a copy at production's version, with realistic data | `NOT NULL` failures, duplicates that break a unique constraint, slow statements |

Use the same database product and version as production. If the copy contains personal data, **anonymize** it first.

## Deploying migrations

There are two common places to run them:

| | When the application starts | As a separate deployment step |
| --- | --- | --- |
| Setup | Very simple | Needs a step in the pipeline |
| Several servers | All try at once, so the tool needs a [migration lock](01-How-Migrations-Work.md#what-happens-during-a-run) | Runs once |
| If it fails | The application may not start | The deployment stops, and the old version keeps running |
| Database permissions | The application's account needs to alter tables | Only the deployment account does |

Running at startup is fine for development and small applications. For production, a separate step is usually better, and permissions are a strong reason. If an attacker takes control of an application whose account can't alter or drop tables, there is less damage they can do.

## Drift

**Schema drift** is when a database's real schema no longer matches what its migrations would produce. The usual cause is a manual fix: someone adds an index to production during an incident and never records it.

Drift is a problem because migrations assume a known starting point. A later `CREATE INDEX` with the same name works everywhere except production, where it fails.

- **Prevent it** by limiting who can change the production schema directly.
- **Detect it** by building a database from the migrations and comparing its schema with production's. Many tools can do this.
- **Repair it** by writing a migration for the manual change, so that every database gets it. Production already has the change, so the migration must allow for that, for example with PostgreSQL's `CREATE INDEX IF NOT EXISTS`, or an `IF NOT EXISTS (…)` check in SQL Server.

Such checks compare only the *name*. If an index called `ix_customers_email` exists with different columns, the check passes and the difference remains. Use them to repair known drift, not in every migration, where they can hide it.

## Starting with an existing database

You don't need to recreate years of history to adopt migrations. Create a **baseline**, a first migration that contains the whole current schema:

1. Export the production schema as `V001__baseline.sql`. Leave out customer and business data, but include any **lookup data** the application can't run without, such as a list of country codes.
2. In existing databases, mark `V001` as applied *without running it*. Their tables already exist.
3. In new databases, run it normally.
4. Make every later change as a migration, starting with `V002`.

Before step 2, compare each existing database with the baseline. Marking it as applied is a claim that they match, and any drift you miss will surface in a later migration.

The same technique helps when a project has collected hundreds of migrations and creating a new database has become slow. Replacing the old ones with a single baseline is called **squashing**:

1. Check that every database you want to keep has applied all the migrations being replaced. One that is only halfway through would have no way to get the rest.
2. Replace those files with a baseline of the schema they produce, including any lookup data they inserted.
3. In existing databases, mark the baseline as applied without running it. Their history still lists the old files, which no longer exist, so check how your tool handles that. Many have a command for it.
4. In new databases, run the baseline normally.

[← Database Migrations](../README.md) | [Previous: Expand and Contract](04-Expand-and-Contract.md)
