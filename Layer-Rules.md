# Layer: rules

| | |
|---|---|
| **Product** | Cloudflare Rules: cache, transform, origin, Single Redirect and configuration rules |
| **File you edit** | `deployment/accounts/<account>/rules.tfvars` |
| **Layer folder** | `deployment/layers/rules/` |
| **Tier/order** | Tier 3 of 3. Plans only after `zones` has applied |
| **Depends on** | `zones`. Each zone is looked up by name in the account, so it must already exist |
| **Module(s)** | [`lz-cache-rules`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-cache-rules), [`lz-transform-rules`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-transform-rules), [`lz-origin-rules`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-origin-rules), [`lz-redirect-rules`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-redirect-rules), [`lz-config-rules`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-config-rules), each pinned to `1.0.0` |
| **Apply environment** | `<account>-rules-apply`. One Edit permission per rule type, plus `Zone:Read` |

This layer shapes traffic rather than blocking it. You write one policy per zone,
and each policy holds up to five lists of rules, one per rule type.

The layer also reads `account.tfvars` and `zones.tfvars`. A zone is referred to by
its key in `zones.tfvars`, such as `primary`.

## What this layer manages

- Cache rules: what Cloudflare stores, for how long, and how it builds the cache key.
- Transform rules: request headers set, added or removed on the way to the origin.
- Origin rules: which server, port, Host header or SNI a request is sent to.
- Single Redirects: redirects whose target is built from the request.
- Configuration rules: one hostname's SSL mode, overriding the zone's.

Each rule type is one ruleset per zone. A zone with no rules of a type gets no
ruleset for it.

## What it does not manage

| Thing | Where it lives |
|---|---|
| WAF custom rules and rate limits | `waf` layer. See [Layer: WAF](Layer-WAF). |
| Large sets of fixed "this URL to that URL" redirects | `bulk_redirects` layer. See [Layer: bulk redirects](Layer-Bulk-Redirects). |
| The zone-wide SSL mode and other zone settings | `zones` layer, `zone_config.tfvars`. See [Layer: zones](Layer-Zones). A configuration rule here only overrides it per request. |
| The zones themselves | `zones` layer. See [Add a zone](Zones-Add-a-Zone). |

Cloudflare allows one ruleset per rule type per zone. Each type is owned by exactly
one layer, so do not add these rule types anywhere else.

## Inputs at a glance

You set one input, `rule_policies`. It is a map keyed by a logical name, one entry
per zone.

| Attribute | What it is for |
|---|---|
| `zone_key` | The zone this policy applies to. A key from `zones.tfvars`. |
| `cache_rules` | What Cloudflare caches, the cache key, edge and browser TTLs. |
| `transform_rules` | Request headers sent to the origin. Not response headers. |
| `origin_rules` | Send matching requests to another host, port, Host header or SNI. |
| `redirect_rules` | Single Redirects. Fixed or built from the request. |
| `config_rules` | Per-hostname SSL mode. `ssl` is the only setting today. |
| `cache_ruleset_name` and the other `*_ruleset_name` inputs | Optional display names in the dashboard. Default is the rule type and the domain, such as `Cache rules - example.com`. |

Every rule, of any type, has the same four common fields:

| Field | What it is for |
|---|---|
| `name` | A label. Used as the description if you give none. |
| `expression` | A Cloudflare rules expression that selects the requests. |
| `description` | Optional. Must be unique within the rule type for the zone. |
| `enabled` | Defaults to `true`. Set `false` to deploy the rule switched off. |

The full reference is in `deployment/layers/rules/variables.tf`, and field by field
in each module's `variables.tf`.

## Rule order differs by type

This catches people out more than anything else on this layer.

| Rule type | Which rule wins | So put |
|---|---|---|
| Cache | Every match applies, the last one wins | Broad rules first, exceptions after |
| Configuration | Every match applies, the last one wins | Broad rules first, exceptions after |
| Origin | The first match wins | Specific rules first, broad rules after |
| Single Redirect | The first match wins | Specific rules first, broad rules after |

Get this backwards and the file reads correctly but behaves the other way round.

## Things that catch people out

**One policy per zone.** Two policies with the same `zone_key` fail the plan. Put
all rule types for a zone in one policy.

**A policy with no rules fails the plan.** It would look like coverage that does not
exist. Give it rules or remove it.

**Removing the last rule of a type deletes that ruleset.** The plan shows the ruleset
being destroyed. That is expected.

**Single Redirects run before the WAF and before Bulk Redirects.** A matching request
is redirected without the WAF seeing it. A Single Redirect also wins over a Bulk
Redirect for the same URL.

**Transform rules run after the security checks.** A WAF rule cannot match on a
header set here, and a header set here cannot be used to dodge one.

**Never put a secret in a transform rule.** The value is stored in plain text in state
and printed in every plan and pull request comment.

**Origin port and SNI overrides need Enterprise.** If the zone is not entitled,
Cloudflare rejects the whole origin ruleset for that zone, not just that rule.

**Configuration rules have a per-plan limit.** 10 on Free, 25 on Pro, 50 on Business,
300 on Enterprise. Going over fails the whole ruleset.

## Rules made in the dashboard first

The layer adopts an existing Single Redirect or configuration ruleset on its own.
It imports it, then replaces its rules with yours in the same apply.

