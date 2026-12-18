# Layer: Workers

| | |
|---|---|
| **Product** | Cloudflare Workers, Workers KV, Queues (and D1 bindings) |
| **File you edit** | `deployment/accounts/<account>/workers.tfvars` |
| **Also reads** | `account.tfvars`, `zones.tfvars`, `d1.tfvars`, `tags.tfvars` |
| **Layer folder** | `deployment/layers/workers` |
| **Worker source** | `deployment/layers/workers/scripts/` |
| **Tier / order** | Tier 3. Plans only after tier 2 (`zones`, `d1`) has applied. |
| **Depends on** | `zones` for routes and custom domains, `d1` for D1 bindings |
| **Modules** | `lz-workers-kv-namespace`, `lz-queue`, `lz-worker-script`, `lz-queue-consumer` (all `1.0.0`) |
| **Apply environment** | `<account>-workers-apply` |

## What this layer manages

- Worker scripts: the code upload, runtime settings and bindings.
- Triggers: routes, custom domains and cron schedules.
- Workers KV namespaces, and up to 500 key/value pairs per namespace.
- Queues, and the one consumer each queue has.
- D1 bindings: it finds a database by name and binds it. It does not create it.
- Resource tags for its namespaces, queues and Workers (written after apply by a separate job).

## Where the Worker code comes from

Each Worker is one ready-to-run JavaScript file committed under
`deployment/layers/workers/scripts/`. An account names it with `script_file`, relative to that folder.

```hcl
script_file = "headers/security_headers.js"   # reads layers/workers/scripts/headers/security_headers.js
```

- The file is uploaded as it is. There is no build step, no bundling and no TypeScript compile.
- Files it imports are not uploaded. Build a multi-file or TypeScript Worker elsewhere and commit the single output file.
- Source lives in the layer, not in the account folder. It is shared code, and any account can point at it.
- The folder is set by `worker_source_dir` in `layers/workers/defaults.auto.tfvars` (default `scripts`).

## How the code is deployed

Terraform uploads it. There is no `wrangler deploy` anywhere in this layer.

1. The layer passes the file's path and its `filesha256()` to the `lz-worker-script` module.
2. The module creates a `cloudflare_workers_script` resource with `content_file` and `content_sha256`.
3. Editing the file changes the hash. That hash change is the only thing the plan shows.
4. After merge, the `workers` apply job for each account uploads the new code once you approve `<account>-workers-apply`.

The new code is live as soon as the apply finishes. There is no gradual rollout: the module uses
`cloudflare_workers_script`, not Cloudflare's beta versions and deployments resources.

Review the JavaScript in the pull request diff. The plan only says the hash moved.

### What a script change plans

| You change | What is planned |
|---|---|
| `accounts/<account>/workers.tfvars` | `workers` for that account |
| `accounts/<account>/d1.tfvars` | `d1` and `workers` for that account |
| Anything under `deployment/layers/workers/` (a script, a KV data file) | `workers` for every account |

Only accounts whose Worker uses the changed file show an update. The rest plan "No changes".

### Wrangler is used for one thing only

