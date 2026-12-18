# Task: add a few redirects

| | |
|---|---|
| **Product** | Cloudflare Bulk Redirects |
| **File you edit** | `deployment/accounts/<account>/bulk_redirects.tfvars` |
| **Layer** | `bulk_redirects` (same apply tier as `zones`) |
| **Prerequisite** | Each source hostname sits in a zone in `zones.tfvars`, with a proxied DNS record |

Use this for a small set of fixed redirects that somebody should review in a pull
request: vanity URLs, a campaign link, a moved page. For more than 500 rows, see
[Set up a large redirect list](Bulk-Redirects-Set-Up-a-Large-Redirect-List).

```hcl
bulk_redirect_lists = {
  vanity_urls = {
    name         = "redirects_vanity_urls"
    description  = "Vanity redirects for example.com, reviewed in pull requests."
    manage_items = true

    items = [
      {
        source_url = "example.com/docs"
        target_url = "https://example.com/documentation"
        comment    = "Legacy documentation path"
      },
      {
        source_url           = "www.example.com/promo"
        target_url           = "https://www.example.com/promotions"
        subpath_matching     = true
        preserve_path_suffix = true
        comment              = "www.example.com/promo/spring goes to /promotions/spring"
      },
    ]
  }
}

bulk_redirect_rules = [
  {
    list_key        = "vanity_urls"
    description     = "Vanity URLs for example.com"
    scope_zone_keys = ["primary"]
  },
]
```

Rows that set no `status_code` get 302, and carry the query string by default.

## Steps

1. Open `deployment/accounts/<account>/bulk_redirects.tfvars`. If it does not exist, create it.
2. Add a list under `bulk_redirect_lists`, or add rows to an existing list that already has `manage_items = true`.
3. Give a new list a `name` of lowercase letters, digits and underscores only. No hyphens.
4. Set `manage_items = true`. Without it the plan refuses the rows.
5. Write each `source_url` as hostname and path, with no `https://` and no `?query`.
6. Write each `target_url` as a full URL, starting `https://`.
7. For a new list, add a rule to `bulk_redirect_rules` with its `list_key`. A list with no rule fails the plan.
8. Optional: add `scope_zone_keys` with the zone key from `zones.tfvars`. It stops a wrong row redirecting another zone's traffic.
9. Open a pull request. For a live preview, run `Terraform Plan` on your branch and read its job summary. Expect one list change and, for a new list, a ruleset change.
10. Merge, run `Terraform Apply`, and approve it.
11. Test the old URL in a browser. Use a private window if you changed a 301.

## Pick a status code

| Code | Use it when |
|---|---|
| `302` (default) | The redirect is new or might change. Browsers do not keep it |
| `301` | The move is final. Browsers cache it hard, so a wrong 301 is slow to undo |
| `307`, `308` | As 302 and 301, but the browser keeps the request method, such as a form `POST` |

303 is not supported.

## Row options

| Attribute | Effect |
|---|---|
| `status_code` | 301, 302, 307 or 308. Defaults to 302 |
| `preserve_query_string` | Carries `?utm_source=...` to the target. Defaults to `true`. Any query already on the target is dropped when this is on |
| `include_subdomains` | `example.com/a` also matches `shop.example.com/a` |
| `subpath_matching` | `example.com/dir` also matches `example.com/dir/page` |
| `preserve_path_suffix` | With `subpath_matching`, carries the unmatched tail onto the target |
| `comment` | A note stored with the row |

A row matches its exact source unless `include_subdomains` or `subpath_matching`
widens it. For a pattern or a target built from the request, use a Single Redirect
in the [Rules layer](Layer-Rules) instead.

## Rule order matters

`bulk_redirect_rules` is evaluated top to bottom. Cloudflare stops at the first rule
that redirects.

If two lists could match the same URL, put the one that should win first. Single
Redirects in `rules.tfvars` run before every Bulk Redirect, so one of those wins
over a row here for the same URL.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These lists supply rows but do not set manage_items` | Add `manage_items = true` to the list |
| `These lists have no rule referencing them` | Add a `bulk_redirect_rules` entry for the list |
| `These hostnames sit in no zone in var.zones` | The source hostname is not in a zone in `zones.tfvars`. Fix the hostname or add the zone |
| `A rule references a list this layer does not declare` | The rule's `list_key` does not match a key in `bulk_redirect_lists` |
| `Two rows share a source URL` | Two rows with the same source, ignoring case. Remove one |
| `These lists declare more rows than Terraform should own` | Over 500 rows. Move to [a large redirect list](Bulk-Redirects-Set-Up-a-Large-Redirect-List) |
| `name must be 1-50 characters of lowercase letters, numbers and underscores only` | Replace hyphens and capitals in `name` |
| `A source_url includes a scheme` | Remove `https://` from `source_url` |
| `A source_url contains a query string` | Remove the `?...` part |
| `A source_url is a bare path` | Add the hostname: `www.example.com/old`, not `/old` |
| `A target_url has no scheme` | Write the full URL, starting `https://` |
| `An item sets preserve_path_suffix without subpath_matching` | Add `subpath_matching = true` |

## Related

- [Bulk Redirects layer overview](Layer-Bulk-Redirects)
- [Set up a large redirect list](Bulk-Redirects-Set-Up-a-Large-Redirect-List)
- [Rules layer](Layer-Rules), for Single Redirects
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Troubleshooting](Troubleshooting)
