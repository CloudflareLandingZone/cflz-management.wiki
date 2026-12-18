# Task: turn on managed rules

| | |
|---|---|
| **Product** | Cloudflare WAF managed rules: Cloudflare Managed Ruleset, OWASP Core Ruleset |
| **File you edit** | `deployment/accounts/<account>/waf.tfvars` |
| **Layer** | [`waf`](Layer-WAF) (tier 3) |
| **Prerequisite** | The zone's `zone_tier` in `zones.tfvars` is at least `managed_rules_min_tier`, which is `enterprise` in the platform defaults |

Managed rules are rulesets Cloudflare writes and keeps current. You choose which
ones run and how strict they are. You do not write the rules.

Edit `deployment/accounts/<account>/waf.tfvars`:

```hcl
# First rollout: record matches, block nothing
waf_managed_rules_action = "log"
waf_owasp_action         = "log"

waf_policies = {
  primary = {
    zone_key                  = "primary"
    baseline_managed_rulesets = ["cloudflare_managed", "owasp_core"]
  }
}
```

## Steps

1. Check the zone's tier. See [Tier requirement](#tier-requirement).
2. Add `baseline_managed_rulesets` to the zone's `waf_policies` entry.
3. On a zone with live traffic, set `waf_managed_rules_action` and
   `waf_owasp_action` to `"log"` first. A managed ruleset turned straight on will
   block some legitimate requests.
4. Open a pull request. CI does not plan the `waf` layer. To see the plan before
   merging, [run the plan by hand](Pipeline-Run-a-Workflow-Manually) on your branch
   with layer `waf`.
