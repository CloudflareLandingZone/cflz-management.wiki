# Task: add a load balancer

| | |
|---|---|
| **Product** | Cloudflare Load Balancing |
| **File you edit** | `deployment/accounts/<account>/load_balancing.tfvars` |
| **Layer** | `load_balancing` (tier 3) |
| **Prerequisite** | The zone is in `zones.tfvars` and already exists at Cloudflare |

Add an entry to `load_balancers` in `deployment/accounts/<account>/load_balancing.tfvars`:

```hcl
load_balancers = {
  app = {
    zone_key    = "primary"
    lb_hostname = "app.example.com"

    origins = [
      { name = "origin-a", address = "192.0.2.10" },
      { name = "origin-b", address = "198.51.100.10" },
    ]

    # Only the path differs from the default health check.
    health_check = {
      path = "/health"
    }
  }
}
```

That one entry creates a health monitor, a pool called `app.example.com-pool` and the load balancer.

## Steps

1. Check the zone key. `zone_key` must match a key in `zones.tfvars` for the same account.
2. Pick a permanent key, such as `app`. Lowercase letters, digits and underscores only.
   - Renaming the key later destroys and recreates the monitor, pool and load balancer.
3. Set `lb_hostname` to a lowercase hostname inside that zone's domain.
   - It must be the domain itself or end in `.<domain>`. For `example.com`, `app.example.com` passes. A different domain that only ends in the same letters fails.
   - No `https://`, port or path.
4. List the origins. Each needs a unique `name` and an `address` (an IP or a hostname).
5. Check the health check will pass. The default probes `https://<origin>:443/healthz` with `GET` and expects a `2xx`.
   - If your origins have no `/healthz`, set `health_check.path`. See [Change a load balancer's health check](Load-Balancing-Change-a-Health-Check).
6. Commit on a branch and open a pull request.
7. Optional: run **Terraform Plan** by hand on your branch, with your account and layer `load_balancing`.
   - Pull request CI does not plan this layer, so this is the only way to see the plan before merging. See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).
8. Merge, then run **Terraform Apply** for your account and `load_balancing`.
9. Read the plan before you approve `<account>-load_balancing-apply`.
   - Expect three creates under `module.load_balancers["app"]`: `cloudflare_load_balancer_monitor.this`, `cloudflare_load_balancer_pool.this` and `cloudflare_load_balancer.this`.
   - `terraform_data.preflight` also changes. It only holds counts and makes no API call.

## Optional settings

| Field | Default | When to change it |
|---|---|---|
| `proxied` | `true` | Set `false` to serve the hostname DNS-only. |
| `weight` (per origin) | `1` | Split traffic between origins. A fraction from `0.0` to `1.0`. |
| `port` (per origin) | unset | The origin listens on a non-standard port. |
| `header_host` (per origin) | unset | A shared origin needs a specific `Host` header. It is a list: `["app.example.com"]`. |
| `session_affinity` | `none` | Keep a visitor on one origin: `cookie`, `ip_cookie` or `header`. |
| `pool_minimum_origins` | `1` | Require more healthy origins before the pool counts as up. |
| `pool_notification_email` | unset | One address to tell about pool health changes. |
| `steering_policy` | unset | Leave it unset for Cloudflare's default failover. |

Each load balancer has one pool, so `steering_policy` has no other pool to choose. Use origin `weight` to split traffic.

## Adding a new zone at the same time

The layer looks the zone up through the Cloudflare API, so it cannot plan until the zone exists.

One pull request can add both. Run `Terraform Apply` with `layer = all`: it applies `zones` (tier 2) before it plans `load_balancing` (tier 3).

A manual `Terraform Plan` of `load_balancing` fails until the zone exists. See [Add a zone](Zones-Add-a-Zone#one-pull-request-is-enough).

## What the plan will refuse

| Message | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | A typo, or a zone not in `zones.tfvars`. The error lists the valid keys. |
| `A load balancer hostname is not inside the zone it references` | Put `lb_hostname` under the zone's domain. The hostname must be the zone's domain or end in `.<domain>`. For `example.com`, `app.example.com` passes. A different domain that only ends in the same letters fails. |
| `Each load_balancers entry must have a distinct lb_hostname.` | Another entry already answers on this hostname. |
| `load_balancers keys must be lowercase alphanumeric with underscores.` | Rename the key. |
| `lb_hostname must be a fully-qualified, lowercase hostname` | Lowercase it and remove any scheme, port or path. |
| `Each origin weight must be between 0.0 and 1.0.` | Use a fraction such as `0.5`. |
| `origins[*].name must be unique within the pool.` | Rename one of the origins. |
| `pool_minimum_origins ... cannot exceed the number of origins` | Add origins or lower the minimum. |
| `steering_policy must be null or one of` | Use a listed value, or remove the field. |
| Plan fails reading `data.cloudflare_zone.this` | The zone does not exist at Cloudflare yet. Add it first. |

## Related

- [Layer: load balancing](Layer-Load-Balancing)
- [Change a load balancer's health check](Load-Balancing-Change-a-Health-Check)
- [Add, drain or remove an origin](Load-Balancing-Add-Drain-or-Remove-an-Origin)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting#load-balancing)
