# Task: override the SSL mode for one hostname

| | |
|---|---|
| **Product** | Cloudflare Configuration Rules |
| **File you edit** | `deployment/accounts/<account>/rules.tfvars` |
| **Layer** | `rules` (tier 3) |
| **Prerequisite** | The zone exists and is in `zones.tfvars`. The hostname is proxied. |

Use this when one proxied hostname returns a 526. Its origin cannot yet present a
certificate valid for its name, and the zone runs `strict`.

Lower that one hostname, not the whole zone. Then remove the rule once the origin's
certificate is fixed.

```hcl
rule_policies = {
  primary = {
    zone_key = "primary"
    config_rules = [
      {
        name       = "Temporary SSL full - app.example.com"
        expression = "http.host eq \"app.example.com\""
        ssl        = "full"
      },
    ]
  }
}
```

## Steps

1. Open `deployment/accounts/<account>/rules.tfvars`.
2. Find the policy whose `zone_key` is your zone. If there is none, add one holding
   only `config_rules`.
3. Add the rule. Match one hostname with `http.host eq "<hostname>"`.
4. Set `ssl = "full"`. Avoid `flexible` and `off` unless there is no other way.
5. Put a reason and the word "Temporary" in the `name`, so it is easy to find later.
6. Open a pull request. For a live preview, run `Terraform Plan` on your branch and read its job summary.
7. If the plan shows an import and rules being removed, read
   [Overrides made in the dashboard](#overrides-made-in-the-dashboard) first.
8. Once the origin has a valid certificate, delete the rule in a new pull request.

## Which mode to choose

The visitor sees the same padlock in every mode below. Only the connection from
Cloudflare to the origin changes.

| `ssl` | Connection to the origin | Plan |
|---|---|---|
| `strict` | Encrypted, certificate checked | Passes |
| `full` | Encrypted, any certificate accepted: self-signed, expired or for another name | Passes |
| `flexible` | Plain HTTP on port 80. An origin that redirects HTTP to HTTPS loops. | Fails unless acknowledged |
| `off` | Plain HTTP, and no HTTPS for the visitor either | Fails unless acknowledged |

If the origin serves HTTPS with any certificate at all, use `full`.

To use `flexible` or `off`, add `acknowledge_unencrypted_origin = true` to the rule.
That records that this traffic crosses the network unencrypted. Say why in the pull
request.

## Overrides made in the dashboard

An urgent override is often made by hand in the dashboard first. The layer imports
that ruleset and replaces its rules with yours in the same apply.

1. In the plan, look for rules being removed.
2. Each one is a live override. Copy it into `config_rules`, or confirm it is not
   wanted.
3. `deployment/layers/rules/imports.tf` has the API call to list the current rules.

## Good to know

- Only proxied traffic is affected. A DNS-only record never reaches Cloudflare's edge.
- Every matching rule applies and the last one wins. Put exceptions after broad rules.
- The zone-wide SSL mode is `ssl_mode` in `zone_config.tfvars`, owned by the `zones`
  layer. See [Layer: zones](Layer-Zones).
- A zone may hold 10 configuration rules on Free, 25 on Pro, 50 on Business and 300
  on Enterprise. Going over fails the whole ruleset.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These configuration rules take encryption off the connection to the origin` | Use `ssl = "full"`, or set `acknowledge_unencrypted_origin = true`. |
| `rules[*].ssl must be one of: off, flexible, full, strict` | Fix the value. |
| `Each rules entry must set at least one setting` | Add `ssl`. It is the only setting today. |
| `Configuration rules must be uniquely labelled` | Two rules share a `description`, or a `name` where there is no description. Rename one. |
| `These rule_policies entries configure no rules in any phase` | A policy left empty after you removed the last rule. Remove the policy too. |
| `Two rule_policies entries target the same zone_key` | Move the rule into the existing policy for that zone. |

## Related

- [Layer: rules](Layer-Rules)
- [Layer: zones](Layer-Zones), for the zone-wide SSL mode
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record), for whether a record is proxied
- [Troubleshooting](Troubleshooting)
