# Task: control bot and AI crawler traffic

| | |
|---|---|
| **Product** | Cloudflare Bot Management, AI crawler controls |
| **Files you edit** | `deployment/accounts/<account>/dns.tfvars` and `waf.tfvars` |
| **Layers** | `zones` (tier 1) and `waf` (tier 2) |
| **Prerequisite** | Zone on `bot_traffic_min_tier` or above, `pro` by default |

Bot handling is split across two layers, and the split is not arbitrary.
Cloudflare allows exactly one entry-point ruleset per phase per zone, and the
`waf` layer already owns the phase the per-category rules need.

**Coarse, zone-level posture, in `dns.tfvars`:**

```hcl
zone_config = {
  primary = {
    bot_management = {
      sbfm_definitely_automated = "block"
      sbfm_likely_automated     = "managed_challenge"
      sbfm_verified_bots        = "allow"

      ai_bots_protection = "block"
      crawler_protection = "enabled"
    }
  }
}
```

**Per-behaviour rules, in `waf.tfvars`:**

```hcl
waf_policies = {
  primary = {
    zone_key = "primary"

    bot_traffic = {
      search   = "allow"
      agent    = "managed_challenge"
      training = "block"
    }
  }
}
```

The three behaviours are Cloudflare's current AI bot taxonomy:

| Behaviour | What the bot is doing |
|---|---|
| `search` | Indexes your content so it can answer questions about it later |
| `agent` | Acts in real time on a person's behalf, such as a chat fetch bot or a browser-use agent |
| `training` | Crawls your content to train or fine-tune a model, absorbing it permanently |

Each takes `allow`, `log`, `managed_challenge`, `js_challenge`, `challenge` or
`block`. Leave one out and that behaviour is not touched.

## Two things to understand before you rely on this

- **These rules only see verified bots.** A crawler that does not identify
  itself, or spoofs a browser user agent, has no category and passes straight
  through them. That traffic is what `ai_bots_protection` in `dns.tfvars` is for.
  Use both.
- **`allow` is a skip.** The bot rules are emitted at the top of the zone's
  custom ruleset, ahead of the baseline and your own rules, and `allow` stops
  evaluation there. That ordering is the whole point: it is what lets search
  crawlers through a baseline that would otherwise challenge them. It also means
  an over-broad `allow` skips your own rules, so keep the categories tight.

## Tier requirement

Bot rules need the zone on `bot_traffic_min_tier` or above, which defaults to
`pro`. Set the zone's real [`zone_tier`](Zones-Set-a-Zone-Tier) and the plan tells
you if it is short.

## Overriding categories

Which categories a behaviour matches is in
`locals.tf` in the [`waf` module](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-waf/blob/main/locals.tf). If Cloudflare adds one before the module does,
override it per policy rather than waiting:

```hcl
bot_traffic = {
  training           = "block"
  category_overrides = { training = ["AI Crawler", "Some New Category"] }
}
```

Check the `bot_traffic_rules` output after a plan to confirm what each behaviour
actually resolved to.

## What the plan will refuse

| Message | Fix |
|---|---|
| `bot_traffic is configured on a zone below bot_traffic_min_tier` | Set the plan the zone is really on in `zones.tfvars`, or drop `bot_traffic` for that policy. |
| `bot_management sets fields the zone's tier does not support` | A plan-locked setting on too low a tier. The error names each field and the tier it needs. |
| `bot_management sets fight_mode = true alongside sbfm_*` | Bot Fight Mode and Super Bot Fight Mode are the same control at two plan levels. Set one. |
| `bot_traffic.category_overrides sets an empty category list` | An override with no categories would emit `in {}`, which Cloudflare rejects. Remove the behaviour instead. |

## Related

- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Troubleshooting](Troubleshooting)
