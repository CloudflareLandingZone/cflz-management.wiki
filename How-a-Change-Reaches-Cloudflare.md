# How a change reaches Cloudflare

The delivery model every task on this wiki assumes.

```
edit a .tfvars file
        |
   open a pull request
        |
   CI checks + a plan, posted as a PR comment      <- nothing has changed yet
        |
   review and merge
        |
   apply runs, and pauses for approval             <- last chance to stop
        |
   you approve, Terraform applies that exact plan
```

Five things worth knowing about that loop.

A plan is free and reversible. It reads your Cloudflare account and reports what
would change. Nothing happens to a customer until somebody approves an apply.

The apply consumes the plan file from earlier in the same run. There is no
`-auto-approve` anywhere in the repository, and if state moved between the plan and
your approval, Terraform rejects the plan as stale rather than doing something you
did not review.

Only affected work runs. Change `accounts/account_a/waf.tfvars` and only the `waf`
layer for `account_a` is planned. Change a module and every layer that calls it is
planned, for every account.

`zones` goes first, then `waf`, `load_balancing` and `r2`. The apply workflow handles
that ordering for you.

There is no destroy button. Removing a zone from configuration will show up as a
destroy in a plan, and you should treat that with suspicion, because it takes every
DNS record in that zone with it.

## What you need

Write access to the repository, and a browser.

You do not need Terraform installed. You do not need a Cloudflare API token. You do
not need the R2 state credentials. Those live in GitHub Environments and only the
pipeline can reach them.

A local checkout and an editor are convenient for anything more than a one line
change, but the GitHub web editor is fine for a DNS record.

## Where things live

You only ever edit files under `deployment/accounts/`.

```
deployment/accounts/account_a/
├── account.tfvars              the Cloudflare account ID
├── zones.tfvars                which zones exist: key -> domain name, and its tier
├── dns.tfvars                  zone settings, TLS posture, bot posture, DNS records
├── waf.tfvars                  firewall and rate limiting policies
├── load_balancing.tfvars       load balancers, pools, health checks
├── r2.tfvars                   object storage buckets, CORS, lifecycle, retention
├── account_governance.tfvars   who can sign in to the account, and with what
├── zerotrust.tfvars            Cloudflare Access: who reaches what, and how
└── wan.tfvars                  Cloudflare WAN: site tunnels and static routes
```

Everything under `deployment/layers/`, and the modules the layers call from
their own `terraform-cloudflare-lz-*` repositories, is the engine. If you find
yourself editing a `.tf` file to configure a customer, stop, because that change
belongs upstream. See
[CONTRIBUTING.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/CONTRIBUTING.md).

## Which file maps to which layer

| File | Layer | Tier |
|---|---|---|
| `zones.tfvars`, `dns.tfvars` | `zones` | 1 |
| `waf.tfvars` | `waf` | 2 |
| `load_balancing.tfvars` | `load_balancing` | 2 |
| `r2.tfvars` | `r2` | 2 |
| `account_governance.tfvars` | `account_governance` | account scoped |
| `zerotrust.tfvars` | `zerotrust` | account scoped |
| `wan.tfvars` | `wan` | account scoped |

Tier 2 layers resolve a zone through the Cloudflare API, so the zone has to exist
before they can plan. See
[Add a zone](Zones-Add-a-Zone#use-two-pull-requests-if-the-zone-also-needs-waf-a-load-balancer-or-an-r2-custom-domain).

## Related

- [Your first change, start to finish](Your-First-Change)
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
