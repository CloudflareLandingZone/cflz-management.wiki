# Task: add a WAF rule

| | |
|---|---|
| **Product** | Cloudflare WAF, rate limiting |
| **File you edit** | `deployment/accounts/<account>/waf.tfvars` |
| **Layer** | `waf` (tier 2) |
| **Prerequisite** | The zone exists and is resolvable through the Cloudflare API |

Most of the time you do not write a rule, you pick one by name from the platform
catalogue.

Edit `deployment/accounts/<account>/waf.tfvars`:

```hcl
waf_trusted_ip_ranges = ["203.0.113.0/24"]

waf_policies = {
  primary = {
    zone_key              = "primary"
    baseline_custom_rules = ["block_admin_from_untrusted", "block_known_exploit_paths"]
    baseline_rate_limits  = ["auth_brute_force"]
  }
}
```

## The catalogue

| Rule                         | What it does                                        | Needs                   |
| ------------------------------| -----------------------------------------------------| -------------------------|
| `block_admin_from_untrusted` | Blocks admin paths from outside your trusted ranges | `waf_trusted_ip_ranges` |
| `geoblock_countries`         | Blocks listed countries                             | `waf_blocked_countries` |
| `block_known_exploit_paths`  | Blocks probes for `.env`, `.git` and similar        | nothing                 |
| `challenge_undisclosed_bots` | Managed challenge for suspicious automation         | `waf_trusted_ip_ranges` |
| `log_trusted_admin_access`   | Logs admin access from trusted ranges               | `waf_trusted_ip_ranges` |
| `auth_brute_force`           | 20 requests a minute per IP on login paths          | nothing                 |
| `api_general`                | 600 requests a minute per IP under `/api/`          | nothing                 |
| `origin_error_shield`        | Backs off when the origin returns 5xx               | nothing                 |
| `observe_only`               | Logs rates without enforcing, for sizing a limit    | nothing                 |

If a rule needs a list and you leave that list empty, the plan fails. That is not
pedantry. `block_admin_from_untrusted` with no trusted ranges means "block admin
access from everywhere", including from you.

Baseline rules always evaluate before anything you add yourself, so your own rule
cannot let through something the baseline blocks.

## Bespoke rules

For genuinely bespoke logic, write the expression:

```hcl
custom_block_rules = [
  {
    name        = "Block legacy XML-RPC endpoint"
    expression  = "http.request.uri.path eq \"/xmlrpc.php\""
    action      = "block"
    description = "Unused here and heavily probed."
  },
]
```

`skip` is not an available action. It needs parameters this repository does not model
yet, so offering it would produce plans that fail on apply.

New to Cloudflare expressions? Build and test one in the dashboard under Security,
then Rules, and paste the expression here rather than writing it blind.

## One policy per zone

Cloudflare allows one entry-point ruleset per phase per zone, so two `waf_policies`
entries pointing at the same `zone_key` fail the plan. Merge them.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Unknown baseline rule name` | Misspelt catalogue entry. The error lists every valid name. |
| `A baseline WAF rule was selected without the input it depends on` | Fill in `waf_trusted_ip_ranges` or `waf_blocked_countries`. |
| `Two waf_policies entries target the same zone_key` | Merge the two policies. |
| `zone_key does not match any entry in var.zones` | A typo, or a policy for a zone you have not declared. Valid keys are listed in the error. |
| `custom_block_rules[*].action must be one of` | Probably `skip`, which is not supported. |
| `must leave mitigation_timeout unset or 0` | A log-only rate limit takes no timeout. Delete the line. |
| `failed to make http request` | The zone does not exist yet. See [Add a zone](Zones-Add-a-Zone#use-two-pull-requests-if-the-zone-also-needs-waf-a-load-balancer-or-an-r2-custom-domain). |

## Related

- [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic) — the
  other half of `waf.tfvars`
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
