# Task: add or update a Worker

| | |
|---|---|
| **Product** | Cloudflare Workers |
| **Files you edit** | `deployment/layers/workers/scripts/<path>.js` and `deployment/accounts/<account>/workers.tfvars` |
| **Layer** | `workers` (tier 3) |
| **Prerequisite** | For a route or custom domain, the zone already exists in `zones.tfvars` and at Cloudflare |

Commit the script under `deployment/layers/workers/scripts/`, then add an entry to `worker_scripts` in
`workers.tfvars` that points at it.

```hcl
worker_scripts = {
  security_headers = {
    name        = "account-a-security-headers"
    script_file = "headers/security_headers.js"

    routes = [
      { zone_key = "primary", pattern = "example.com/*" },
      { zone_key = "primary", pattern = "www.example.com/*" },
    ]
  }
}
```

That Worker gets the platform defaults: compatibility date `2026-01-01`, ES module syntax and Workers
Logs on.

## Add a new Worker

1. Write the Worker as one JavaScript file in ES module syntax (`export default { async fetch(request, env) { ... } }`).
2. Commit it under `deployment/layers/workers/scripts/`, for example `scripts/headers/security_headers.js`.
   - It is uploaded as it is. No bundling, no TypeScript, and imported files are not uploaded.
   - Build anything bigger elsewhere and commit the single output file.
3. Add an entry to `worker_scripts` in `deployment/accounts/<account>/workers.tfvars`.
   - The key (`security_headers`) is lowercase letters, digits and underscores.
   - `name` is the Worker name in Cloudflare. Include the account or environment.
   - `script_file` is the path relative to `layers/workers/scripts/`.
4. Add a trigger, if it needs one. See [Choose a trigger](#choose-a-trigger).
5. Open a pull request. The `workers` plan shows the Worker and each trigger being created.
6. Merge, then approve the `<account>-workers-apply` environment. Terraform uploads the code.

## Update a Worker's code

1. Edit the file under `deployment/layers/workers/scripts/`.
2. Open a pull request.
3. Review the JavaScript in the pull request diff. The plan only shows `content_sha256` changing.
4. Merge and approve. The new code is live when the apply finishes. There is no gradual rollout.

The script folder is shared. Changing a file plans the `workers` layer for every account, and every
account whose Worker uses that file is updated.

Want one account to try a change first? Copy the file to a new name, point only that account at it,
and move the others across later.

## Choose a trigger

A Worker can have any mix of these, or none (for example a queue consumer).

| Trigger | Input | Use it when |
|---|---|---|
| Route | `routes = [{ zone_key, pattern }]` | The Worker sits in front of an existing site or path. |
| Custom domain | `custom_domains = [{ zone_key, hostname }]` | The Worker is the whole origin for a hostname. |
| Cron | `cron_schedules = ["*/30 * * * *"]` | The Worker runs on a schedule. |

### Routes

- Pattern is host and path, no scheme: `www.example.com/*`.
- The host must sit inside the zone that `zone_key` names: the zone's domain, or a name ending in `.<domain>`.
- A leading `*` is Cloudflare's prefix wildcard. `*example.com/*` covers the apex and every subdomain, `*.example.com/*` only subdomains.
- The host needs a proxied DNS record in `dns.tfvars`, or no traffic reaches the Worker. See [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record).

### Custom domains

```hcl
custom_domains = [
  { zone_key = "primary", hostname = "api.example.com" },
]
```

- Cloudflare writes the DNS record and issues the certificate itself.
- **Do not also add the hostname to `dns.tfvars`.** One hostname, one place.
- A custom domain owns its hostname. A route on the same host, on any Worker, fails the plan.

### Cron schedules

- Five fields, in UTC: minute, hour, day of month, month, day of week.
- The script must export a `scheduled` handler. Without one it runs and fails silently on every tick.

## Common optional settings

| Input | Example | Notes |
|---|---|---|
| `compatibility_date` | `"2026-01-01"` | Overrides the platform default for this Worker. |
| `compatibility_flags` | `["nodejs_compat"]` | Runtime feature flags. |
| `script_format` | `"service_worker"` | Only for inherited code using `addEventListener("fetch", ...)`. Default `"module"`. |
| `observability` | `{ head_sampling_rate = 0.1 }` | Log a tenth of requests instead of turning logs off. |
| `placement_mode` | `"smart"` | Runs near the origin. Helps a Worker that calls one back end many times; hurts one that answers from the edge. |
| `limits` | `{ cpu_ms = 50 }` | CPU and subrequest ceilings per invocation. |
| `tail_consumers` | `[{ service = "account-a-tail" }]` | Sends execution events to another Worker. It sees URLs, headers and logs. |

For bindings (KV, D1, secrets, R2 and others), see
[Bind KV, D1 or a secret](Workers-Bind-KV-D1-or-a-Secret).

## Remove a Worker

Delete its entry from `worker_scripts`. The plan shows the Worker and each of its routes, custom domains
and cron triggers being destroyed. Delete the script file too, once no account uses it.

Renaming the key or `name` also shows as a destroy and create. Treat that with suspicion.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These Worker source files do not exist in layers/workers/` | `script_file` is relative to `layers/workers/scripts/`. Check the path and that the file is committed. |
| `Each worker_scripts[*].script_file must be a path relative to var.worker_source_dir` | No `..`, no backslashes. |
| `Two worker_scripts entries share a name` | Names are unique per account, ignoring case. |
| `script_name must be 1-63 characters of lowercase letters, numbers, hyphens or underscores` | Fix `name`. |
| `zone_key does not match any entry in var.zones` | Use a key from `zones.tfvars`. |
| `A route pattern's hostname is not inside the zone it references` | Point `zone_key` at the zone that holds the host. The host must be the zone's domain or end in `.<domain>`. A leading `*` is allowed: `*example.com/*` and `*.example.com/*` both pass for `example.com`. |
| `A custom domain hostname is not inside the zone it references` | Point `zone_key` at the right zone. The hostname must be the zone's domain or end in `.<domain>`. For `example.com`, `app.example.com` passes. A different domain that only ends in the same letters fails. |
| `A routes[*].pattern includes a scheme` | Drop `https://`. |
| `Two Workers claim the same route pattern` | One route per pattern across all Workers. |
| `A route and a custom domain claim the same hostname` | Use one or the other for that host. |
| `Each cron_schedules entry must have five whitespace-separated fields` | Fix the expression. |
| `These Workers have no compatibility_date` | Set one, or keep `default_compatibility_date` set. |
| `These Workers have Workers Logs switched off` | Sample with `head_sampling_rate` instead. |

A route or custom domain on a zone added in the same pull request is fine if you run `Terraform Apply` with
`layer = all`: the zone is applied in tier 2 before `workers` is planned in tier 3. A manual `Terraform Plan`
of `workers` fails until then. See [one pull request is enough](Zones-Add-a-Zone#one-pull-request-is-enough).

## Related

- [Layer: Workers](Layer-Workers)
- [Bind KV, D1 or a secret](Workers-Bind-KV-D1-or-a-Secret)
- [Add a queue](Workers-Add-a-Queue)
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Troubleshooting](Troubleshooting)
