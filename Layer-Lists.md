# Lists layer

Account-level IP, ASN and hostname lists. A rule elsewhere refers to a list by name,
as `$name` inside its expression.

| | |
|---|---|
| **Product** | Cloudflare Lists (account-level custom lists) |
| **File you edit** | `deployment/accounts/<account>/lists.tfvars` |
| **Layer folder** | `deployment/layers/lists/` |
| **Tier/order** | Tier 2, alongside `zones`. Always applies before `waf`, which is tier 3 |
| **Depends on** | Nothing. It reads only `account.tfvars` and touches no zone |
| **Read by** | The `waf` layer, by list name only |
| **Module** | `terraform-cloudflare-lz-account-list` (`CloudflareLandingZone/lz-account-list/cloudflare`, pinned `1.0.0`) |
| **Apply environment** | `<account>-lists-apply`, token with `Account Filter Lists:Edit` |
| **State key** | `<account>/lists.tfstate` |

## What this layer manages

- One Cloudflare list per entry in `account_lists`.
- Each list's name, kind (`ip`, `asn` or `hostname`) and description.
- The rows of a list, but only when you set `manage_items = true`.

A list is visible to every zone in the account. One blocklist serves them all.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The rule that reads a list | `waf.tfvars`, the [WAF layer](Layer-WAF) |
| Bulk Redirect lists | `bulk_redirects.tfvars`, the [Bulk Redirects layer](Layer-Bulk-Redirects). Different row shape and ruleset |
| Zero Trust lists (Gateway domains, hosts, serials) | `gateway.tfvars` under `gateway_lists`, the [Gateway layer](Layer-Gateway) |
| Rows of a list with `manage_items = false` | Nobody in this repository. They are loaded through the dashboard or the Lists API |

## Who owns the rows

This is the one decision that matters for each list.

| `manage_items` | Who owns the rows | Use it for |
|---|---|---|
| `false` (default) | Whoever adds them in the dashboard or the API. Terraform never reads or writes a row | Incident blocklists. A block added during an incident works at once and survives every later apply |
| `true` | Terraform. Every apply replaces the whole list | Small, stable lists you want reviewed: office egress ranges, a partner's published ranges |

With `manage_items = true`, anything added in the dashboard is deleted on the next
apply. Do not use it for an incident blocklist.

Switching a list from `true` to `false` deletes nothing. Terraform stops managing
the rows and leaves them in place.

## How other layers use a list

A list does nothing on its own. A rule has to name it.

The link is the list's `name`, not its key, and it is not a Terraform reference. You
keep the two in step by hand.

```hcl
# lists.tfvars
account_lists = {
  global_ip_blocklist = {
    name = "example_ip_blocklist"
    kind = "ip"
  }
}
```

```hcl
# waf.tfvars, option 1: the platform baseline rule
waf_ip_blocklist_name = "example_ip_blocklist"

waf_policies = {
  primary = {
    zone_key              = "primary"
    baseline_custom_rules = ["block_listed_ips"]
  }
}
```

```hcl
# waf.tfvars, option 2: your own rule
waf_policies = {
  primary = {
    zone_key = "primary"
    custom_block_rules = [
      {
        name       = "Block partner-flagged addresses"
        expression = "ip.src in $example_ip_blocklist"
        action     = "block"
      },
    ]
  }
}
```

The `block_listed_ips` baseline writes `ip.src in $<waf_ip_blocklist_name>`. The
same `waf_ip_blocklist_name` also feeds `account_waf_baseline_custom_rules` if you
select the rule there.

For ASN and hostname lists the repository has no example expression. Build the
expression in the dashboard's rule builder, then paste it into `custom_block_rules`.

### Order matters

`lists` applies in tier 2 and `waf` in tier 3. So:

- Creating a list and the rule that reads it in one pull request works.
- A rule that names a list which does not exist yet is rejected by Cloudflare at
  apply time.
