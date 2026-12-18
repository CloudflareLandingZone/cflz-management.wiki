# Layer: WAF

| | |
|---|---|
| **Product** | Cloudflare WAF: custom rules, rate limiting, managed rules, verified bot rules |
| **File you edit** | `deployment/accounts/<account>/waf.tfvars` |
| **Layer folder** | `deployment/layers/waf/` |
| **Tier/order** | Tier 3 of 3. Applies after `zones` and `lists` (tier 2) |
| **Depends on** | The zone existing at Cloudflare (`zones`). The IP list named in `waf_ip_blocklist_name` (`lists`) |
| **Module(s)** | [`terraform-cloudflare-lz-waf`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-waf) and [`terraform-cloudflare-lz-account-waf`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-account-waf), both pinned to `1.0.0` |
| **Apply environment** | `<account>-waf-apply`, token `terraform-waf-apply` (`Zone WAF:Edit`, plus `Account WAF:Edit` only where account-level WAF is on) |

You write one `waf_policies` entry per zone. Most of it is picking rules by name
from the platform catalogue in `deployment/layers/waf/locals.waf.tf`.

The layer also reads `zones.tfvars`. It never creates a zone: it looks each zone up
by domain name, so the zone has to exist first.

## What this layer manages

- Custom firewall rules (`http_request_firewall_custom`): baseline rules from the
  catalogue, then your own `custom_block_rules`.
- Rate limiting rules (`http_ratelimit`): baseline rate limits, then your own
  `rate_limiting_rules`.
- Managed rules (`http_request_firewall_managed`): the Cloudflare Managed Ruleset,
  the OWASP Core Ruleset, other managed rulesets by ID, and exceptions to them.
- Per-category rules for verified bots (`bot_traffic`), at the top of the custom
  ruleset.
- Account-level WAF rulesets for Enterprise zones, only when
  `account_waf_enabled = true`.

Each zone gets up to three rulesets, and only the ones it has content for:

| Phase | Default dashboard name | Contents, in order |
|---|---|---|
| `http_request_firewall_custom` | `Custom rules - <domain>` | Bot rules, baseline custom rules, your `custom_block_rules` |
| `http_ratelimit` | `Rate limiting - <domain>` | Baseline rate limits, your `rate_limiting_rules` |
| `http_request_firewall_managed` | `Managed rules - <domain>` | Exceptions first, then the managed rulesets they apply to |

A zone with no policy gets no rulesets at all.

## What it does not manage

| Thing | Where it lives |
|---|---|
| Bot Fight Mode, Super Bot Fight Mode, `ai_bots_protection` | `bot_management` in `zone_config.tfvars`, the `zones` layer. See [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic). |
| The zone's plan (`zone_tier`) | `zones.tfvars`. This layer reads it to gate features but never changes it. See [Set a zone's tier](Zones-Set-a-Zone-Tier). |
| The IP list `block_listed_ips` blocks on | `lists.tfvars`, the [`lists` layer](Layer-Lists). Only the name is shared, so keep the two in step by hand. |
| The addresses in that list | Nobody in Terraform. They are maintained operationally, so an incident block needs no pipeline run. |
| Cache, transform, origin and redirect rules | The [`rules` layer](Layer-Rules). |

## Inputs at a glance

The full reference is the `description` and `validation` blocks in
`deployment/layers/waf/variables.tf`.

**Per zone, inside `waf_policies.<key>`:**

| Input | What it is for |
|---|---|
| `zone_key` | The key from `zones.tfvars`. One policy per zone. |
| `baseline_custom_rules` | Custom rules from the catalogue, by name. |
| `baseline_rate_limits` | Rate limits from the catalogue, by name. |
| `baseline_managed_rulesets` | `cloudflare_managed` and `owasp_core`. |
| `baseline_managed_exceptions` | Catalogue exceptions, currently `html_submission`, each with the `hostnames` it covers. |
| `custom_block_rules` | Your own custom rules. Run after the baseline. |
| `rate_limiting_rules` | Your own rate limits. Run after the baseline. |
| `managed_rulesets` | Other managed rulesets, by raw Cloudflare ruleset ID. |
| `managed_exceptions` | Your own exceptions to managed rules. |
| `bot_traffic` | Actions for verified `search`, `agent` and `training` bots. |
| `bot_management_enabled` | Default `false`. Set `true` only once the zone's Bot Management add-on is confirmed. Any rule reading `cf.bot_management.*` needs it. |
| `custom_ruleset_name`, `rate_limit_ruleset_name`, `managed_ruleset_name` | Dashboard names. Optional. |

**Account-wide settings that feed the catalogue:**

| Input | Default | What it is for |
|---|---|---|
| `waf_trusted_ip_ranges` | `[]` | Your egress and VPN ranges. Several baseline rules need it. |
| `waf_admin_paths` | 8 paths in `defaults.auto.tfvars` | Paths the admin rules treat as administrative. Matched with `contains`. |
| `waf_blocked_countries` | 18 codes in `defaults.auto.tfvars` | Countries `geoblock_countries` blocks. An account list replaces it. |
| `waf_ip_blocklist_name` | `null` | Name of the `lists` layer IP list `block_listed_ips` uses. |
| `waf_managed_rules_action` | `null` | Force one action on every Cloudflare Managed rule. `log` for a first rollout. |
| `waf_owasp_paranoia_level` | `1` | OWASP paranoia levels above this are switched off. |
| `waf_owasp_score_threshold` | `40` | OWASP anomaly score that triggers the action. Lower acts on more traffic. |
| `waf_owasp_action` | `null` | Action when the OWASP score is crossed. |
| `waf_html_submission_paths` | `[]` | Routes `html_submission` covers, as regular expressions. |
| `waf_html_submission_methods` | `["POST"]` | Methods `html_submission` covers. |
| `waf_html_submission_skip_rule_ids` | `[]` | Cloudflare Managed rule IDs `html_submission` skips. |

