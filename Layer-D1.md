# Layer: D1

| | |
|---|---|
| **Product** | Cloudflare D1 (serverless SQLite) |
| **File you edit** | `deployment/accounts/<account>/d1.tfvars` |
| **Layer folder** | `deployment/layers/d1/` |
| **Schema lives in** | `deployment/layers/d1/migrations/<database_key>/` |
| **Tier/order** | Tier 2 of 3. Account scoped, attached to no zone. Always before `workers` (tier 3) |
| **Depends on** | Nothing. The `workers` layer reads the same `d1.tfvars` to bind databases |
| **Module(s)** | [`terraform-cloudflare-lz-d1-database`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-d1-database), pinned to `1.0.0` |
| **Apply environment** | `<account>-d1-apply`, token scope `D1:Edit` |

The layer creates the database. The tables inside it come from SQL migration files,
which the pipeline applies straight after every `d1` apply.

A Worker reaches a database through a binding. That binding lives in the `workers`
layer, not here.

## What this layer manages

- D1 databases, one per entry in `d1_databases`.
- Each database's primary location hint, jurisdiction and read replication mode.
- Adopting a database that already exists under the declared name, instead of
  creating a second, empty one.
- Running the schema migrations in `migrations/<key>/` after each apply.
- Resource tags for each database, written after the apply by a separate job.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The binding that gives a Worker `env.<NAME>` | The `workers` layer, in `workers.tfvars`. See [Layer: Workers](Layer-Workers). |
| Rows in the database | The application. Terraform state holds names and IDs, never data. |
| Backups and exports | Nobody. D1 Time Travel exists, but this pipeline does not use it. |

## How a database reaches a Worker

1. You declare the database in `d1.tfvars` under a key, for example `orders`.
2. The `d1` layer creates it in tier 2, then applies the migrations in
   `migrations/orders/`.
3. In `workers.tfvars`, a binding of `type = "d1"` names the same key with
   `d1_database_key = "orders"`.
4. The `workers` layer is given the same `d1.tfvars`. In tier 3 it looks the
   database up by name and passes its UUID to the Worker.

No account file ever holds a database UUID. The `workers` layer never reads this
layer's state, so a Worker redeploy never has a database in its plan.

```hcl
# workers.tfvars, inside a worker_scripts entry
bindings = [
  { name = "ORDERS_DB", type = "d1", d1_database_key = "orders" },
]
```

## Inputs at a glance

`d1.tfvars` assigns one input, `d1_databases`, and nothing else. It is a map keyed by
a logical key.

| Attribute | What it is for |
|---|---|
| `name` | Database name, as the dashboard and `wrangler d1` show it. Unique in the account. Changing it replaces the database. |
| `primary_location_hint` | Optional. Where the primary is created: `wnam`, `enam`, `weur`, `eeur`, `apac` or `oc`. Used at creation only. |
| `jurisdiction` | Optional. Data residency: `eu`, `fedramp` or `us`. Fixed at creation. Changing it replaces the database. |
| `read_replication_mode` | Optional. `"auto"` or `"disabled"`. Changes in place. |

Two other files feed this layer:

| File | Input | What it is for |
|---|---|---|
| `account.tfvars` | `cloudflare_account_id` | The account the databases live in. |
| `tags.tfvars` | `resource_tags.d1_databases` | Tags per database, keyed by the same key as `d1.tfvars`. |

The full reference is the `description` of each variable in
`deployment/layers/d1/variables.tf`, and in the module's `variables.tf`.

### Platform defaults

Set in `deployment/layers/d1/defaults.auto.tfvars`.

| Setting | Default | Effect |
|---|---|---|
| `default_d1_primary_location_hint` | `null` | Given to a database that sets no hint. Null lets Cloudflare place it near where it is first written from. |
| `default_d1_read_replication_mode` | `null` | Given to a database that sets no mode. Null leaves the account default alone. |
| `allow_replicated_d1_in_jurisdiction` | `false` | A database with a `jurisdiction` and replication `"auto"` fails the plan. |

To override one for a single account, put it in a file of its own, such as
`deployment/accounts/<account>/d1_settings.tfvars`. Never put it in `d1.tfvars`.

