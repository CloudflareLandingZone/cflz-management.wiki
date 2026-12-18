# Task: add a cache rule

| | |
|---|---|
| **Product** | Cloudflare Cache Rules |
| **File you edit** | `deployment/accounts/<account>/rules.tfvars` |
| **Layer** | `rules` (tier 3) |
| **Prerequisite** | The zone exists and is in `zones.tfvars` |

Add the rule to the zone's policy under `cache_rules`, then open a pull request.

```hcl
rule_policies = {
  primary = {
    zone_key = "primary"
    cache_rules = [
      {
        name       = "Cache everything for anonymous visitors"
        expression = "not http.cookie contains \"session_id\""
        cache      = true
        edge_ttl   = { mode = "override_origin", default = 3600 }
      },
      {
        name       = "Never cache the account area"
        expression = "starts_with(http.request.uri.path, \"/account/\")"
        cache      = false
      },
    ]
  }
}
```

Replace `session_id` with the name of your site's session cookie.

## Steps

1. Open `deployment/accounts/<account>/rules.tfvars`.
2. Find the policy whose `zone_key` is your zone. If there is none, add one. Only one
   policy per zone is allowed.
3. Add your rule to `cache_rules`. Broad rules go first, exceptions after.
4. Set at least one cache setting. See [The settings you will use most](#the-settings-you-will-use-most).
5. If the rule sets `cache = true`, guard it. See [Caching per-user pages](#caching-per-user-pages).
6. Open a pull request. For a live preview, run `Terraform Plan` on your branch and read its job summary.
7. Check the rule order in the plan before you approve the apply.

## The last matching rule wins

Every matching cache rule applies, and where two set the same thing, the later one
wins. So an exception must sit after the broad rule it overrides.

A "cache everything" rule at the bottom of the list re-enables caching on every path
above it. The layer's `cache_rule_order` output lists the rules in evaluation order.

## The settings you will use most

| Setting | What it does |
|---|---|
| `cache = true` | Makes the response cacheable, overriding Cloudflare's own checks. |
| `cache = false` | Bypasses the cache entirely for matching requests. |
| `cache` left out | Keeps Cloudflare's normal rules. Use it to change only TTLs or the cache key. |
| `edge_ttl` | How long Cloudflare keeps it. `mode` is `respect_origin`, `override_origin` or `bypass_by_default`. `override_origin` needs `default` in seconds. |
| `browser_ttl` | How long the browser keeps it. Same modes, plus `bypass`. |
| `cache_key` | What makes two requests the same cached object. |

To treat every query string variant as one object:

```hcl
cache_key = { custom_key = { query_string = { exclude = { all = true } } } }
```

Do not add a high-cardinality value to the cache key. It splits the cache into many
small pieces and can be worse than not caching.

## Caching per-user pages

`cache = true` overrides the checks that keep a response with a session cookie out
of the shared cache. One signed-in user's page could then be served to the next.

So the plan fails unless the rule does one of these:

- Its `expression` mentions `cookie` or `authorization`, for example
  `and not http.cookie contains "session_id"`.
- It sets `acknowledge_public_response = true`, to record that every visitor gets the
  same response.

The check looks for those words anywhere in the expression. It cannot tell whether
the cookie is the right one, so make sure it is.

Signed or single-use download URLs are also per user. Bypass them with `cache = false`
rather than caching them. Put the bypass after any broad caching rule, because the
last matching rule wins.

```hcl
{
  name       = "Bypass cache for tokenised downloads"
  expression = "http.request.uri.path contains \"/download\" and http.request.uri.query contains \"token=\""
  cache      = false
},
```

## What the plan will refuse

| Message | Fix |
|---|---|
| `These cache rules set cache = true without excluding authenticated traffic` | Gate the expression on the session cookie, or set `acknowledge_public_response = true`. |
| `These cache rules set no cache settings at all` | Add at least one setting, such as `cache` or `edge_ttl`. |
| `edge_ttl.mode = "override_origin" requires default` | Add `default`, the TTL in seconds. |
| `rules[*].edge_ttl.mode must be one of` | Use `respect_origin`, `override_origin` or `bypass_by_default`. |
| `Cache rules must be uniquely labelled` | Two rules share a `description`, or a `name` where there is no description. Rename one. |
| `Two rule_policies entries target the same zone_key` | Move the rule into the existing policy for that zone. |
| `zone_key does not match any entry in var.zones` | A typo, or a zone not in `zones.tfvars`. |

## Related

- [Layer: rules](Layer-Rules), for rule order across all rule types
- [Add a Single Redirect](Rules-Add-a-Single-Redirect)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
