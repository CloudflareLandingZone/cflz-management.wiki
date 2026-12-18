# Task: control bot and AI crawler traffic

| | |
|---|---|
| **Product** | Cloudflare Bot Management, AI crawler controls |
| **Files you edit** | `deployment/accounts/<account>/zone_config.tfvars` and `waf.tfvars` |
| **Layers** | `zones` (tier 2) and [`waf`](Layer-WAF) (tier 3) |
| **Prerequisite** | Zone on `bot_traffic_min_tier` or above for the `waf` part, `pro` by default |

Bot handling is split across two files and two layers. The split is not arbitrary.
Cloudflare allows one entry-point ruleset per phase per zone, and the `waf` layer
already owns the phase the per-category rules need.

| File | Layer | What it controls |
|---|---|---|
| `zone_config.tfvars`, `bot_management` | `zones` | Zone-wide posture: Bot Fight Mode, Super Bot Fight Mode, `ai_bots_protection` |
| `waf.tfvars`, `bot_traffic` | `waf` | Per-behaviour rules for verified bots: search, agent, training |

`zone_config.tfvars` used to be called `dns.tfvars`. `dns.tfvars` now belongs to
the `dns` layer and holds DNS records only.

## Zone-level posture, in `zone_config.tfvars`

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

This example needs a `business` zone, because `sbfm_likely_automated` is
Business or above.

- A zone's `bot_management` replaces the account default
  (`default_bot_management` in the `zones` layer) whole. It does not merge, so
  state the full posture.
- With neither set, the layer leaves the zone's current bot settings alone.

| Field | Accepts | Plan needed |
|---|---|---|
| `fight_mode` | `true` or `false` | Free or Lite only |
| `sbfm_definitely_automated` | `allow`, `block`, `managed_challenge` | Pro or above |
| `sbfm_likely_automated` | `allow`, `block`, `managed_challenge` | Business or above |
| `sbfm_verified_bots` | `allow`, `block` | Pro or above |
| `ai_bots_protection` | `block`, `disabled`, `only_on_ad_pages` | No floor checked |
| `crawler_protection` | `enabled`, `disabled` | No floor checked |

The full list, including the Enterprise-only fields, is in
`deployment/layers/zones/variables.tf` and the
[`zone-rules` module](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-zone-rules).

## Per-behaviour rules, in `waf.tfvars`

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

The three behaviours are Cloudflare's AI bot taxonomy:

| Behaviour | What the bot is doing | Default categories |
|---|---|---|
| `search` | Indexes your content so it can answer questions about it later | `Search Engine Crawler`, `AI Search` |
| `agent` | Acts in real time on a person's behalf, such as a chat fetch bot | `AI Assistant` |
| `training` | Crawls your content to train or fine-tune a model | `AI Crawler` |

- Each takes `allow`, `log`, `managed_challenge`, `js_challenge`, `challenge` or
  `block`.
- Leave a behaviour out and it is not touched.
- `enabled = false` deploys the bot rules switched off.

## Steps

1. Check the zone's `zone_tier` in `zones.tfvars` is the plan it is really on.
2. Set zone-wide posture in `zone_config.tfvars`, if you need it.
3. Add `bot_traffic` to the zone's `waf_policies` entry in `waf.tfvars`.
4. Open a pull request. The `waf` layer is not planned by CI. To see the plan
   before merging, [run the plan by hand](Pipeline-Run-a-Workflow-Manually) on your
   branch for each layer you changed.
5. Merge and run the apply. It applies `zones` before `waf`. Approve each plan.
6. Check the `bot_traffic_rules` output to confirm what each behaviour became.

## Two things to understand before you rely on this

- **These rules only see verified bots.** A crawler that does not identify
  itself, or spoofs a browser user agent, has no category. It passes straight
  through `bot_traffic`. That traffic is what `ai_bots_protection` is for. Use
  both.
- **`allow` is a skip.** Bot rules sit at the top of the zone's custom ruleset,
  ahead of the baseline and your own rules. `allow` skips the rest of that ruleset,
  so a search crawler gets past a baseline rule that would challenge it. Rate
  limits and managed rules still apply. An over-broad `allow` skips your own custom
  rules too, so keep the categories tight.

## Unverified bots by score (Enterprise)

To challenge automation that does not identify itself, select the
`challenge_undisclosed_bots` catalogue rule. It challenges bot score 1 to 29 that
is not a verified bot.

- It needs an `enterprise` zone with the Bot Management add-on, and
  `bot_management_enabled = true` on the policy.
- Lower plans have no field that scores unverified bots.

See [Rules that need Bot Management](WAF-Add-a-WAF-Rule#rules-that-need-bot-management).

## Tier requirement

`bot_traffic` needs the zone on `bot_traffic_min_tier` or above, `pro` by default.
Set the zone's real [`zone_tier`](Zones-Set-a-Zone-Tier) and the plan tells you if
it is short.

## Overriding categories

The default categories are in `locals.tf` in the
[`waf` module](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-waf/blob/main/locals.tf).
If Cloudflare adds a category before the module does, override it per policy:

```hcl
bot_traffic = {
  training           = "block"
  category_overrides = { training = ["AI Crawler", "Some New Category"] }
}
```

- Keys must be `search`, `agent` or `training`.
- You can only override a behaviour that has an action set.

## What the plan will refuse

| Message | Fix |
|---|---|
| `bot_traffic is configured on a zone below bot_traffic_min_tier` | Set the zone's real plan in `zones.tfvars`, or drop `bot_traffic` for that policy. |
| `bot_traffic.search, .agent and .training must each be one of` | Use one of the listed actions. |
| `bot_traffic.category_overrides keys must be one of: search, agent, training` | Fix the key. |
| `bot_traffic.category_overrides names a behaviour that has no action set` | Set an action for that behaviour, or remove the override. |
| `bot_traffic.category_overrides sets an empty category list` | An empty list would emit `in {}`, which Cloudflare rejects. Remove the behaviour instead. |
| `bot_management sets fields the zone's tier does not support` | A field above the zone's plan. The message names each field and the plan it needs. |
| `bot_management sets fight_mode = true alongside sbfm_*` | Bot Fight Mode and Super Bot Fight Mode are the same control at two plan levels. Set one. |

## Related

- [Layer: WAF](Layer-WAF)
- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Troubleshooting](Troubleshooting)