1. Read the plan for the import and any rules being removed.
2. A removed rule is a live redirect or override somebody made by hand. Copy it into
   `rules.tfvars`, or confirm it is not wanted.
3. `deployment/layers/rules/imports.tf` has the API call to list what is there now.

Cache, transform and origin rulesets are not adopted this way. If the zone already
has any of these made in the dashboard, ask a repository admin before the first
apply.

## Two short examples

Strip a header a client could forge:

```hcl
transform_rules = [
  {
    name       = "Remove client-supplied Forwarded header"
    expression = "true"
    headers = {
      "Forwarded" = { operation = "remove" }
    }
  },
]
```

Send one path to another origin you control:

```hcl
origin_rules = [
  {
    name        = "Send /api to the API origin"
    expression  = "starts_with(http.request.uri.path, \"/api/\")"
    host_header = "api.example.com"
    origin      = { host = "api.example.com" }
  },
]
```

`operation` is `set`, `add` or `remove`. `set` and `add` need exactly one of `value`
or `expression`. An origin rule needs at least one of `host_header`, `origin` or
`sni`.

## Guardrails

### Layer checks

| Message | Fix |
|---|---|
| `rule_policies keys must be lowercase alphanumeric with underscores` | Use a key like `primary` or `shop_site`. |
| `Two rule_policies entries target the same zone_key` | Merge the two into one policy. |
| `zone_key does not match any entry in var.zones` | A typo, or a zone not in `zones.tfvars`. The error lists valid keys. |
| `These rule_policies entries configure no rules in any phase` | Add rules to the policy, or remove it. |
| `These cache rules set cache = true without excluding authenticated traffic` | Add `and not http.cookie contains "<session cookie>"` to the expression, or set `acknowledge_public_response = true`. See [Add a cache rule](Rules-Add-a-Cache-Rule). |
| `These configuration rules take encryption off the connection to the origin` | Use `ssl = "full"`, or set `acknowledge_unencrypted_origin = true`. See [Override the SSL mode for one hostname](Rules-Override-the-SSL-Mode-for-One-Hostname). |
| `cloudflare_account_id must be a 32-character hexadecimal Cloudflare account identifier` | Fix the ID in `account.tfvars`. |

### Module checks, all rule types

| Message | Fix |
|---|---|
| `Each rules entry must set a non-empty name and expression` | Fill in both. |
| `... rules must be uniquely labelled` | Two rules of one type share a `description`, or a `name` where there is no description. Rename one. |

### Module checks, by rule type

| Message | Fix |
|---|---|
| `These cache rules set no cache settings at all` | Set at least one cache setting, such as `cache`, `edge_ttl` or `cache_key`. |
| `edge_ttl.mode must be one of` / `browser_ttl.mode must be one of` | Use a listed mode. `browser_ttl` also accepts `bypass`. |
| `mode = "override_origin" requires default` | Add `default`, the TTL in seconds. |
| `Each rules entry must modify at least one header` | A transform rule needs at least one entry in `headers`. |
| `headers[*].operation must be one of: set, add, remove` | Fix the operation. |
| `A set or add header must supply exactly one of value or expression` | Give one, not both and not neither. |
| `A remove header must not supply value or expression` | Delete the value, or change the operation to `set`. |
| `Header names must contain only letters, digits and hyphens` | The map key is the header name. Fix it. |
| `Each rules entry must set at least one of host_header, origin or sni` | An origin rule must change something. |
| `origin must set host, port or both` | Fill in `origin.host` or `origin.port`, or remove `origin`. |
| `origin.port must be between 1 and 65535` | Fix the port. |
| `These origin rules override sni without overriding origin` | Set `origin.host`, or drop `sni`. |
| `Each rules entry must set exactly one of target_url or target_url_expression` | See [Add a Single Redirect](Rules-Add-a-Single-Redirect). |
| `target_url must be an absolute http:// or https:// URL` | Write the full URL, including `https://`. |
| `status_code must be one of: 301, 302, 303, 307, 308` | Pick one of those. |
| `Each rules entry must set at least one setting` | A configuration rule needs `ssl`. |
| `ssl must be one of: off, flexible, full, strict` | Fix the value. |

### At apply time

| Symptom | Fix |
|---|---|
| `403 request is not authorized` on one rule type only | The `<account>-rules-apply` token lacks that rule type's Edit permission. A repository admin adds it. The list is in `deployment/layers/rules/providers.tf`. |
| `20217: ... exceeded maximum number of zone rulesets for phase ...` | The zone already has a ruleset of that type made outside Terraform. See [Rules made in the dashboard first](#rules-made-in-the-dashboard-first). |
| The zone lookup fails at plan | The zone does not exist yet. See [Add a zone](Zones-Add-a-Zone#one-pull-request-is-enough). |

## The apply token

The bootstrap script does not create the `<account>-rules-apply` token. A repository
admin makes it by hand, with one Edit permission per rule type.

A token made before a rule type was first used looks healthy until that type is
used. Then only that type fails with a 403.

## Related

- [Add a cache rule](Rules-Add-a-Cache-Rule)
- [Add a Single Redirect](Rules-Add-a-Single-Redirect)
- [Override the SSL mode for one hostname](Rules-Override-the-SSL-Mode-for-One-Hostname)
- [Layer: bulk redirects](Layer-Bulk-Redirects)
- [Layer: WAF](Layer-WAF)
- [Layer: zones](Layer-Zones)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