## Things that catch people out

**`d1.tfvars` must assign `d1_databases` only.** The pipeline gives a file to a layer
only when that layer declares every variable in it. Add a `d1` only setting and the
`workers` layer stops receiving the file, so every D1 binding fails.

**The key, `name` and `jurisdiction` are permanent.** Changing any of them destroys
the database and creates an empty one. There is no snapshot and no undo. Read a
plan that replaces a `cloudflare_d1_database` as a plan to lose its data.

**`primary_location_hint` only counts at creation.** A later change is ignored, so it
never moves or replaces a database.

**Turning read replication off takes up to 24 hours.** It is not a switch for an
incident.

**Migrations are shared by every account.** The `migrations/` folder sits in the
layer. An account that declares any D1 database must declare every key that has a
folder there, or its `d1` run fails. See
[Add a schema migration](D1-Add-a-Schema-Migration#migrations-are-shared-by-every-account).

**The 10 GB ceiling.** D1 caps a database at 10 GB. The layer's `d1_databases`
output includes `file_size` and `num_tables`, since nothing else in the pipeline
reports how close a database is.

## Guardrails

### Layer checks

| Message | Fix |
|---|---|
| `d1_databases keys must be lowercase alphanumeric with underscores` | Use a key like `orders`. Hyphens go in `name`. |
| `Two d1_databases entries share a name` | Names are unique in an account, ignoring case. Rename one entry's `name`. |
| `Each d1_databases[*].primary_location_hint must be null or one of: wnam, enam, weur, eeur, apac, oc.` | Use one of those regions, or leave it out. |
| `Each d1_databases[*].jurisdiction must be null or one of: eu, fedramp, us.` | Use one of those, or leave it out for no restriction. |
| `Each d1_databases[*].read_replication_mode must be null, "auto" or "disabled".` | Use `"auto"` or `"disabled"`, or leave it out. |
| `These D1 databases are restricted to a jurisdiction and have read replication on` | Set `read_replication_mode = "disabled"`. Also check `default_d1_read_replication_mode`. Only set `allow_replicated_d1_in_jurisdiction = true` if the jurisdiction was a latency preference, not a compliance need. |
| `These databases already exist under a different jurisdiction from the one d1.tfvars declares` | Set `jurisdiction` in `d1.tfvars` to what exists. If you meant a separate database, give the entry a different `name`. |
| `resource_tags in accounts/<account>/tags.tfvars:` | The message lists the bad tag. A common one: a key under `resource_tags.d1_databases.resources` that is not in `d1.tfvars`. |
| `cloudflare_account_id must be a 32-character hexadecimal Cloudflare account identifier.` | Fix the ID in `account.tfvars`. |

### Module checks

| Message | Fix |
|---|---|
| `name must be 1-64 characters of letters, numbers, underscores or hyphens, beginning with a letter or a number.` | Shorten or simplify `name`. |
| `The primary region asked for is outside the jurisdiction the database is restricted to` | `eu` takes `weur` or `eeur`. `us` and `fedramp` take `wnam` or `enam`. Or drop the hint. |

### Pipeline checks

| Message | Fix |
|---|---|
| `assigns variables from more than one layer` (naming `d1.tfvars`) | `d1.tfvars` sets something besides `d1_databases`. Move it to a file of its own. |
| `the D1 inventory reaches the d1 and workers layers only` (CI) | Same cause, caught in CI. |
| `the d1 layer must apply in an earlier tier than workers` (CI) | A layer change broke the tier order. This is for a repository admin. |

Migration errors happen during the apply, not the plan. They are listed on
[Add a schema migration](D1-Add-a-Schema-Migration#what-the-migration-step-will-refuse).

Binding errors come from the `workers` layer. They are listed on
[Add a database and bind it to a Worker](D1-Add-a-Database#what-the-plan-will-refuse).

## Related

- [Add a database and bind it to a Worker](D1-Add-a-Database)
- [Add a schema migration](D1-Add-a-Schema-Migration)
- [Adopt a database that already exists](D1-Adopt-an-Existing-Database)
- [Layer: Workers](Layer-Workers)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
- `deployment/layers/d1/migrations/README.md` in the repository
