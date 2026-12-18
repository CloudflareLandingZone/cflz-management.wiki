# Task: set up a large redirect list

| | |
|---|---|
| **Product** | Cloudflare Bulk Redirects |
| **File you edit** | `deployment/accounts/<account>/bulk_redirects.tfvars` |
| **Layer** | `bulk_redirects` (same apply tier as `zones`) |
| **Prerequisite** | Each source hostname sits in a zone in `zones.tfvars`, with a proxied DNS record. Someone with a Lists API token to load the rows |

Use this for a site migration or any redirect table over 500 rows. Terraform creates
an empty list and the rule; the rows are loaded separately through the Cloudflare
Lists API.

That split is on purpose. Cloudflare replaces a whole list on every write, so a big
table in Terraform would sit in state and in every plan.

```hcl
bulk_redirect_lists = {
  site_migration = {
    name        = "redirects_site_migration"
    description = "Old example.net URLs to example.com. Rows loaded through the Lists API."
  }
}

bulk_redirect_rules = [
  {
    list_key        = "site_migration"
    description     = "Site migration, example.net to example.com"
    scope_zone_keys = ["test_domain"]
    enabled         = false
  },
]
```

No `manage_items` and no `items`: the platform default is `manage_items = false`.
The rule starts disabled so nothing goes live until the rows are checked.

## Steps

1. Add the list to `bulk_redirect_lists` with a `name` and `description` only.
2. Add a rule with its `list_key` and `enabled = false`. A list with no rule fails the plan.
3. Open a pull request, read the plan, merge and approve the apply.
4. Get the list ID. The apply job's log ends with an `Outputs:` section: the ID is `bulk_redirect_lists.<list key>.list_id`.
5. Build the rows as a JSON file. See [The load file](#the-load-file).
6. Check the rows yourself. See [What nobody checks for you](#what-nobody-checks-for-you).
7. Ask a platform admin to load the file. The call is `PUT /accounts/<account_id>/rules/lists/<list_id>/items`, with a token that has `Account Filter Lists:Edit`.
8. Check the row count on the list in the Cloudflare dashboard.
9. Open a second pull request that sets `enabled = true` on the rule. Merge and approve.
10. Test a sample of old URLs.

This repository ships no loader script. The `bulk_redirect_lists` output description
mentions `tools/redirects/load-bulk-redirect-list.py`, but that file does not exist.

## The load file

The Lists API wants each row's redirect fields inside a `redirect` object:

```json
[
  {
    "redirect": {
      "source_url": "example.net/about",
      "target_url": "https://example.com/about-us",
      "status_code": 302,
      "preserve_query_string": true
    },
    "comment": "Migration row 1"
  },
  {
    "redirect": {
      "source_url": "example.net/blog",
      "target_url": "https://example.com/news",
      "status_code": 302,
      "preserve_query_string": true,
      "subpath_matching": true,
      "preserve_path_suffix": true
    }
  }
]
```

Set `status_code` and `preserve_query_string` on every row. The layer's defaults
(302, and keep the query string) only apply to rows Terraform owns. A loaded row
that leaves them out gets Cloudflare's defaults: 301, and the query string dropped.

The `PUT` replaces the whole list. Always load the full table, never just the new
rows.

## What nobody checks for you

The plan checks rows only when Terraform owns them. For a loaded list, check these
before the load:

| Check | Why |
|---|---|
| Every source hostname sits in a zone in `zones.tfvars` | Cloudflare accepts it and it never matches |
| No `https://` on a `source_url` | A scheme narrows the row to that scheme only |
| No `?query` on a `source_url` | Cloudflare matches up to the `?`, so the row never fires |
| No bare path like `/old` | Sources must carry the hostname |
| Every `target_url` starts `https://` | A relative target is not resolved |
| No two rows with the same source, ignoring case | Cloudflare rejects a list with duplicate sources |
| No leading or trailing spaces on a `target_url` | Cloudflare rejects them, and they are common in spreadsheet exports |
| `preserve_path_suffix` only with `subpath_matching` | On its own it does nothing |

## After it is live

- Roll back in one apply: set `enabled = false` on the rule. The rows stay loaded.
- Do not add `manage_items = true` or `items` to this list. Terraform would replace every loaded row with whatever is in the file on the next apply.
- Do not remove the list from `bulk_redirect_lists` unless you mean it. The plan shows a destroy, and the loaded rows go with the list.
- The `unloaded_lists` output names any list that Terraform does not own the rows of and that Cloudflare reports as empty. Expected between steps 3 and 7; a sign the load failed if it is still there afterwards.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These lists have no rule referencing them` | Add a rule for the list, with `enabled = false` while it is staged |
| `These lists supply rows but do not set manage_items` | Remove `items` from the list. Rows for this list go through the Lists API |
| `These lists declare more rows than Terraform should own` | A list with `manage_items = true` over 500 rows. Set it to `false` and load the rows instead |
| `A rule scope references a zone key that is not in var.zones` | A `scope_zone_keys` entry is not a key in `zones.tfvars` |
| `These hostnames sit in no zone in var.zones` | A `scope_hostnames` entry is not in a zone you own |
| `This account declares N Bulk Redirect Lists, over the max_bulk_redirect_lists ceiling` | 25 lists by default. Reuse a list, or ask the account team to raise the quota first |

## Related

- [Bulk Redirects layer overview](Layer-Bulk-Redirects)
- [Add a few redirects](Bulk-Redirects-Add-a-Few-Redirects)
- [Rules layer](Layer-Rules), for Single Redirects
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