- Renaming a list leaves any rule still using the old name valid, enabled and
  matching nothing. See [Rename, replace or remove a list](Lists-Rename-Replace-or-Remove-a-List).

CI checks this order on every run. It fails if `lists` is ever moved to the same
tier as `waf` or later.

## Inputs at a glance

Set in `lists.tfvars`. The full reference is the `description` block in
`deployment/layers/lists/variables.tf`.

| Input | What it is for |
|---|---|
| `account_lists` | Map of lists. The key is the Terraform handle; lowercase letters, digits and underscores |
| `account_lists.<key>.name` | The name a rule uses after the `$`. 1 to 50 lowercase letters, digits and underscores, unique in the account |
| `account_lists.<key>.kind` | `ip` (default), `asn` or `hostname`. Fixed at creation |
| `account_lists.<key>.description` | Optional. Shown in the dashboard. Say why the list exists |
| `account_lists.<key>.manage_items` | Optional, default `false`. Whether Terraform owns the rows |
| `account_lists.<key>.items` | Optional. The rows. Only allowed with `manage_items = true` |
| `account_lists.<key>.max_managed_items` | Optional, default `200`. Ceiling on rows Terraform will own |

`cloudflare_account_id` comes from `account.tfvars`, as for every layer.

## Outputs

Terraform prints these at the end of the apply job log.

| Output | What it tells you |
|---|---|
| `lists` | Per list: ID, name, kind, how many rows Cloudflare holds, how many Terraform owns |
| `list_ids_for_api_load` | Name to list ID, for lists with `manage_items = false`. This is the ID a Lists API load needs |
| `unreferenced_lists` | Lists no rule names yet. The usual reason a full blocklist blocks nothing |

This repository ships no loader for `list_ids_for_api_load`. Loading rows is up to
you or your security tooling.

`unreferenced_lists` is expected to show a new list after its first apply. The
`waf` apply that references it runs a tier later.

## Guardrails

| Message | Fix |
|---|---|
| `account_lists keys must be lowercase alphanumeric with underscores` | Rename the map key. No hyphens or capitals. |
| `Two account_lists entries share a name` | List names are unique per account. Give one a different `name`. |
| `name must be 1-50 characters of lowercase letters, numbers and underscores only` | Hyphens and capitals are the usual cause. Use underscores. |
| `kind must be one of: ip, asn, hostname` | For a redirect list, use the `bulk_redirects` layer instead. |
| `These lists supply items but leave manage_items false` | Set `manage_items = true`, or remove the rows and load them through the Lists API. |
| `Each items entry must set exactly one of ip, asn or hostname` | One value per row. |
| `items[*].asn must be a non-negative 32-bit integer` | Fix the ASN. Write it as a number, without an `AS` prefix. |
| `kind is "<kind>" but these rows do not set <field>` | A row does not match the list's kind, for example an `ip` row in an `asn` list. Fix the row or the kind. |
| `This list declares <n> rows, over the max_managed_items ceiling` | Switch to `manage_items = false` and load through the API, or raise `max_managed_items` with a reason in the pull request. |
| `Two rows are the same entry` | Remove the duplicate. Case and surrounding spaces are ignored when comparing. |
| `cloudflare_account_id must be a 32-character hexadecimal` | Fix `account.tfvars`. |

The duplicate and kind checks exist because Cloudflare would otherwise create the
list, then reject the rows, and leave you with an empty list and a failed apply.

## First-time setup for an account

The bootstrap script does not create the `lists` apply token. A repository admin
makes the `<account>-lists-apply` environment and its token by hand, with
`Account Filter Lists:Edit` at account scope. See `VARIABLES_AND_SECRETS.md` and
[Platform administration](Platform-Administration).

## Related

- [Block addresses with an account IP blocklist](Lists-Block-Addresses-with-an-IP-Blocklist)
- [Keep a small list in code](Lists-Keep-a-Small-List-in-Code)
- [Rename, replace or remove a list](Lists-Rename-Replace-or-Remove-a-List)
- [WAF layer](Layer-WAF)
- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
