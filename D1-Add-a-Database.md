# Task: add a D1 database and bind it to a Worker

| | |
|---|---|
| **Product** | Cloudflare D1 |
| **File you edit** | `deployment/accounts/<account>/d1.tfvars`, then `workers.tfvars` for the binding |
| **Layer** | `d1` (tier 2), then `workers` (tier 3) |
| **Schema** | `deployment/layers/d1/migrations/<key>/` |
| **Prerequisite** | The account has a `<account>-d1-apply` environment |

Add an entry to `deployment/accounts/<account>/d1.tfvars`. The key is how everything
else refers to the database. `name` is what Cloudflare calls it.

```hcl
d1_databases = {
  orders = {
    name                  = "account-a-orders"
    primary_location_hint = "weur"
  }
}
```

Then bind it in `deployment/accounts/<account>/workers.tfvars`, inside the Worker's
entry under `worker_scripts`:

```hcl
bindings = [
  { name = "ORDERS_DB", type = "d1", d1_database_key = "orders" },
]
```

The Worker reads it as `env.ORDERS_DB`. The `workers` layer looks the database up by
name and fills in its UUID, so you never write one.

## Steps

1. Pick a key: lowercase letters, digits and underscores, such as `orders`. It is
   permanent.
2. Pick a `name`: up to 64 letters, digits, `_` or `-`. It is also permanent.
3. Decide on `jurisdiction` now, if a regulation needs one. It cannot be changed
   later without losing the data.
4. Add the entry to `d1.tfvars`. Assign nothing else in that file.
5. Add the schema in `deployment/layers/d1/migrations/<key>/0001_initial_schema.sql`.
   See [Add a schema migration](D1-Add-a-Schema-Migration). Read the
   [shared folder rule](D1-Add-a-Schema-Migration#migrations-are-shared-by-every-account)
   first if any other account has D1 databases.
6. Add the binding to the Worker in `workers.tfvars`.
7. Optional: add tags under `resource_tags.d1_databases.resources.<key>` in
   `tags.tfvars`.
8. Open a pull request and get it reviewed and merged.
9. Run `Terraform Apply` for the account. Leave `layer` as `all`, or run `d1` first
   and `workers` after it. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
10. Approve the `d1` plan. It should show one `create` of
    `module.d1_databases["<key>"].cloudflare_d1_database.this` and no destroy.
11. Check the job log for the migration step. It should end with
    `D1 migrations complete`.
12. Approve the `workers` plan, which now finds the database.

## Order matters

`d1` applies in tier 2 and `workers` in tier 3. The database and its tables exist
before any Worker is deployed against them.

A plan of `workers` run before `d1` has applied fails, because the database is not
there yet. That is expected for a new database. Apply `d1` first.

## Optional settings

| Attribute | Use it when |
|---|---|
| `primary_location_hint` | Most writes come from one region. Only used at creation. |
| `jurisdiction` | Data must stay in `eu`, `us` or `fedramp`. A hint must sit inside it: `eu` takes `weur` or `eeur`, `us` and `fedramp` take `wnam` or `enam`. |
| `read_replication_mode` | `"auto"` only helps a Worker that uses the D1 Sessions API. Replicas are eventually consistent. |

## What the plan will refuse

### From the `d1` layer

| Message | Fix |
|---|---|
| `d1_databases keys must be lowercase alphanumeric with underscores` | Use a key like `orders`. Hyphens go in `name`. |
| `Two d1_databases entries share a name` | Names are unique in an account, ignoring case. |
| `name must be 1-64 characters of letters, numbers, underscores or hyphens, beginning with a letter or a number.` | Shorten or simplify `name`. |
| `The primary region asked for is outside the jurisdiction the database is restricted to` | Pick a hint inside the jurisdiction, or drop the hint. |
| `These D1 databases are restricted to a jurisdiction and have read replication on` | Set `read_replication_mode = "disabled"` on that database. |
| `These databases already exist under a different jurisdiction from the one d1.tfvars declares` | A database with that name already exists. See [Adopt a database that already exists](D1-Adopt-an-Existing-Database). |

### From the `workers` layer

| Message | Fix |
|---|---|
| `A binding references a D1 database that is not in var.d1_databases` | The `d1_database_key` has a typo, or `d1.tfvars` is not reaching `workers`. Check `d1.tfvars` assigns `d1_databases` only. |
| `These D1 databases are bound by a Worker but do not exist at Cloudflare yet` | Apply `d1` for this account first. |
| `A binding sets both d1_database_key and database_id` | Keep `d1_database_key` and remove `database_id`. |
| `d1_database_key is set on a binding that is not of type d1` | Set `type = "d1"`, or remove `d1_database_key`. |

A database made outside the `d1` layer can still be bound with `database_id`
instead of `d1_database_key`. Prefer adopting it, so no UUID sits in an account file.

## Related

- [Layer: D1](Layer-D1)
- [Add a schema migration](D1-Add-a-Schema-Migration)
- [Adopt a database that already exists](D1-Adopt-an-Existing-Database)
- [Layer: Workers](Layer-Workers)
- [Bind KV, D1 or a secret to a Worker](Workers-Bind-KV-D1-or-a-Secret)
- [Troubleshooting](Troubleshooting)
