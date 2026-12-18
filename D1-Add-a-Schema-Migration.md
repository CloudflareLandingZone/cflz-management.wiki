# Task: add a D1 schema migration

| | |
|---|---|
| **Product** | Cloudflare D1 |
| **File you add** | `deployment/layers/d1/migrations/<database_key>/<0000>_<description>.sql` |
| **Layer** | `d1` (tier 2) |
| **Runs** | After every `d1` apply, by `.github/scripts/d1-migrations.sh` |
| **Prerequisite** | The database key is in `d1.tfvars` |

Add a new numbered SQL file to the database's folder. The folder name is the key
from `d1.tfvars`, not the database name.

```
deployment/layers/d1/migrations/orders/
├── 0001_initial_schema.sql      already applied
└── 0002_add_status_index.sql    new
```

```sql
-- 0002_add_status_index.sql
ALTER TABLE orders ADD COLUMN status TEXT NOT NULL DEFAULT 'new';
CREATE INDEX IF NOT EXISTS orders_status ON orders (status);
```

This is the one task where you edit under `deployment/layers/` rather than
`deployment/accounts/`. Schema is code, and every account running the same
workload gets the same schema.

## How it runs

1. The `d1` layer applies as usual.
2. In the same job, `d1-migrations.sh` reads the layer's `d1_databases` output.
3. For each key that has a folder, it checks every file name first. If anything is
   wrong, nothing is applied.
4. It runs `wrangler d1 migrations apply` for each database, one at a time.
5. wrangler records each file name in a `d1_migrations` table inside the database.
   A file already recorded is skipped, so a re-run does nothing new.

A plan with no changes still runs this step once you approve the apply. So a pull
request that only adds a migration still needs a `d1` apply.

## Steps

1. Find the next number in the folder. Use four digits: `0002`, `0003`.
2. Name the file `<0000>_<description>.sql`, for example `0002_add_status_index.sql`.
3. Write the SQL. Use `IF NOT EXISTS` where SQLite allows it, so a half-applied file
   can be run again.
4. Keep the running Worker working. Add a column before code reads it. Drop one only
   after code has stopped using it.
5. Open a pull request and get it reviewed and merged. Say in it if the file removes
   data.
6. Run `Terraform Apply` with `layer` set to `d1`. A layer change selects every
   account. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
7. Approve each account's `d1` apply. The plan will usually say no changes.
8. Read the migration step in the job log. It ends with `D1 migrations complete`.
9. If the Worker needs the new schema, deploy it after this, through `workers`.

To check first without applying, the script has a `DRY_RUN=1` mode. See
`deployment/layers/d1/migrations/README.md`. It needs the layer's state, so in
practice it runs inside the pipeline.

## Rules for file names

| Rule | Why |
|---|---|
| Never rename an applied file. | wrangler would apply it again under the new name. |
| Never edit an applied file. | wrangler skips a recorded name, so the edit never runs. Add a new file instead. |
| One file per number. | Two files sharing a number have no fixed order. |
| No empty files. | wrangler would record it as applied and use up the number. |
| Only `*.sql` files count. | Anything else in the folder is ignored. |

## Destructive statements

The script warns, but does not stop, on `DROP TABLE`, `DROP INDEX`, `DROP VIEW`,
`DROP COLUMN`, `TRUNCATE` and `DELETE FROM`. The warning repeats on every run while
that file is in the folder.

There is no rollback. D1 Time Travel can restore a database to an earlier point, but
that rewinds every write since, not just the migration. Decide in the pull request.

## Migrations are shared by every account

The `migrations/` folder sits in the layer, so every account sees it.

- An account with no D1 databases is not touched.
- An account that declares any D1 database must declare every key that has a
  folder. Otherwise its `d1` run fails with the orphan error below.

So before adding a folder for a new key, check which other accounts have a
`d1.tfvars`. Each of them needs that key too, or a different key name.

## What the migration step will refuse

These come during the apply, after Terraform has already applied the `d1` layer.
The failed job stops the run, so `workers` in tier 3 does not deploy.

| Message | Fix |
|---|---|
| `names no database in this account's d1_databases - its migrations never run` | A folder under `migrations/` has no matching key in this account's `d1.tfvars`. Add the key, or rename the folder to the right key. |
| `is not named <0000>_<description>.sql` | Rename the new file: four digits, an underscore, then letters, digits, `.`, `_` or `-`. |
| `share the number` | Two files have the same number. Renumber the new one. |
| `is empty - wrangler would record it as applied and apply nothing` | Put the SQL in the file, or remove it. |
| `has migrations that remove data. D1 cannot be rolled back` | A warning, not an error. Check the named file is meant to remove data. |

A database with no folder is skipped with a notice, not an error.

## Related

- [Layer: D1](Layer-D1)
- [Add a database and bind it to a Worker](D1-Add-a-Database)
- [Layer: Workers](Layer-Workers)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
- `deployment/layers/d1/migrations/README.md` in the repository