5. Merge, run the apply, read the `waf` plan and approve it.
6. Watch Security Events for the zone. For a route that should be allowed, add an
   [exception](#exceptions).
7. Once the log is clean, remove the two `"log"` lines and apply again to enforce.

Both `"log"` settings are account wide. They apply to every policy in the account.

## The catalogue

| Name | Ruleset | Tuned by |
|---|---|---|
| `cloudflare_managed` | Cloudflare Managed Ruleset | `waf_managed_rules_action` |
| `owasp_core` | Cloudflare OWASP Core Ruleset | `waf_owasp_paranoia_level`, `waf_owasp_score_threshold`, `waf_owasp_action` |

Both run against all of the zone's traffic, on the latest ruleset version.

### OWASP tuning

| Setting | Default | Meaning |
|---|---|---|
| `waf_owasp_paranoia_level` | `1` | Levels above this are switched off. 1 is the only level safe for general traffic. |
| `waf_owasp_score_threshold` | `40` | Cloudflare's scale: 60 low, 40 medium, 25 high. A lower number acts on more traffic. |
| `waf_owasp_action` | `null` | Action when the score is crossed. `null` keeps Cloudflare's default. |

Raise the paranoia level only with the threshold, and only after running it in
log mode.

## Tier requirement

The plan fails if the zone's tier is below `managed_rules_min_tier`.

- The platform default in `deployment/layers/waf/defaults.auto.tfvars` is
  `enterprise`.
- The variable's own description, and its error message, say Cloudflare's floor is
  `pro`.

So a `pro` or `business` zone fails the plan as things stand. If the account's
zones really are entitled, `managed_rules_min_tier` can be lowered. Agree that
with the platform owners first, because the gate exists to catch an apply that
Cloudflare would reject.

Paid zones already have a managed rules entry point. The layer imports it
automatically (`imports.tf`), so you do not need to remove it first.

Free zones are not in scope. Cloudflare already applies its Free Managed Ruleset
to them.

## Exceptions

An exception switches off specific managed rules for narrowly scoped traffic. The
rest of the managed rules keep running.

### The `html_submission` exception

For routes that accept HTML in the body by design, such as a template editor.

```hcl
waf_html_submission_paths = [
  "/templates/new",
  "/templates/[0-9]+",
]

waf_policies = {
  primary = {
    zone_key                  = "primary"
    baseline_managed_rulesets = ["cloudflare_managed", "owasp_core"]

    baseline_managed_exceptions = {
      html_submission = { hostnames = ["app.example.com"] }
    }
  }
}
```

- **Paths** are regular expressions, anchored at both ends. `/templates/[0-9]+`
  matches `/templates/12` and nothing longer. No quotes or backslashes.
- **Methods** come from `waf_html_submission_methods`, `["POST"]` by default.
  `PUT` and `PATCH` are also allowed.
- **Hostnames** are required, lowercase and fully qualified. No wildcards. Only
  name hosts behind Cloudflare Access.
- **What it skips:** the OWASP verdict, plus any Cloudflare Managed rule IDs in
  `waf_html_submission_skip_rule_ids`. That list starts empty. Add a rule ID from
  Security Events when it blocks a legitimate submission.
- It uses the `matches` operator, which Cloudflare offers on Business and above.
- It is always logged, so every use shows in Security Events.

### Your own exceptions

Use `managed_exceptions` for anything else:

```hcl
managed_exceptions = [
  {
    name       = "CMS upload skips one managed rule"
    expression = "http.host eq \"cms.example.com\" and http.request.uri.path eq \"/upload\" and http.request.method eq \"POST\""
    logging    = true
    skip = {
      rules = {
        "efb7b8c949ac4650a09736fc376e9aee" = ["00000000000000000000000000000001"]
      }
    }
  },
]
```

`skip` takes exactly one of:

| Field | Effect |
|---|---|
| `rules` | Ruleset ID to rule IDs. The narrowest option. Prefer this. |
| `rulesets` | Whole rulesets, by ID. |
| `ruleset = "current"` | Every managed ruleset after the exception. |

Every ruleset an exception names must also run on that policy. Take rule IDs from
Security Events.

## Other managed rulesets

For a ruleset the catalogue does not carry, such as an application-specific one,
add it by ID:

```hcl
managed_rulesets = [
  {
    id          = "0123456789abcdef0123456789abcdef"
    description = "Application-specific ruleset"
  },
]
```

These run after the baseline ones. Anything every zone should run belongs in the
catalogue instead, which is a change to the layer, not to `waf.tfvars`.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Managed rulesets are configured on a zone below managed_rules_min_tier` | Set the zone's real `zone_tier`, drop the managed rulesets, or see [Tier requirement](#tier-requirement). |
| `Unknown baseline rule name in ...` | Misspelt `cloudflare_managed`, `owasp_core` or `html_submission`. |
| `A baseline WAF rule was selected without the input it depends on` | `html_submission` needs `waf_html_submission_paths` and `waf_html_submission_methods`. |
| `A baseline managed exception has nothing to skip` | The policy runs none of the rulesets the exception targets. Add the managed ruleset, or drop the exception. |
| `baseline_managed_exceptions[*].hostnames must list at least one hostname` | Add lowercase full hostnames, like `app.example.com`. |
| `waf_html_submission_paths entries must not contain double quotes or backslashes` | Use character classes such as `[0-9]` instead of escapes. |
| `Each managed_exceptions entry must set exactly one of skip.ruleset, skip.rulesets or skip.rules` | Split it into two exceptions. |
| `A managed_exceptions entry names a ruleset that is not in managed_rulesets` | Add that ruleset to the policy, or fix the ID. |
| `managed_rulesets names the same ruleset ID twice` | Merge the two entries. |
| `Managed ruleset override actions must be one of` | `skip` is not an override. Use an exception. |
| `waf_owasp_paranoia_level must be 1, 2, 3 or 4` | Use one of those. |
| `waf_owasp_score_threshold must be between 1 and 100` | Use 60, 40 or 25 unless you have a reason not to. |

## Related

- [Layer: WAF](Layer-WAF)
- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [Add a rate limit](WAF-Add-a-Rate-Limit)
- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Troubleshooting](Troubleshooting)
