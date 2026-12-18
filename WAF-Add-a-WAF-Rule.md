# Task: add a WAF rule

| | |
|---|---|
| **Product** | Cloudflare WAF custom rules |
| **File you edit** | `deployment/accounts/<account>/waf.tfvars` |
| **Layer** | [`waf`](Layer-WAF) (tier 3) |
| **Prerequisite** | The zone is in `zones.tfvars` and already exists at Cloudflare |

Most of the time you do not write a rule. You pick one by name from the platform
catalogue.

Edit `deployment/accounts/<account>/waf.tfvars`:

```hcl
waf_trusted_ip_ranges = ["203.0.113.0/24"]

waf_policies = {
  primary = {
    zone_key              = "primary"
    baseline_custom_rules = ["block_admin_from_untrusted", "block_known_exploit_paths"]
  }
}
```

## Steps

1. Find the zone's key in `zones.tfvars`, for example `primary`.
2. If `waf_policies` already has an entry for that `zone_key`, add to it. Do not
   start a second one.
3. Pick rules from [the catalogue](#the-catalogue). Check the "Needs" column.
4. Fill in anything a rule needs, such as `waf_trusted_ip_ranges`.
5. Only if no catalogue rule fits, add a [bespoke rule](#bespoke-rules).
6. Open a pull request. The `waf` layer reads Cloudflare to plan, so CI does not
   plan it. To see the plan before merging,
   [run the plan by hand](Pipeline-Run-a-Workflow-Manually) on your branch with
   layer `waf`.
7. Merge, run the apply, read the `waf` plan and approve it.

## The catalogue

Defined in `deployment/layers/waf/locals.waf.tf`.

| Rule | What it does | Needs |
|---|---|---|
| `block_admin_from_untrusted` | Blocks admin paths from outside your trusted ranges | `waf_trusted_ip_ranges` |
| `log_trusted_admin_access` | Logs admin access from your trusted ranges | `waf_trusted_ip_ranges` |
| `geoblock_countries` | Blocks the countries in `waf_blocked_countries` | `waf_blocked_countries` |
| `block_listed_ips` | Blocks addresses on an account IP list | `waf_ip_blocklist_name` |
| `block_known_exploit_paths` | Blocks probes for `/.env`, `/.git/`, `/vendor/phpunit`, `/.aws/` and `/.DS_Store` | nothing |
| `block_disallowed_methods` | Blocks `TRACE`, `TRACK` and `DEBUG` requests | nothing |
| `block_attack_score` | Blocks requests Cloudflare scores as attacks (attack score 1 to 20) | zone on `business` or above |
| `challenge_undisclosed_bots` | Managed challenge for bot score 1 to 29 that is not a verified bot | `waf_trusted_ip_ranges`, zone on `enterprise`, and `bot_management_enabled = true` |

If a rule needs an input and you leave it empty, the plan fails. That is on
purpose: `block_admin_from_untrusted` with no trusted ranges would block admin
access from everywhere, including from you.

### Before you pick these

- **Admin paths include login pages.** `waf_admin_paths` in
  `defaults.auto.tfvars` has 8 entries, including `/user/login`, `/user/password`
  and `/user/register`. On a public site, `block_admin_from_untrusted` blocks those
  for everyone outside your trusted ranges.
- **Paths match with `contains`.** `/admin` also matches `/administrator` and
  `/blog/admin-tips`.
- **`geoblock_countries` uses the platform list unless you set your own.** Setting
  `waf_blocked_countries` in `waf.tfvars` replaces the list. It does not add to it.
- **`block_listed_ips` needs the `lists` layer.** Set `waf_ip_blocklist_name` to
  the `name` of the list in `lists.tfvars`. The plan cannot check the list exists.
  A wrong name is rejected by Cloudflare at apply. See
  [Block addresses with an IP blocklist](Lists-Block-Addresses-with-an-IP-Blocklist).
- **`challenge_undisclosed_bots` needs Bot Management.** It reads
  `cf.bot_management.score`, which needs an Enterprise zone with the Bot
  Management add-on. See [Rules that need Bot Management](#rules-that-need-bot-management).

## Rules that need Bot Management

Bot Management is an add-on bought per Enterprise zone. `zone_tier` cannot show
it, and Cloudflare rejects the whole ruleset at apply on a zone without it.

So the policy has to opt in once the add-on is confirmed:

```hcl
waf_policies = {
  primary = {
    zone_key               = "primary"
    bot_management_enabled = true
    baseline_custom_rules  = ["challenge_undisclosed_bots"]
  }
}
```

- `bot_management_enabled` defaults to `false`. Leave it off unless the add-on is
  confirmed for that zone.
- The check covers every rule that reads a `cf.bot_management.*` field: catalogue
  rules and your own `custom_block_rules`, `rate_limiting_rules` and
  `managed_exceptions`.
- Account-level rules use `account_waf.bot_management_enabled` instead.

## Bespoke rules

Write the expression yourself in `custom_block_rules`:

```hcl
waf_policies = {
  primary = {
    zone_key = "primary"

    custom_block_rules = [
      {
        name        = "Block legacy XML-RPC endpoint"
        expression  = "http.request.uri.path eq \"/xmlrpc.php\""
        action      = "block"
        description = "Unused here and heavily probed."
      },
    ]
  }
}
```

- `action` defaults to `block`. Others: `challenge`, `managed_challenge`,
  `js_challenge`, `log` and `skip`.
- `description` falls back to `name`. It must be unique in the ruleset.
- `enabled = false` deploys the rule switched off.

New to Cloudflare expressions? Build and test one in the dashboard under Security,
then Rules. Paste it here rather than writing it blind.

## Skip rules

A skip rule turns protection off for whatever it matches. Scope it to a path and a
method, not a whole hostname.

```hcl
custom_block_rules = [
  {
    name       = "Payment callback skips rate limiting"
    expression = "http.request.uri.path eq \"/payments/callback\" and http.request.method eq \"POST\""
    action     = "skip"
    logging    = true
    skip       = { phases = ["http_ratelimit"] }
  },
]
```

`skip` must set at least one of these:

| Field | Accepts | Effect |
|---|---|---|
| `ruleset` | `"current"` only | Stops the rest of the custom ruleset |
| `phases` | `http_ratelimit`, `http_request_firewall_managed`, `http_request_sbfm` | Skips whole later phases |
| `products` | `waf`, `rateLimit`, `uaBlock`, `bic`, `hot`, `securityLevel`, `zoneLockdown` | Skips legacy products |

- Your rules run after the baseline, so a skip cannot undo a baseline block that
  has already fired.
- To turn off one managed rule for some traffic, do not use a skip here. Use a
  managed exception: see [Turn on managed rules](WAF-Turn-On-Managed-Rules).
- Cloudflare does not log a skip by default. Set `logging = true` so it shows in
  Security Events. `logging` is only allowed on a skip rule.

## One policy per zone

Cloudflare allows one entry-point ruleset per phase per zone. Two `waf_policies`
entries with the same `zone_key` fail the plan, so merge them.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Unknown baseline rule name in ...` | Misspelt catalogue name. The message lists every valid one. |
| `A baseline WAF rule was selected without the input it depends on` | Set the input the message names. |
| `A baseline custom rule is selected on a zone below the plan that exposes the field it reads` | `block_attack_score` needs a `business` zone, `challenge_undisclosed_bots` an `enterprise` one. Set the real `zone_tier` or drop the rule. |
| `A WAF rule reads a cf.bot_management.* field where the Bot Management add-on has not been confirmed` | Once the add-on is confirmed, set `bot_management_enabled = true` on the policy. Otherwise drop the rule. See [Rules that need Bot Management](#rules-that-need-bot-management). |
| `Two waf_policies entries target the same zone_key` | Merge the two policies. |
| `zone_key does not match any entry in var.zones` | Typo, or a zone not in `zones.tfvars`. Valid keys are in the message. |
| `custom_block_rules[*].action must be one of` | Use one of the listed actions. |
| `` `skip` must be set when action is "skip", and omitted otherwise `` | Add a `skip` block to a skip rule, or remove it from any other rule. |
| `A skip rule must say what to skip` | Set `skip.ruleset`, `skip.phases` or `skip.products`. |
| `skip.rulesets is not accepted in http_request_firewall_custom` | Use a managed exception instead. |
| `` `logging` is only settable on a skip rule `` | Remove `logging` from a non-skip rule. |
| `Custom firewall rules must be uniquely labelled` | Two rules share a description. Bot rules are labelled `Bot traffic - <behaviour> (<action>)`. |
| `Each waf_trusted_ip_ranges entry must be an IPv4/IPv6 address or a CIDR range` | Fix the address, for example `203.0.113.0/24`. |
| `Each waf_blocked_countries entry must be an uppercase ISO 3166-1 alpha-2 code` | Use codes like `"CN"`, not names. |
| `failed to make http request` | The zone does not exist at Cloudflare yet. Apply `zones` first. See [Add a zone](Zones-Add-a-Zone). |

## Related

- [Layer: WAF](Layer-WAF)
- [Add a rate limit](WAF-Add-a-Rate-Limit)
- [Turn on managed rules](WAF-Turn-On-Managed-Rules)
- [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
