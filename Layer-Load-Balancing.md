# Layer: load balancing

| | |
|---|---|
| **Product** | Cloudflare Load Balancing: health monitors, origin pools, load balancers |
| **File you edit** | `deployment/accounts/<account>/load_balancing.tfvars` |
| **Layer folder** | `deployment/layers/load_balancing/` |
| **Tier/order** | Tier 3. Planned only after tier 2 (`zones`) has applied |
| **Depends on** | The zone in `zones.tfvars`, already created at Cloudflare |
| **Module(s)** | `CloudflareLandingZone/lz-load-balancer/cloudflare`, version `1.0.0` |

Each entry in `load_balancers` creates exactly three things: one health monitor, one origin pool and one load balancer.

## What this layer manages

- One health monitor per load balancer, described as `Health check for <lb_hostname>`.
- One origin pool per load balancer, named `<lb_hostname>-pool`.
- One zone-level load balancer that uses that pool as both its default and its fallback pool.
- The fleet-wide health check policy, `default_health_check`, in the layer's `defaults.auto.tfvars`.

Monitors and pools are account-scoped. The load balancer itself is zone-scoped.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The zone itself | `zones.tfvars`. See [Add a zone](Zones-Add-a-Zone). |
| DNS records, including the ones your origin hostnames point at | `dns.tfvars`, the `dns` layer. See [Layer: DNS](Layer-DNS). |
| Load balancer health alerts to chat or webhooks | The `notifications` layer, alert type `load_balancing_health_alert`. See [Layer: notifications](Layer-Notifications). |

This layer only has `pool_notification_email`, a single email address per pool.

## Inputs at a glance

| Input | File | What it is for |
|---|---|---|
| `cloudflare_account_id` | `account.tfvars` | The account this run targets. Scopes the zone lookup and owns the monitors and pools. |
| `zones` | `zones.tfvars` | The shared zone inventory. This layer only reads it, to turn a `zone_key` into a zone ID. |
| `load_balancers` | `load_balancing.tfvars` | Your load balancers, keyed by a logical key. The only input you normally edit. |
| `default_health_check` | `layers/load_balancing/defaults.auto.tfvars` | Platform default for every health check field an entry leaves unset. Shared by every account. |

### Fields of one `load_balancers` entry

| Field | Required | What it is for |
|---|---|---|
| `zone_key` | Yes | A key from `zones.tfvars`. |
| `lb_hostname` | Yes | The hostname the load balancer answers on. Lowercase, inside that zone: the zone's domain or a name ending in `.<domain>`. |
| `origins` | Yes | A list of origins: `name`, `address`, and optional `enabled`, `weight`, `port`, `header_host`. |
| `proxied` | No | Proxy through Cloudflare. Default `true`. |
| `steering_policy` | No | Leave unset for Cloudflare's default failover. |
| `session_affinity` | No | `none` (default), `cookie`, `ip_cookie` or `header`. |
| `pool_minimum_origins` | No | Healthy origins needed for the pool to count as up. Default `1`. |
| `pool_notification_email` | No | One address told about pool health changes. |
| `health_check` | No | Override any health check field for this entry only. |

The full reference is the `description` and `validation` blocks in `deployment/layers/load_balancing/variables.tf` and the module's `variables.tf`.

### The default health check

| Field | Default |
|---|---|
| `type` | `https` |
| `path` | `/healthz` |
| `port` | `443` |
| `method` | `GET` |
| `expected_codes` | `2xx` |
| `interval` | `60` seconds |
| `timeout` | `5` seconds |
| `retries` | `2` |

Override fields per load balancer in its `health_check` block. Do not edit `defaults.auto.tfvars` for one customer: it changes every load balancer in every account.

## How it reaches Cloudflare

- The layer has a Cloudflare data source, so the pull request CI cannot plan it offline. CI only checks format, lint, validation and config guards.
- To see your plan before merging, run the **Terraform Plan** workflow by hand on your branch. See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).
- After merging, the **Terraform Apply** workflow plans the layer live and pauses at the `<account>-load_balancing-apply` environment for approval.
- The apply token needs `Account Load Balancers:Edit`, `Zone Load Balancers:Edit` and `Zone:Read`. It does not need `Zone:Edit`.
- State is one file per account: `<account>/load_balancing.tfstate`.

