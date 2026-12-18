# Task: change a load balancer's health check

| | |
|---|---|
| **Product** | Cloudflare Load Balancing health monitors |
| **File you edit** | `deployment/accounts/<account>/load_balancing.tfvars` |
| **Layer** | `load_balancing` (tier 3) |
| **Prerequisite** | The load balancer already exists in that file |

Set only the fields that differ from the default, inside the entry's `health_check` block:

```hcl
load_balancers = {
  shop = {
    zone_key    = "primary"
    lb_hostname = "shop.example.net"

    origins = [
      { name = "shop-a", address = "203.0.113.10" },
      { name = "shop-b", address = "203.0.113.11" },
    ]

    health_check = {
      path     = "/status"
      interval = 30
      retries  = 3
    }
  }
}
```

Every field you leave out comes from `default_health_check`. One load balancer has one monitor, so this changes only this entry.

## The defaults you are overriding

| Field | Default | Accepted values |
|---|---|---|
| `type` | `https` | `http`, `https`, `tcp`, `udp_icmp`, `icmp_ping`, `smtp` |
| `path` | `/healthz` | Must start with `/`. Used by `http` and `https`. |
| `port` | `443` | 1 to 65535 |
| `method` | `GET` | `GET` or `HEAD`. Used by `http` and `https`. |
| `expected_codes` | `2xx` | One class such as `2xx`, or one code such as `200` |
| `interval` | `60` | 10 to 3600 seconds |
| `timeout` | `5` | 1 to 60 seconds, and shorter than `interval` |
| `retries` | `2` | 0 to 5 |

The defaults live in `deployment/layers/load_balancing/defaults.auto.tfvars`. They apply to every account, so change them there only for a platform-wide policy change.

## Steps

1. Find the entry in `load_balancing.tfvars`.
2. Add or edit its `health_check` block with only the fields you need.
3. If you switch `type` to `http`, also set `port = 80`.
   - Otherwise the monitor keeps the default port, 443.
4. Keep `timeout` below `interval`.
5. Open a pull request. Optionally run **Terraform Plan** by hand on your branch to see the change before merging.
6. Merge, run **Terraform Apply** for your account and `load_balancing`, and read the plan.
   - Expect the change on `module.load_balancers["<key>"].cloudflare_load_balancer_monitor.this`.
   - A destroy or replace of the pool or the load balancer is a reason to stop and ask.
7. Approve `<account>-load_balancing-apply`.

## Check the endpoint before you change the path

Make sure every origin answers the new path with the expected code. If none does, every origin goes unhealthy and the load balancer has nothing to send traffic to.

## What the plan will refuse

The module names the fields `health_check_<field>`. So `health_check_timeout` in an error means your `health_check.timeout`.

| Message | Fix |
|---|---|
| `health_check_timeout ... must be shorter than health_check_interval` | Lower `timeout` or raise `interval`. |
| `health_check_type must be one of` | Use a value from the table above. |
| `health_check_path must begin with "/"` | Add the leading slash. |
| `health_check_method must be GET or HEAD.` | Use `GET` or `HEAD`. |
| `health_check_expected_codes must be a status class` | One value only, such as `2xx` or `200`. Not a list or a range. |
| `health_check_interval must be between 10 and 3600 seconds.` | Pick a value in range. |
| `health_check_timeout must be between 1 and 60 seconds.` | Pick a value in range. |
| `health_check_retries must be between 0 and 5.` | Pick a value in range. |
| `health_check_port must be between 1 and 65535.` | Fix the port. |

## Related

- [Layer: load balancing](Layer-Load-Balancing)
- [Add a load balancer](Load-Balancing-Add-a-Load-Balancer)
- [Add, drain or remove an origin](Load-Balancing-Add-Drain-or-Remove-an-Origin)
- [Troubleshooting](Troubleshooting#load-balancing)
