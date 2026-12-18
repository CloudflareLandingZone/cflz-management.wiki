# Task: add, drain or remove an origin

| | |
|---|---|
| **Product** | Cloudflare Load Balancing origin pools |
| **File you edit** | `deployment/accounts/<account>/load_balancing.tfvars` |
| **Layer** | `load_balancing` (tier 3) |
| **Prerequisite** | The load balancer already exists in that file |

All three jobs are edits to the entry's `origins` list:

```hcl
load_balancers = {
  app = {
    zone_key    = "primary"
    lb_hostname = "app.example.com"

    origins = [
      { name = "origin-a", address = "192.0.2.10" },
      # Drained: kept in the pool, receives no traffic.
      { name = "origin-b", address = "198.51.100.10", enabled = false },
      # New origin.
      { name = "origin-c", address = "203.0.113.10" },
    ]
  }
}
```

Each load balancer has one pool, so the change lands on `module.load_balancers["<key>"].cloudflare_load_balancer_pool.this`.

## Add an origin

1. Add a line to `origins` with a new, unique `name` and an `address`.
2. Set `weight` if you split traffic by weight. It is a fraction from `0.0` to `1.0`. Default `1`.
3. Set `port` or `header_host` only if the origin needs them.
4. Check the new origin answers the health check path. The default is `https`, port 443, `/healthz`, expecting `2xx`.

## Drain an origin

1. Set `enabled = false` on that origin.
   - It stays in the pool and in the file, ready to switch back.
2. Check that enough enabled origins remain to meet `pool_minimum_origins`.
   - The plan's check counts every origin in the list, enabled or not. It will not catch this for you.

To bring it back, delete `enabled = false` or set it to `true`.

## Remove an origin

1. Delete its line from `origins`.
2. If `pool_minimum_origins` is now higher than the number of origins, lower it.
3. Keep at least one origin. To retire the whole load balancer, see below.

## Remove a whole load balancer

1. Delete the entry from `load_balancers`.
2. Expect three destroys in the plan for that key: the load balancer, the pool and the monitor.
3. Make sure the hostname is served some other way first, for example by a DNS record in `dns.tfvars`.

## Then ship it

1. Open a pull request. Optionally run **Terraform Plan** by hand on your branch to see the change before merging.
2. Merge, then run **Terraform Apply** for your account and `load_balancing`.
3. Read the plan. An origin change should only touch the pool.
   - A destroy of the load balancer or monitor, when you only changed an origin, is a reason to stop and ask.
4. Approve `<account>-load_balancing-apply`.

See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).

## What the plan will refuse

| Message | Fix |
|---|---|
| `At least one origin is required.` | You removed the last origin. Remove the whole entry instead. |
| `origins[*].name must be unique within the pool.` | Two origins share a `name`. Rename one. |
| `Each origin must set a non-empty name and address.` | Fill in both. |
| `Each origin weight must be between 0.0 and 1.0.` | Use a fraction such as `0.5`. |
| `Each origin port, when set, must be between 1 and 65535.` | Fix or remove `port`. |
| `Each origin header_host, when set, must contain at least one hostname.` | Use `header_host = ["app.example.com"]`, or remove it. |
| `pool_minimum_origins ... cannot exceed the number of origins` | Lower `pool_minimum_origins`, or keep more origins. |

## Related

- [Layer: load balancing](Layer-Load-Balancing)
- [Add a load balancer](Load-Balancing-Add-a-Load-Balancer)
- [Change a load balancer's health check](Load-Balancing-Change-a-Health-Check)
- [Troubleshooting](Troubleshooting#load-balancing)
