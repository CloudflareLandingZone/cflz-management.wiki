# Layer: Bulk Redirects

| | |
|---|---|
| **Product** | Cloudflare Bulk Redirects |
| **File you edit** | `deployment/accounts/<account>/bulk_redirects.tfvars` |
| **Layer folder** | `deployment/layers/bulk_redirects` |
| **Tier/order** | Applies in the same tier as `zones` (tier 2 of 3 in `.github/workflows/README.md`). Plans offline in CI, with no credentials |
| **Depends on** | `account.tfvars` and `zones.tfvars`. No zone has to exist in Cloudflare for the plan to run |
| **Module(s)** | `lz-bulk-redirect-list` (one per list), `lz-bulk-redirect-ruleset` (one per account) |

Bulk Redirects are a lookup table of fixed source URL to target URL pairs. They are
account-wide: each row carries its own hostname, so one list can serve any zone in
the account.

## Bulk Redirects or a single redirect rule

Pick the product before you pick the file.

| | Bulk Redirects (this layer) | Single Redirects ([Rules layer](Layer-Rules)) |
|---|---|---|
| File | `bulk_redirects.tfvars` | `rules.tfvars`, `redirect_rules` in a zone's policy |
| Scope | Account. Rows name their own hostname | One zone per policy |
| Matching | Exact URL, optionally widened to subdomains or subpaths | A rules language `expression` |
| Target | A fixed, full URL | A fixed URL or a `target_url_expression` built from the request |
| Size | A dozen rows to hundreds of thousands | A handful of rules per zone |
| Runs | After Single Redirects | First. A Single Redirect wins over a Bulk Redirect for the same URL |

Use Bulk Redirects for "old URL goes to new URL", one row per page. Use a Single
Redirect when the target has to be built from the request, or the match needs a
pattern: see [Add a single redirect](Rules-Add-a-Single-Redirect).

## What this layer manages

- Bulk Redirect Lists, one per `bulk_redirect_lists` entry.
- The rows in a list, but only where that list sets `manage_items = true`.
- The account's single `http_request_redirect` entry-point ruleset: one rule per list, which switches the list on.

## What it does not manage

| Thing | Where it lives |
|---|---|
| Rows in a list with `manage_items = false` | Loaded outside Terraform through the Lists API. See [Set up a large redirect list](Bulk-Redirects-Set-Up-a-Large-Redirect-List) |
| Single Redirects, with expressions or dynamic targets | [Rules layer](Layer-Rules) |
| IP, hostname and ASN lists used by WAF rules | [Lists layer](Layer-Lists) |
| The DNS record that sends a hostname through Cloudflare | `dns.tfvars`, see [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record) |

A redirect only fires for a request that reaches Cloudflare. Check the source
hostname has a proxied record (`proxied = true`) in `dns.tfvars`.

## Two ways to hold the rows

| `manage_items` | Who owns the rows | Use it for |
|---|---|---|
| `false` (default) | Whoever loads the list through the Lists API. Terraform creates an empty list | Anything big: a site migration, a redirect table exported from a spreadsheet |
| `true` | Terraform, from `items` in the pull request | A few vanity URLs or campaign links that somebody should review |

With `manage_items = true`, Cloudflare replaces the whole list on every apply. Any
row loaded another way is deleted on the next apply.

Switching a list from `true` to `false` deletes nothing. Terraform stops managing
the rows and leaves them in place.

## Inputs at a glance

Set in `deployment/accounts/<account>/bulk_redirects.tfvars`:

| Input | What it is for |
|---|---|
| `bulk_redirect_lists` | Map of lists. The key is the Terraform address; `name` is the list in Cloudflare (lowercase, digits, underscores, up to 50 characters, no hyphens) |
| `bulk_redirect_rules` | Ordered list of rules, one per list. Order is evaluation order: the first rule that redirects wins |

Shared with other layers:

| Input | File | What it is for |
|---|---|---|
| `cloudflare_account_id` | `account.tfvars` | The account the lists and ruleset belong to |
| `zones` | `zones.tfvars` | Used only to check every hostname sits in a zone you own, and to turn `scope_zone_keys` into domain names |

Platform defaults, in `deployment/layers/bulk_redirects/defaults.auto.tfvars`. An
account can override one by setting it in its own `bulk_redirects.tfvars`.

| Input | Value | What it does |
|---|---|---|
| `default_manage_items` | `false` | Lists hold no Terraform-owned rows unless they say so |
| `default_max_managed_items` | `500` | Most rows Terraform will own in one list. A list can set `max_managed_items` |
| `default_status_code` | `302` | Status code for a row that sets none |
| `default_preserve_query_string` | `true` | Carries the incoming query string to the target. Cloudflare's own default is `false` |
| `ruleset_name` | `"Bulk Redirects"` | Dashboard label for the ruleset. Cosmetic |
| `max_bulk_redirect_lists` | `25` | Most lists the account may declare |
| `max_bulk_redirect_rules` | `50` | Most rules the account may declare |
| `allow_hostnames_outside_zone_inventory` | `false` | Fails the plan for a hostname in no zone in `zones.tfvars` |
| `allow_unreferenced_lists` | `false` | Fails the plan for a list no rule switches on |

