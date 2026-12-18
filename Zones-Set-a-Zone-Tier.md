# Task: set a zone's tier

| | |
|---|---|
| **Product** | Cloudflare zone plans, zone-level bot management |
| **File you edit** | `deployment/accounts/<account>/zones.tfvars`. Bot posture goes in `zone_config.tfvars` |
| **Layer** | `zones` (tier 2). Also read by `waf` and `logpush` |
| **Billing** | Describes the plan by default. Buys it only if you opt in, see below |

Set `zone_tier` on the zone in `zones.tfvars` to the Cloudflare plan it is on:

```hcl
zones = {
  primary = { domain_name = "example.com", zone_tier = "business" }
  mail    = { domain_name = "example.org" }
}
```

Leave it out and the zone counts as `default_zone_tier`, which is `free`.

**By default this describes the plan, it does not buy it.** Nothing in a normal run
changes a Cloudflare subscription. The tier gates features, so a setting the plan
cannot have fails the plan by name, rather than failing at apply with an error that
names nothing.

## Valid values

The plan IDs the Cloudflare API accepts:

| Value | Gates like |
|---|---|
| `free`, `partners_free` | Free |
| `lite` | Above Free, but no Super Bot Fight Mode |
| `pro`, `pro_plus`, `partners_pro` | Pro |
| `business`, `partners_business` | Business |
| `enterprise`, `partners_enterprise`, `partners_ent` | Enterprise |

## Why it lives in `zones.tfvars`

Other layers need it and only get the inventory file. They never see `zone_config`.

| Layer | What it gates on the tier |
|---|---|
| `zones` | `bot_management` fields, see below |
| `waf` | `bot_traffic` (Pro or above by default), managed rulesets (Pro or above by default), some baseline rules (`challenge_undisclosed_bots` needs Enterprise), `account_waf` zones (Enterprise only) |
| `logpush` | Zone-scoped jobs (Enterprise by default) |

Each layer has its own `default_zone_tier`, all `free`. Set `zone_tier` on every
paid zone, so no layer has to fall back to a default.

## Steps

1. Find the zone's real plan in the Cloudflare dashboard.
2. Set `zone_tier` on the zone in `zones.tfvars`.
3. Open a pull request. CI plans the `zones` layer offline and runs the tier checks.
4. Merge, then run `Terraform Apply` for the account. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).

A change to `zones.tfvars` plans every layer that reads it, for that account.

## Set the zone's bot posture

Zone-level bot management goes in `zone_config.tfvars`, and is gated on the tier.

```hcl
zone_config = {
  primary = {
    bot_management = {
      sbfm_definitely_automated = "block"
      sbfm_likely_automated     = "managed_challenge"
      sbfm_verified_bots        = "allow"
      ai_bots_protection        = "block"
    }
  }
}
```

| Field | Tier needed |
|---|---|
| `fight_mode` | Free or Lite only. On Pro and above use the `sbfm_*` fields |
| `sbfm_definitely_automated`, `sbfm_verified_bots`, `sbfm_static_resource_protection`, `optimize_wordpress` | Pro or above |
| `sbfm_likely_automated` | Business or above |
| `enable_js`, `auto_update_model`, `suppress_session_score` | Enterprise with a Bot Management subscription |
| `ai_bots_protection`, `crawler_protection`, `content_bots_protection`, `bm_cookie_enabled`, `is_robots_txt_managed`, `cf_robots_variant` | No gate in the code |

Three things to know:

- **A zone's block replaces the platform default whole.** State the zone's full posture, not just the change.
- **Removing the block does not revert anything.** The last applied values stay live on the zone.
- **`fight_mode` and the `sbfm_*` fields are one control.** Set one or the other.

Per-category rules for search, agent and training bots are a separate `waf`
setting. See [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic).

## Managing subscriptions changes billing

To let Terraform own a zone's plan, set `manage_subscription = true` on that zone in
`zone_config.tfvars`. `manage_zone_subscriptions` in the layer's `defaults.auto.tfvars`
does the same for every zone, in every account.

```hcl
zone_config = {
  primary = {
    manage_subscription = true
  }
}
```

Before you do:

- **An upgrade is charged to the account.** A typo in `zone_tier` becomes a billing event.
- **A downgrade takes effect at once on a live zone.** It strips entitlements such as WAF rule allowances, rate limiting and Bot Management in the same apply.
- **The token needs `Billing:Read` and `Billing:Write`.** The routine `zones` token does not have them. Use a separate token for that run, then take it away. A platform admin sets this up.

The plan shows a `BILLING` warning that lists every zone whose plan the run would
change. Read it. It is a warning, so it does not stop the apply.

## What the plan will refuse

| Message | Fix |
|---|---|
| `zones[*].zone_tier must be one of:` ... | Use a value from the table above. |
| `bot_management sets fields the zone's tier does not support` | Set the plan the zone is really on, or drop the fields. The message names each field and the tier it needs. |
| `bot_management sets fight_mode = true alongside` ... | Set `fight_mode` or the `sbfm_*` fields, not both. |
| `bot_management.<field> must be one of:` ... | Use a value from the message. |
| `bot_traffic is configured on a zone below bot_traffic_min_tier` | From `waf`. Set the zone's real `zone_tier`, or drop `bot_traffic`. |
| `Managed rulesets are configured on a zone below managed_rules_min_tier` | From `waf`. Set the zone's real `zone_tier`, or drop the managed rulesets. |
| `These zone-scoped jobs target a zone below logpush_min_zone_tier` | From `logpush`. Set the zone's real `zone_tier`, or drop the job. |
| `BILLING: this run manages the Cloudflare rate plan for N zone(s)` | A warning. The apply will change plans and billing. Check every `zone_tier` first. |

## Related

- [Layer: Zones](Layer-Zones)
- [Add a zone](Zones-Add-a-Zone)
- [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic)
- [Troubleshooting](Troubleshooting)
