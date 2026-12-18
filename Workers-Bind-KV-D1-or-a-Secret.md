# Task: bind KV, D1 or a secret to a Worker

| | |
|---|---|
| **Product** | Workers KV, D1, Secrets Store |
| **File you edit** | `deployment/accounts/<account>/workers.tfvars` (and `d1.tfvars` for a new database) |
| **Layer** | `workers` (tier 3) |
| **Prerequisite** | The Worker exists in `worker_scripts`. A D1 database must already be applied by the `d1` layer. |

A binding is how a Worker reaches something, as `env.NAME`. Add it to the Worker's `bindings` list and
refer to things by their key, never by an ID.

```hcl
kv_namespaces = {
  config = {
    title = "account-a-config"
  }
}

worker_scripts = {
  security_headers = {
    name        = "account-a-security-headers"
    script_file = "headers/security_headers.js"

    bindings = [
      { name = "CONFIG", type = "kv_namespace", kv_namespace_key = "config" },
      { name = "API_SECRET", type = "secrets_store_secret", store_id = "0123456789abcdef0123456789abcdef", secret_name = "example-api-key" },
    ]
  }
}
```

A binding is a capability. Every code path in the Worker can use it, so bind only what it needs.

## Binding fields the layer resolves for you

| Field | Binding `type` | Resolves to |
|---|---|---|
| `kv_namespace_key` | `kv_namespace` | A key in `kv_namespaces`, in the same file |
| `d1_database_key` | `d1` | A key in `d1_databases`, in `d1.tfvars` |
| `queue_key` | `queue` | A key in `queues`, in the same file. See [Add a queue](Workers-Add-a-Queue). |
| `worker_key` | `service` | A key in `worker_scripts`, in the same file |

For something owned elsewhere, pass the real value instead: `namespace_id`, `database_id`, `queue_name`
or `service`. Never set both.

Other binding types are passed straight through, for example `bucket_name` for `r2_bucket`, `text` for
`plain_text` and `json` for `json`. The full list is the `bindings` description in the
`lz-worker-script` module's `variables.tf`.

## Bind a KV namespace

1. Add the namespace to `kv_namespaces`, with a `title` that includes the account or environment.
2. Add a `kv_namespace` binding with `kv_namespace_key` set to its key.
3. Open a pull request. The plan creates the namespace, then updates the Worker.

### Put a few values in it

For configuration-shaped data, up to 500 keys per namespace. Pick one of these, not both.

```hcl
config = {
  title = "account-a-config"
  pairs = {
    "feature.banner" = { value = "on" }
  }
}
```

Or keep the values in a file under `deployment/layers/workers/data/kv/`:

```hcl
config = {
  title      = "account-a-config"
  pairs_file = "flags.json"   # reads layers/workers/data/kv/flags.json
}
```

The file uses Cloudflare's bulk format: a JSON list of `{ "key", "value", "base64", "metadata" }`.
`expiration` and `expiration_ttl` are ignored.

Nothing secret goes in KV through this layer. Every value is committed, printed in the plan and stored
in state.

### Load a large dataset

A redirect table or catalogue does not belong in Terraform state.

1. Declare the namespace with no `pairs` and no `pairs_file`.
2. Commit the data to `deployment/layers/workers/data/bulk/<title>.json`, in the same bulk format.
   - A title ending in `-prod`, `-dev`, `-stage` or `-test` drops that suffix: `redirects-uk-prod` reads `redirects-uk.json`.
   - Any other title is used whole: `account-a-config` reads `account-a-config.json`.
3. After every successful `workers` apply, `kv-bulk-load.sh` loads it with wrangler in chunks of 10,000.

The load **deletes every key in the namespace that the file does not list**. That includes keys the
application wrote and any `pairs` keys. A namespace fed from `data/bulk/` must be owned by that file
alone.

Before writing anything, the load checks every file. It stops if a file is not a JSON list, an entry has
no `key` or `value`, a key repeats, or a value (up to its first `;`) equals its own key.

## Bind a D1 database

The `d1` layer creates the database. This layer only finds it by name. See [Layer: D1](Layer-D1).

1. If the database is new, add it to `d1.tfvars`.
2. In the same pull request, add the binding:

   ```hcl
   { name = "TELEMETRY_DB", type = "d1", d1_database_key = "telemetry" }
   ```

3. The `workers` plan looks the database up by its exact name and binds its ID.

Run the apply with `layer = all`. `d1` is tier 2 and `workers` is tier 3, so the database exists
before `workers` is planned. A manual plan of `workers` alone fails by name until `d1` has applied.

`d1.tfvars` must assign `d1_databases` and nothing else. Anything else in it stops the file reaching
this layer.

## Bind a secret

Use a `secrets_store_secret` binding. The Worker reads it from `env` like any other string, and the value
never passes through Terraform.

```hcl
{ name = "API_SECRET", type = "secrets_store_secret", store_id = "0123456789abcdef0123456789abcdef", secret_name = "example-api-key" }
```

1. Create the store and the secret outside Terraform, in the dashboard or with wrangler.
2. Put the store ID and the secret name in the binding. Both are required.
3. To rotate, change the secret in Secrets Store. No pull request is needed.

`secret_text` is refused by default. It would put the secret in the tfvars file, the plan output and
state.

## What the plan will refuse

| Message | Fix |
|---|---|
| `A binding references a KV namespace that this layer does not declare` | Fix `kv_namespace_key`, or pass `namespace_id` for a namespace created elsewhere. |
| `A binding references a D1 database that is not in var.d1_databases` | Add it to `d1.tfvars`, and check that file assigns only `d1_databases`. |
| `These D1 databases are bound by a Worker but do not exist at Cloudflare yet` | Apply `d1` first. A `Terraform Apply` run with `layer = all` does this, because `d1` is tier 2 and `workers` is tier 3. |
| `A service binding references a Worker that this layer does not declare` | Fix `worker_key`, or set `service` to the name of a Worker owned elsewhere. |
| `These bindings carry a secret as a literal value` | Switch from `secret_text` to `secrets_store_secret`. |
| `A secrets_store_secret binding needs both store_id and secret_name` | Add the missing one. |
| `bindings[*].name must be unique within a Worker` | Two bindings share a name. Rename one. |
| `Each bindings[*].name must be a valid JavaScript identifier` | Letters, digits, `_` or `$`, not starting with a digit. |
| `A kv_namespaces entry sets both pairs and pairs_file` | Choose one. |
| `These KV data files do not exist in layers/workers/` | `pairs_file` is relative to `layers/workers/data/kv/`. |
| `A KV data file repeats a key` | Remove the duplicate. The last one would silently win. |
| `These namespaces declare more pairs than Terraform should own` | Move the data to `data/bulk/`, or raise `max_managed_pairs` on a pull request that says why. |

## Related

- [Layer: Workers](Layer-Workers)
- [Layer: D1](Layer-D1)
- [Add or update a Worker](Workers-Add-or-Update-a-Worker)
- [Add a queue](Workers-Add-a-Queue)
- [Troubleshooting](Troubleshooting)