For every row attribute and its exact rules, read the `description` blocks in
`deployment/layers/bulk_redirects/variables.tf`.

## Things that catch people out

- `source_url` is a hostname and path with no scheme and no query string, like `www.example.com/old`.
- `target_url` is a full URL with its scheme, like `https://www.example.com/new`. A relative target is refused.
- A browser caches a 301 hard, so a wrong 301 outlives the fix. Use 302 until the redirect is proven.
- Changing a list's key in `bulk_redirect_lists` destroys and recreates the list, with every row in it.
- Treat a list's `name` as permanent. The rule refers to the list by that name.
- Removing every rule removes the account's redirect ruleset. Nothing redirects after that apply.

## Take a list out of service

Set `enabled = false` on its rule and open a pull request.

```hcl
bulk_redirect_rules = [
  { list_key = "marketing_campaigns", description = "Paused for review", enabled = false },
]
```

The list and its rows stay in place and redirect nothing. Set it back to `true` to
roll forward. This is quicker and safer than deleting the list, and it shows in the
`disabled_rules` part of the layer's `bulk_redirect_ruleset` output.

## Guardrails

| Message starts with | Fix |
|---|---|
| `A rule references a list this layer does not declare` | `list_key` in a rule must match a key in `bulk_redirect_lists`. The message lists the valid keys |
| `A rule scope references a zone key that is not in var.zones` | A `scope_zone_keys` entry is not a key in `zones.tfvars`. Fix the key, or add the zone |
| `These lists have no rule referencing them` | Add a rule for the list, with `enabled = false` if it is staged on purpose |
| `These hostnames sit in no zone in var.zones` | Fix the hostname, or add its zone to `zones.tfvars`. Only set `allow_hostnames_outside_zone_inventory = true` if the zone is managed elsewhere on purpose |
| `These lists supply rows but do not set manage_items` | Add `manage_items = true` to the list, or remove `items` and load the rows through the Lists API |
| `These lists declare more rows than Terraform should own` | Over 500 rows. Set `manage_items = false` and load them through the Lists API, or raise `max_managed_items` on that list |
| `This account declares N Bulk Redirect Lists, over the max_bulk_redirect_lists ceiling` | Ask the account team to raise the real quota first, then raise the ceiling |
| `This account declares N Bulk Redirect rules, over the max_bulk_redirect_rules ceiling` | As above, for rules |
| `Two bulk_redirect_lists entries share a name` | List names are unique in an account. Rename one |
| `Two bulk_redirect_rules entries reference the same list` | One rule per list. Remove the duplicate |
| `Two rows share a source URL` | Two rows with the same source, compared lower-cased. Remove one |
| `name must be 1-50 characters of lowercase letters, numbers and underscores only` | A list `name` with a hyphen or capital. Use underscores |
| `A source_url includes a scheme` | Remove `https://` from the source |
| `A source_url contains a query string` | Remove the `?...` part. Use `preserve_query_string` to carry the query through |
| `A source_url is a bare path` | Add the hostname: `www.example.com/old`, not `/old` |
| `A target_url has no scheme` | Write the full URL, starting `https://` |
| `Each items[*].status_code must be null, 301, 302, 307 or 308` | 303 is not supported. Pick one of the four |
| `An item sets preserve_path_suffix without subpath_matching` | Add `subpath_matching = true`, or remove `preserve_path_suffix` |
| `Each rules[*].scope_hostnames entry must be a fully-qualified, lowercase hostname` | Hostname only: no scheme, port, path or wildcard. Write an IDN in punycode (`xn--...`) |

Everything from `Two rows share a source URL` down comes from a module, so the
error points at a module call rather than at your file.

## Pipeline and token

- CI plans this layer offline, with no Cloudflare token, when a pull request changes that account's `bulk_redirects.tfvars` or `zones.tfvars`.
- The apply runs in the `<account>-bulk_redirects-apply` environment. Its token needs `Account Filter Lists:Edit` and `Account Rulesets:Edit` at account scope.
- The bootstrap script does not create that token. A repository admin makes it by hand. See [Platform administration](Platform-Administration).
- This layer owns the account's one `http_request_redirect` ruleset. Do not manage Bulk Redirect rules anywhere else, including the dashboard: two owners overwrite each other on alternate applies with no error.

## Related

- [Add a few redirects](Bulk-Redirects-Add-a-Few-Redirects)
- [Set up a large redirect list](Bulk-Redirects-Set-Up-a-Large-Redirect-List)
- [Rules layer](Layer-Rules), for Single Redirects
- [Add a single redirect](Rules-Add-a-Single-Redirect)
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