## Guardrails

Layer checks, from `variables.tf` and `preflight.tf`:

| Message | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | A typo, or a zone that is not in `zones.tfvars`. The error lists the valid keys. |
| `A load balancer hostname is not inside the zone it references` | Put `lb_hostname` under the zone's domain, or point `zone_key` at the right zone. The hostname must be the zone's domain or end in `.<domain>`. For `example.com`, `app.example.com` passes. A different domain that only ends in the same letters fails. |
| `Each load_balancers entry must have a distinct lb_hostname.` | Two entries answer on the same hostname. Merge them or rename one. The check ignores case. |
| `load_balancers keys must be lowercase alphanumeric with underscores.` | Rename the key, for example `app_eu` not `App-EU`. |
| `zones keys must be lowercase alphanumeric with underscores.` | Fix the key in `zones.tfvars`. |
| `cloudflare_account_id must be a 32-character hexadecimal` | Check `account.tfvars`. |

Module checks. The module names health check fields `health_check_<field>`, so `health_check_timeout` means your `health_check.timeout`.

| Message | Fix |
|---|---|
| `lb_hostname must be a fully-qualified, lowercase hostname` | Lowercase it. Remove any `https://`, port or path. |
| `At least one origin is required.` | Add an origin to `origins`. |
| `Each origin weight must be between 0.0 and 1.0.` | Use a fraction, such as `0.5`, not a percentage. |
| `Each origin must set a non-empty name and address.` | Fill in both on every origin. |
| `Each origin port, when set, must be between 1 and 65535.` | Fix or remove `port`. |
| `Each origin header_host, when set, must contain at least one hostname.` | Use `header_host = ["app.example.com"]`, or remove it. |
| `origins[*].name must be unique within the pool.` | Rename one of the origins. |
| `pool_minimum_origins ... cannot exceed the number of origins` | Add origins or lower the minimum. Otherwise the pool can never be healthy. |
| `pool_minimum_origins must be at least 1.` | Set `1` or more. |
| `pool_notification_email must be a single valid email address, or null.` | One address only, or remove the field. |
| `steering_policy must be null or one of` | Use a listed value, or remove the field. |
| `session_affinity must be one of` | Use `none`, `cookie`, `ip_cookie` or `header`. |
| `health_check_timeout ... must be shorter than health_check_interval` | Lower `timeout` or raise `interval`. Otherwise probes overlap. |
| `health_check_type must be one of` | Use `http`, `https`, `tcp`, `udp_icmp`, `icmp_ping` or `smtp`. |
| `health_check_path must begin with "/"` | Add the leading slash. |
| `health_check_method must be GET or HEAD.` | Use `GET` or `HEAD`. |
| `health_check_expected_codes must be a status class` | Use one class such as `2xx`, or one code such as `200`. Not a list. |
| `health_check_interval must be between 10 and 3600 seconds.` | Pick a value in range. |
| `health_check_timeout must be between 1 and 60 seconds.` | Pick a value in range. |
| `health_check_retries must be between 0 and 5.` | Pick a value in range. |
| `health_check_port must be between 1 and 65535.` | Fix the port. |

If the plan fails while reading `data.cloudflare_zone.this`, the zone does not exist at Cloudflare yet. A `Terraform Apply` run with `layer = all` applies `zones` (tier 2) before it plans this layer (tier 3). See [Add a zone](Zones-Add-a-Zone#one-pull-request-is-enough).

## Related

- [Add a load balancer](Load-Balancing-Add-a-Load-Balancer)
- [Change a load balancer's health check](Load-Balancing-Change-a-Health-Check)
- [Add, drain or remove an origin](Load-Balancing-Add-Drain-or-Remove-an-Origin)
- [Add a zone](Zones-Add-a-Zone)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting#load-balancing)
