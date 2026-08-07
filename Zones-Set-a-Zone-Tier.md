# Task: set a zone's tier

| | |
|---|---|
| **Product** | Cloudflare zone plans |
| **File you edit** | `deployment/accounts/<account>/zones.tfvars` |
| **Layer** | `zones` (tier 1), read by `waf` |
| **Billing** | Describes the plan by default. Buys it only if you opt in, see below |

Every zone declares the Cloudflare plan it is on, in `zones.tfvars`:

```hcl
zones = {
  primary = { domain_name = "example.com", zone_tier = "business" }
  mail    = { domain_name = "example.org" }
}
```

Leave `zone_tier` out and the zone falls back to `default_zone_tier`, which is
`free`. Valid values are the plan IDs Cloudflare's API accepts: `free`, `lite`,
`pro`, `pro_plus`, `business`, `enterprise`, and the reseller equivalents
`partners_free`, `partners_pro`, `partners_business`, `partners_enterprise`,
`partners_ent`.

It lives in `zones.tfvars` rather than `dns.tfvars` because the `waf` layer needs
it too, and that layer is only ever given the inventory file.

**By default this describes the plan, it does not buy it.** Nothing in a normal
run changes a Cloudflare subscription. What `zone_tier` does is gate features: a
bot management setting the plan cannot support fails the plan, naming the field
and the tier it needs, instead of failing mid-apply with a Cloudflare error that
names neither.

If you do want Terraform to own the plan itself, set
`manage_zone_subscriptions = true` on the `zones` layer, or `manage_subscription
= true` on one zone in `dns.tfvars`. Read the warning below before you do.

## Managing subscriptions changes billing

`manage_zone_subscriptions = true` makes `terraform apply` set each zone's rate
plan. Before turning it on:

- **An upgrade is charged to the account.** A typo in `zone_tier` is a billing
  event, not a validation error.
- **A downgrade takes effect immediately on a live zone**, stripping entitlements
  such as WAF rule allowances, rate limiting and Bot Management in the same
  apply that changes the plan.
- **The token needs Billing Read and Billing Write**, which the layer otherwise
  does not require. Use a separate, deliberately scoped token for that run rather
  than adding billing rights to the token used for routine DNS work.

The plan prints a warning listing every zone whose plan the run would change.
Read it. It is a `check`, so it does not block the apply.

## What the plan will tell you

| Message | Meaning |
|---|---|
| `BILLING: this run manages the Cloudflare rate plan for N zone(s)` | A warning, not an error. `manage_zone_subscriptions` is on, so the apply will change plans and billing. |
| `bot_traffic is configured on a zone below bot_traffic_min_tier` | The zone's `zone_tier` is below `pro`. Set the plan the zone is really on, or drop `bot_traffic`. |
| `bot_management sets fields the zone's tier does not support` | A plan-locked setting on too low a tier. The error names each field and the tier it needs. |

## Related

- [Add a zone](Zones-Add-a-Zone)
- [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic) — the
  main consumer of the tier
- [Troubleshooting](Troubleshooting)