After a successful `workers` apply, the pipeline runs `.github/scripts/kv-bulk-load.sh`. It loads bulk KV
datasets from `layers/workers/data/bulk/` with `wrangler kv bulk put`. See
[Bind KV, D1 or a secret](Workers-Bind-KV-D1-or-a-Secret#load-a-large-dataset).

## What it does not manage

| Thing | Owned by |
|---|---|
| D1 databases and their schema migrations | `d1` layer, from `d1.tfvars`. See [Layer: D1](Layer-D1). |
| The DNS record for a custom domain | Cloudflare writes it. Do not put it in `dns.tfvars`. |
| The proxied DNS record a route needs | `dns.tfvars`. See [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record). |
| Secrets Store stores and their secret values | Created outside Terraform, in the dashboard or with wrangler. This layer only references them. |
| KV rows loaded from `data/bulk/` | The pipeline's bulk load step, not Terraform state. |
| Workers deployed with wrangler from their own repositories | Not in this layer's state. Do not give one the same `name`. |

## Inputs at a glance

Set in `workers.tfvars` unless marked otherwise. The full reference is the `description` of each
variable in `deployment/layers/workers/variables.tf`.

| Input | What it is for |
|---|---|
| `worker_scripts` | One entry per Worker: `name`, `script_file`, runtime settings, `bindings`, `routes`, `custom_domains`, `cron_schedules`. |
| `kv_namespaces` | One entry per KV namespace: `title`, and optionally `pairs` or `pairs_file`. |
| `queues` | One entry per queue: `name`, retention, delay, and its `consumer`. |
| `d1_databases` | From `d1.tfvars`. Only `name` is read, to look the database up. |
| `zones` | From `zones.tfvars`. Used to find the zone ID for routes and custom domains. |
| `cloudflare_account_id` | From `account.tfvars`. |
| `resource_tags` | From `tags.tfvars`. This layer reads the `kv_namespaces`, `queues` and `worker_scripts` sections. |

### Platform defaults

Set in `deployment/layers/workers/defaults.auto.tfvars`. A change there applies to every account.

| Input | Default | What it does |
|---|---|---|
| `default_compatibility_date` | `"2026-01-01"` | Runtime pin for any Worker that sets none. Moving it re-plans all of those Workers. |
| `default_compatibility_flags` | `[]` | Flags for any Worker that sets none. |
| `default_usage_model`, `default_placement_mode` | `null` | Account default billing model, and no Smart Placement. |
| `default_logpush` | `false` | Logpush off unless a Worker turns it on. |
| `default_observability` | logs on | Workers Logs on. Merged field by field into each Worker's own `observability`. |
| `default_max_managed_kv_pairs` | `500` | Most pairs Terraform will own in one namespace. |
| `default_queue_message_retention_period` | `null` | Cloudflare's four days. |
| `worker_source_dir`, `kv_data_dir` | `"scripts"`, `"data/kv"` | Where script and KV data files are read from. |

### Guardrail switches

All `false` by default, in `defaults.auto.tfvars`. Each one turns a plan failure off. The deployment
README says an account can also set one in its own `workers.tfvars`. Either way, say why in the pull request.

| Switch | Allows |
|---|---|
| `allow_inline_secret_text` | A `secret_text` binding |
| `allow_unpinned_compatibility_date` | A Worker with no compatibility date |
| `allow_disabled_observability` | A Worker with Workers Logs off |
| `allow_queues_without_consumer` | A queue with nothing reading it |
| `allow_queue_consumer_without_dead_letter_queue` | A consumer with no dead letter queue |

## Guardrails

The plan stops on these. The message names the Worker, binding or queue.

### Keys and files

| Message | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | A route or custom domain names a zone not in `zones.tfvars`. Fix the key, or add the zone first. |
| `A binding references a KV namespace that this layer does not declare` | Fix `kv_namespace_key`, or pass `namespace_id` for a namespace created elsewhere. |
| `A service binding references a Worker that this layer does not declare` | Fix `worker_key`, or set `service` to the name of a Worker owned elsewhere. |
| `A binding references a D1 database that is not in var.d1_databases` | Add the database to `d1.tfvars`. Check that file assigns `d1_databases` and nothing else. |
| `These D1 databases are bound by a Worker but do not exist at Cloudflare yet` | The `d1` layer has not applied it yet. Run `Terraform Apply` with `layer = all` (or `d1` first), so `d1` (tier 2) applies before `workers` (tier 3). |
| `A binding references a queue that this layer does not declare` | Fix `queue_key`, or pass `queue_name` for a queue owned elsewhere. |
| `These Worker source files do not exist in layers/workers/` | `script_file` is relative to `layers/workers/scripts/`. Check the path and that the file is committed. |
| `These KV data files do not exist in layers/workers/` | `pairs_file` is relative to `layers/workers/data/kv/`. |

### Triggers

| Message | Fix |
|---|---|
| `Two Workers claim the same route pattern` | One route per pattern. Remove one. |
| `Two Workers claim the same custom domain hostname` | A hostname serves one Worker. |
| `A route and a custom domain claim the same hostname` | The custom domain owns the host, so the route never fires. Use one or the other. |
| `A route pattern's hostname is not inside the zone it references` | Point `zone_key` at the zone that holds the host. The host must be the zone's domain or end in `.<domain>`. A leading `*` is allowed: `*example.com/*` and `*.example.com/*` both pass for `example.com`. |
| `A custom domain hostname is not inside the zone it references` | Point `zone_key` at the right zone. The hostname must be the zone's domain or end in `.<domain>`. For `example.com`, `app.example.com` passes. A different domain that only ends in the same letters fails. |
| `A routes[*].pattern includes a scheme` | Write `www.example.com/*`, not `https://www.example.com/*`. |
| `Each cron_schedules entry must have five whitespace-separated fields` | Minute, hour, day of month, month, day of week. UTC. |

### Defaults that protect you

| Message | Fix |
|---|---|
| `These bindings carry a secret as a literal value` | Use a `secrets_store_secret` binding instead of `secret_text`. |
| `These Workers have no compatibility_date` | Set one on the Worker, or rely on `default_compatibility_date`. |
| `These Workers have Workers Logs switched off` | Lower `observability.head_sampling_rate` instead of turning logs off. |
| `These queues have nothing reading them` | Add a `consumer`. A dead letter queue is already exempt. |
| `These queue consumers have no dead letter queue` | Add `dead_letter_queue_key` pointing at another queue. |
| `These queues are their own dead letter queue` | Point it at a separate queue. |
| `These namespaces declare more pairs than Terraform should own` | Load the data from `data/bulk/` instead, or raise `max_managed_pairs`. |
| `A KV data file repeats a key` | Remove the duplicate. |

### Variable checks

| Message | Fix |
|---|---|
| `Two worker_scripts entries share a name` | Worker names are unique per account, ignoring case. |
| `Two queues entries share a name` | Queue names are unique per account, ignoring case. |
| `worker_scripts keys must be lowercase alphanumeric with underscores` | Same rule for `kv_namespaces` and `queues` keys. |
| `script_name must be 1-63 characters of lowercase letters, numbers, hyphens or underscores` | The Worker `name` breaks Cloudflare's naming rule. |
| `A binding sets both kv_namespace_key and namespace_id` | Pick one. The same applies to `d1_database_key`/`database_id`, `queue_key`/`queue_name`, `worker_key`/`service`. |
| `kv_namespace_key is set on a binding that is not of type kv_namespace` | Set `type = "kv_namespace"`. Same pattern for `d1_database_key` and `queue_key`. |

## Keys and names are permanent

The map key is the Terraform address. `name` is the Worker's identity in Cloudflare. Renaming either
replaces the Worker.

Put the environment in every `name` and `title`, for example `account-a-security-headers`. Two
deployments sharing a name overwrite each other.

## State and credentials

- State: one file per account, `<account>/workers.tfstate`, in the R2 state bucket.
- Treat it as sensitive. Every KV pair this layer manages, and any `secret_text` value, is stored in it in plain text.
- The apply token needs `Workers Scripts:Edit`, `Workers KV Storage:Edit` and `Zone:Read`. Add `Queues:Edit`, `D1:Read`, `Workers Routes:Edit` and `DNS:Edit` only where queues, D1 bindings, routes or custom domains are used. The full table is in `.github/workflows/README.md`.

## Related

- [Add or update a Worker](Workers-Add-or-Update-a-Worker)
- [Bind KV, D1 or a secret to a Worker](Workers-Bind-KV-D1-or-a-Secret)
- [Add a queue](Workers-Add-a-Queue)
- [Layer: D1](Layer-D1)
- [Add a zone](Zones-Add-a-Zone)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
