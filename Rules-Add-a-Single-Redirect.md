# Task: add a Single Redirect

| | |
|---|---|
| **Product** | Cloudflare Single Redirects |
| **File you edit** | `deployment/accounts/<account>/rules.tfvars` |
| **Layer** | `rules` (tier 3) |
| **Prerequisite** | The zone exists and is in `zones.tfvars` |

Add the rule to the zone's policy under `redirect_rules`, then open a pull request.

```hcl
rule_policies = {
  primary = {
    zone_key = "primary"
    redirect_rules = [
      {
        name                  = "Old blog to new blog"
        expression            = "http.host eq \"blog.example.com\""
        target_url            = "https://www.example.com/blog/"
        status_code           = 301
        preserve_query_string = true
      },
      {
        name                  = "Add language to the docs home page"
        expression            = "http.host eq \"docs.example.com\" and http.request.uri.path eq \"/\""
        target_url_expression = "concat(\"https://docs.example.com/?\", http.request.uri.query, \"&lang=en\")"
      },
    ]
  }
}
```

## Use Bulk Redirects for long lists

A Single Redirect is for a target built from the request. A long list of fixed
"this URL to that URL" pairs belongs in Bulk Redirects instead. See
[Layer: bulk redirects](Layer-Bulk-Redirects).

The usual reason to need a Single Redirect: a Bulk Redirect sends either its own
query string or the request's, never both. A Single Redirect can join the two with
`concat()`.

## Steps

1. Open `deployment/accounts/<account>/rules.tfvars`.
2. Find the policy whose `zone_key` is your zone. If there is none, add one.
3. Add your rule to `redirect_rules`. Specific rules go first, broad rules after.
4. Set exactly one of `target_url` (a fixed URL) or `target_url_expression` (built
   per request).
5. Choose `status_code`. Leave it out for a 302.
6. Open a pull request. For a live preview, run `Terraform Plan` on your branch and read its job summary.
7. If the plan shows an import and rules being removed, read
   [Redirects made in the dashboard](#redirects-made-in-the-dashboard) before you
   approve.

## The first matching rule wins

A redirect ends evaluation. A broad rule above a specific one hides the specific one.

Single Redirects also run before the WAF and before Bulk Redirects. A matching request
is redirected without the WAF seeing it. It also wins over any Bulk Redirect for the
same URL.

## Choosing a status code

| Code | Use for |
|---|---|
| `302` (default) | Temporary. Safe while you test. |
| `301` | Permanent. Browsers cache it, so a mistake outlives its fix. Choose it on purpose. |
| `303`, `307`, `308` | Also accepted. |

The layer defaults to 302 rather than Cloudflare's own default of 301 for that reason.

## Keeping the query string

`preserve_query_string = true` carries the request's query string onto a fixed
`target_url`.

Leave it `false` when `target_url_expression` already places `http.request.uri.query`.
Otherwise the query string is added twice.

## Never take the host from the request

Do not build the target's scheme or host from the query string, a header or the path.
That is an open redirect: a link on your domain that sends visitors anywhere an
attacker chooses.

Keep the host a literal, or `http.host`. Put request data only into the path or the
query string.

## Redirects made in the dashboard

A zone may already have Single Redirects made by hand. The layer imports that ruleset
and replaces its rules with yours in the same apply.

1. In the plan, look for rules being removed.
2. Each one is a live redirect. Copy it into `redirect_rules`, or confirm it is not
   wanted.
3. `deployment/layers/rules/imports.tf` has the API call to list the current rules.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Each rules entry must set exactly one of target_url or target_url_expression` | Set one. Both is ambiguous, and neither redirects to nothing. |
| `rules[*].target_url must be an absolute http:// or https:// URL` | Write the full URL, such as `https://www.example.com/blog/`. |
| `rules[*].target_url_expression must not be empty` | Fill in the expression, or use `target_url`. |
| `rules[*].status_code must be one of: 301, 302, 303, 307, 308` | Pick one of those. |
| `Redirect rules must be uniquely labelled` | Two rules share a `description`, or a `name` where there is no description. Rename one. |
| `Two rule_policies entries target the same zone_key` | Move the rule into the existing policy for that zone. |
| `zone_key does not match any entry in var.zones` | A typo, or a zone not in `zones.tfvars`. |

## Related

- [Layer: rules](Layer-Rules)
- [Layer: bulk redirects](Layer-Bulk-Redirects)
- [Add a cache rule](Rules-Add-a-Cache-Rule)
- [Troubleshooting](Troubleshooting)
