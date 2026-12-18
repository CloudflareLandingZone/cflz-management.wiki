# Task: add a rate limit

| | |
|---|---|
| **Product** | Cloudflare WAF rate limiting rules |
| **File you edit** | `deployment/accounts/<account>/waf.tfvars` |
| **Layer** | [`waf`](Layer-WAF) (tier 3) |
| **Prerequisite** | The zone is in `zones.tfvars` and already exists at Cloudflare |

Pick a baseline rate limit by name, or write your own. Both go in the zone's
`waf_policies` entry.

Edit `deployment/accounts/<account>/waf.tfvars`:

```hcl
waf_policies = {
  primary = {
    zone_key             = "primary"
    baseline_rate_limits = ["auth_brute_force"]

    rate_limiting_rules = [
      {
        name              = "Search endpoint ceiling"
        expression        = "starts_with(http.request.uri.path, \"/search\")"
        period            = 60
        requests          = 120
        mitigation_action = "managed_challenge"
      },
    ]
  }
}
```

## Steps

1. Find the zone's `waf_policies` entry. Add one if the zone has none.
2. New zone, or no traffic history? Start with `observe_only` or a `log` rule.
   This tells you real request rates before you enforce a limit.
3. Pick from [the catalogue](#the-catalogue), or add a rule to
   `rate_limiting_rules`.
4. Check the zone's plan allows the period, rule count and features you use. See
   [Plan limits](#plan-limits).
5. Open a pull request. CI does not plan the `waf` layer. To see the plan before
   merging, [run the plan by hand](Pipeline-Run-a-Workflow-Manually) on your branch
   with layer `waf`.
6. Merge, run the apply, read the `waf` plan and approve it.

## The catalogue

All four count over 60 seconds, per client IP per Cloudflare data centre.

| Rule | Counts | Limit | Action, then for how long |
|---|---|---|---|
| `auth_brute_force` | Paths containing `/login` or `/auth` | 20 a minute | `block` for 600 seconds |
| `api_general` | Paths starting `/api/` | 600 a minute | `managed_challenge` for 60 seconds |
| `origin_error_shield` | Only origin responses of 500 or above, `/healthz` excluded | 50 a minute | `block` for 60 seconds |
| `observe_only` | Everything except `/healthz` | 1000 a minute | `log` only |

`origin_error_shield` stops a failing origin being hammered while it recovers.
`observe_only` is for sizing a limit before you enforce one.

## Writing your own

| Field | Required | Notes |
|---|---|---|
| `name` | Yes | Unique within the zone's rate limits. Shown in the dashboard. |
| `expression` | Yes | Which requests count. |
| `period` | Yes | Seconds: `10`, `60`, `120`, `300`, `600` or `3600`. |
| `requests` | Yes | How many requests are allowed per `period`. Above 0. |
| `mitigation_action` | No | `block` (default), `challenge`, `managed_challenge`, `js_challenge` or `log`. |
| `mitigation_timeout` | No | Seconds the action lasts, 0 to 86400. Defaults to `period`. Leave unset for `log`. |
| `characteristics` | No | What to count per. Defaults to `["ip.src"]`. |
| `counting_expression` | No | Count a narrower set than `expression` matches, such as `http.response.code ge 500`. |
| `requests_to_origin` | No | Count only requests that reach the origin. Defaults to `false`. |
| `enabled` | No | `false` deploys the rule switched off. |

The layer adds `cf.colo.id` to every rule's `characteristics` for you. Cloudflare
counts zone rate limits per data centre and rejects a rule without it.

Baseline rate limits run first, then yours, in list order.

## Plan limits

The plan does not check your zone's plan allowances for rate limiting. A rule your
plan does not allow fails at apply, not at plan.

`docs/waf-baseline-hld-summary.md` records these limits from Cloudflare's docs:

| Plan | Allows |
|---|---|
| Free | 1 rule, 10 second period only |
| Pro | 2 rules, periods up to 1 minute |
| Business and above | `counting_expression`, so `origin_error_shield` |

Every baseline rate limit uses a 60 second period, so none suits a Free zone.
Check
[Cloudflare's rate limiting availability](https://developers.cloudflare.com/waf/rate-limiting-rules/)
for the current numbers before relying on this table.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Unknown baseline rule name in ...` | Misspelt catalogue name. The message lists every valid rate limit. |
| `rate_limiting_rules[*].period must be one of: 10, 60, 120, 300, 600, 3600 (seconds)` | Pick one of those periods. |
| `rate_limiting_rules[*].mitigation_action must be one of` | Use one of the listed actions. |
| `rate_limiting_rules[*].requests must be greater than 0` | Set a positive limit. |
| ``Each rate_limiting_rules entry must set a non-empty `name` and `expression` `` | Fill in both. |
| `rate_limiting_rules[*].characteristics must contain at least one grouping key` | Leave `characteristics` out, or list at least `"ip.src"`. |
| `rate_limiting_rules[*].mitigation_timeout must be between 0 and 86400 seconds` | Use a timeout in that range. |
| `rate_limiting_rules with mitigation_action = "log" must leave mitigation_timeout unset or 0` | A log-only rule takes no timeout. Delete the line. |
| `rate_limiting_rules must have unique names` | Rename one. Names clash across baseline and your own rules too. |

## Related

- [Layer: WAF](Layer-WAF)
- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [Turn on managed rules](WAF-Turn-On-Managed-Rules)
- [Troubleshooting](Troubleshooting)