**Tier gates:**

| Input | Effective default | What it is for |
|---|---|---|
| `default_zone_tier` | `free` | Plan assumed for a zone with no `zone_tier`. Must match the `zones` layer. |
| `bot_traffic_min_tier` | `pro` | Lowest plan allowed to use `bot_traffic`. |
| `managed_rules_min_tier` | `pro` | Lowest plan allowed to use managed rulesets. Pro is Cloudflare's published floor for both managed rulesets. |

**Account-level WAF:**

| Input | Default | What it is for |
|---|---|---|
| `account_waf_enabled` | `false` | Turn on account-level rulesets. Needs the account-level WAF entitlement. |
| `account_waf_baseline_custom_rules` | `block_known_exploit_paths`, `block_disallowed_methods`, `block_attack_score` | Catalogue rules run at account level. |
| `account_waf_baseline_managed_rulesets` | `cloudflare_managed`, `owasp_core` | Managed rulesets run at account level. |
| `account_waf` | `{}` | `zone_keys`, `bot_management_enabled`, your own `custom_rules`, `managed_rulesets` and `managed_exceptions`. |

## Evaluation order

Cloudflare runs the phases in this order: custom rules, rate limiting, managed rules.

Inside the custom ruleset, bot rules run first, then the baseline, then your rules.
So your own rule cannot undo a baseline block that has already fired.

Two ways round that, both deliberate:

- A `bot_traffic` `allow` skips the rest of the custom ruleset, baseline included.
- A skip rule with `skip.phases` can skip the rate limiting and managed phases.

## Account-level WAF

Off by default. Turn it on only when the account has the account-level WAF
entitlement. Cloudflare rejects it at apply time without one, and a plan cannot tell.

1. Confirm the entitlement.
2. Ask a repository admin to re-issue `terraform-waf-apply` with Account WAF
   permission: `ACCOUNT_WAF=1` in `.github/scripts/bootstrap-account-tokens.sh`.
3. Set `account_waf_enabled = true` in `waf.tfvars`.

```hcl
account_waf_enabled = true

account_waf = {
  zone_keys = [] # empty means every Enterprise zone in the account
}
```

- Account-level rules only run on Enterprise zones.
- An empty `zone_keys` also covers Enterprise zones this repository does not manage.
- A zone's own exceptions do not reach account-level rules. Use
  `account_waf.managed_exceptions`.
- Turning it off again destroys the account-level rulesets on the next apply.

## Guardrails

The plan stops on these. Messages are shortened; the real one names the policy.

| Message | Fix |
|---|---|
| `Two waf_policies entries target the same zone_key` | Merge them into one policy. Cloudflare allows one entry-point ruleset per phase per zone. |
| `zone_key does not match any entry in var.zones` | Typo, or a zone missing from `zones.tfvars`. Valid keys are in the message. |
| `Unknown baseline rule name in ...` | Misspelt catalogue name. The message lists every valid one. |
| `A baseline WAF rule was selected without the input it depends on` | Set the input the message names, for example `waf_trusted_ip_ranges`. |
| `A baseline custom rule is selected on a zone below the plan that exposes the field it reads` | `block_attack_score` needs `business`, `challenge_undisclosed_bots` needs `enterprise`. Set the real `zone_tier`, or drop the rule. |
| `A WAF rule reads a cf.bot_management.* field where the Bot Management add-on has not been confirmed` | Once the add-on is confirmed, set `bot_management_enabled = true` on the policy (`account_waf.bot_management_enabled` for account-level rules). Otherwise drop the rule. |
| `Managed rulesets are configured on a zone below managed_rules_min_tier` | Set the real `zone_tier`, or drop the managed rulesets for that policy. |
| `bot_traffic is configured on a zone below bot_traffic_min_tier` | Set the real `zone_tier`, or drop `bot_traffic`. |
| `A baseline managed exception has nothing to skip` | Add the managed ruleset the exception targets, or drop the exception. |
| `baseline_managed_exceptions[*].hostnames must list at least one hostname` | Give lowercase full hostnames. No wildcards. |
| `custom_block_rules[*].action must be one of` | Use `block`, `challenge`, `managed_challenge`, `js_challenge`, `log` or `skip`. |
| `rate_limiting_rules[*].period must be one of: 10, 60, 120, 300, 600, 3600` | Pick one of those periods. |
| `must leave mitigation_timeout unset or 0` | A `log` rate limit takes no timeout. Delete the line. |
| `account_waf.zone_keys names zones that are not Enterprise` | Use a zone policy for that zone instead. |
| `failed to make http request` | The zone does not exist at Cloudflare yet. Apply `zones` first. |

The plan also warns, without stopping, when `account_waf` is set but
`account_waf_enabled` is `false`, and when a zone runs a managed ruleset the
account level already runs.

## Outputs worth reading

| Output | Tells you |
|---|---|
| `resolved_zone_ids` | Which zone ID each key resolved to. |
| `bot_traffic_rules` | The exact expression each bot behaviour became. |
| `managed_rulesets` | Which managed rulesets each zone executes. |
| `managed_exceptions` | Exactly which traffic is exempt from managed rules. |

## Related

- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [Add a rate limit](WAF-Add-a-Rate-Limit)
- [Turn on managed rules](WAF-Turn-On-Managed-Rules)
- [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic)
- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Layer: Lists](Layer-Lists)
- [Troubleshooting](Troubleshooting)
