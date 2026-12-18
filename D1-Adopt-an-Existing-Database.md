# Task: adopt a D1 database that already exists

| | |
|---|---|
| **Product** | Cloudflare D1 |
| **File you edit** | `deployment/accounts/<account>/d1.tfvars` |
| **Layer** | `d1` (tier 2) |
| **Prerequisite** | You know the database's exact name, jurisdiction and replication mode |

Declare the database in `d1.tfvars` with its exact current name. The next plan finds
it by name and imports it, instead of creating a second, empty one.

```hcl
d1_databases = {
  sessions = {
    name                  = "account-a-sessions"
    jurisdiction          = "eu"
    read_replication_mode = "disabled"
  }
}
```

No UUID is written anywhere. `imports.tf` builds the import ID from the lookup.

## When you need this

- Somebody ran `wrangler d1 create`, or made it in the dashboard.
- The database was declared in `workers.tfvars` before the `d1` layer existed.
- This layer's state was lost. The next plan adopts every declared database again.

## Steps

1. Look up the database in the dashboard: its name, jurisdiction and whether read
   replication is on.
2. Add an entry to `d1.tfvars`. Use the exact `name`. The key is your choice, and
   permanent.
3. Set `jurisdiction` to what the database already has. Leave it out if it has none.
4. Set `read_replication_mode` to what it already has. Use `"disabled"` unless
   somebody turned replicas on.
5. Leave `primary_location_hint` out, or set it. It is ignored after creation, so it
   cannot change an adopted database.
6. If you add a `migrations/<key>/` folder, wrangler runs every file not recorded in
   the database's `d1_migrations` table. Against existing tables, only add files that
   are safe to run again, such as `CREATE TABLE IF NOT EXISTS`.
7. Open a pull request and get it reviewed and merged.
8. Run `Terraform Apply` for the account with `layer` set to `d1`. See
   [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
9. Read the `d1` plan before you approve. See below.

## Reading the first plan

| You see | Meaning |
|---|---|
| One import per database, nothing else | Correct. Approve. |
| An in-place change of `read_replication` to null | `read_replication_mode` is not set. Set it to the current mode and plan again. |
| An in-place change of `read_replication` to another mode | Your `d1.tfvars` disagrees with the dashboard. Fix whichever is wrong. Turning replication off takes up to 24 hours. |
| A `create` instead of an import | The name did not match exactly. Stop and fix `name`. |
| A destroy or replace of `cloudflare_d1_database` | Stop. Do not approve. That deletes every row. |

## Moving databases out of `workers.tfvars`

Older accounts declared D1 databases in `workers.tfvars`. The move keeps every row.

1. Move the `d1_databases` block, unchanged, into a new `d1.tfvars`.
2. Move any `default_d1_*` or `allow_replicated_d1_in_jurisdiction` override into a
   file of its own, such as `d1_settings.tfvars`.
3. Ask a repository admin for the `<account>-d1-apply` environment with a `D1:Edit`
   token. The `workers` token can drop to `D1:Read`.
4. Apply. `d1` adopts each database by name. `workers` then drops them from its own
   state without destroying them.

The `workers` plan should say each database "will no longer be managed by Terraform,
but will not be destroyed". A destroy of a `cloudflare_d1_database` in either plan is
a reason to stop.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These databases already exist under a different jurisdiction from the one d1.tfvars declares` | Set `jurisdiction` to what exists. If you meant a separate new database, give it a different `name`. |
| `These D1 databases are restricted to a jurisdiction and have read replication on` | Set `read_replication_mode = "disabled"`, or confirm the jurisdiction is not a compliance need first. |
| `Two d1_databases entries share a name` | Each existing database is declared once. |

## Related

- [Layer: D1](Layer-D1)
- [Add a database and bind it to a Worker](D1-Add-a-Database)
- [Add a schema migration](D1-Add-a-Schema-Migration)
- [Troubleshooting](Troubleshooting)
