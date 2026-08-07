# Task: add a zone

| | |
|---|---|
| **Product** | Cloudflare DNS / zones |
| **Files you edit** | `deployment/accounts/<account>/zones.tfvars` and `dns.tfvars` |
| **Layer** | `zones` (tier 1) |
| **After the apply** | Delegate at the registrar, see below |

Two files, because identity is kept apart from configuration. Every layer needs to
know that `shop` means `example.net`; only the `zones` layer needs to know what
records it has.

First `zones.tfvars`:

```hcl
zones = {
  primary = { domain_name = "example.com" }
  shop    = { domain_name = "example.net" }
}
```

Then `dns.tfvars`:

```hcl
zone_config = {
  shop = {
    dns_records = [
      { name = "@", type = "A", content = "203.0.113.20", ttl = 1, proxied = true },
    ]
  }
}
```

The key, `shop` here, is permanent. Renaming it later destroys the zone and recreates
it, taking every DNS record with it. Keys are scoped to their account, so
`account_a`'s `primary` and `account_b`'s `primary` are unrelated.

## Use two pull requests if the zone also needs WAF, a load balancer or an R2 custom domain

The `waf`, `load_balancing` and `r2` layers find a zone by looking its domain name up
through the Cloudflare API. Before the zone exists there is nothing to find, so a
pull request that adds a zone *and* its WAF policy will fail the `waf` plan and you
will not be able to merge it.

Split it:

1. First pull request adds the zone. Merge and approve the apply.
2. Second pull request adds the WAF, load balancer or custom domain configuration.
   Its plan now resolves the zone and succeeds.

The apply workflow itself is not the problem here. It plans tier 2 only after tier 1
has applied, so if both changes ever do land on `main` together it still works. It is
the pull request plan that cannot succeed early, and that is the check standing
between you and a merge.

## Then delegate at your registrar

A new zone sits in `pending` until the domain's registrar points at Cloudflare's
nameservers. Nothing serves traffic until you do this, and it is the usual reason an
apply succeeds but the site does not work.

After the apply, get the assigned nameservers from the Cloudflare dashboard, on the
zone's Overview page. Set them at the registrar. The zone goes `active` within
minutes to hours.

Until it does, expect `waf` and `load_balancing` plans for that zone to fail on the
lookup, and `r2` too if a bucket is served from a hostname in it.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Each zones entry must have a distinct domain_name` | One zone per domain per account. |
| `zone_config has entries with no matching zone in var.zones` | A key in `dns.tfvars` that is not in `zones.tfvars`. Without the check that zone would deploy with no DNS records. |
| `failed to make http request` on `waf`, `load_balancing` or `r2` | The zone does not exist yet. Add the zone in its own pull request first. |

## Related

- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [Troubleshooting](Troubleshooting#the-plan-wants-to-destroy-something)
