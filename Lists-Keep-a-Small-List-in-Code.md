# Task: keep a small list in code

| | |
|---|---|
| **Product** | Cloudflare Lists |
| **File you edit** | `deployment/accounts/<account>/lists.tfvars` |
| **Layer** | `lists` (tier 2) |
| **Prerequisite** | The `<account>-lists-apply` environment exists (see [Lists layer](Layer-Lists#first-time-setup-for-an-account)) |

Use this for a short, stable list where every change should be reviewed: office
egress ranges, a partner's published addresses, a set of ASNs.

Set `manage_items = true` and put the rows in `items`. Every apply then makes the
list match the file exactly.

```hcl
account_lists = {
  office_egress = {
    name         = "example_office_egress"
    kind         = "ip"
    description  = "Office and VPN egress. Rows reviewed in pull requests."
    manage_items = true
    items = [
      { ip = "192.0.2.0/24", comment = "Head office" },
      { ip = "198.51.100.10", comment = "Backup VPN concentrator" },
    ]
  }
}
```

## Steps

1. Add the list to `deployment/accounts/<account>/lists.tfvars` with
   `manage_items = true`.
2. Add one row per entry. Give each row a `comment` saying why it is there.
3. Open a pull request.
4. Check the `lists` plan. It shows every row, so a reviewer can read the exact
   contents.
5. Merge, run `Terraform Apply`, and approve it.
6. Reference the list from a rule if it is not already used. See
   [How other layers use a list](Layer-Lists#how-other-layers-use-a-list).

To change a row later, edit `items` and open another pull request. Rows added in the
dashboard are removed on the next apply.

## Row shapes

Each row sets exactly one of `ip`, `asn` or `hostname`, and it must match the
list's `kind`. `comment` is optional on every row.

```hcl
# kind = "ip": an IPv4 or IPv6 address, or a CIDR
items = [
  { ip = "203.0.113.0/24", comment = "Partner payment gateway" },
]
```

```hcl
# kind = "asn": a number, no "AS" prefix
items = [
  { asn = 64496, comment = "Example network" },
]
```

```hcl
# kind = "hostname": url_hostname may start with a wildcard
items = [
  { hostname = { url_hostname = "*.example.com" }, comment = "All example.com hosts" },
]
```

Hostname rows also accept `exclude_exact_hostname`. The code does not describe it,
so check Cloudflare's hostname list documentation before you set it.

## Size limit

Terraform will own up to `max_managed_items` rows per list, 200 by default.
Cloudflare replaces the whole list on every apply, so every row sits in state and in
every plan.

Past that, switch the list to `manage_items = false` and load it through the Lists
API. Raise `max_managed_items` only with a reason in the pull request.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These lists supply items but leave manage_items false` | Set `manage_items = true`. |
| `Each items entry must set exactly one of ip, asn or hostname` | A row sets two values, or none. |
| `kind is "<kind>" but these rows do not set <field>` | A row does not match the list's `kind`. |
| `Two rows are the same entry` | Remove the duplicate. Case and spaces are ignored when comparing. |
| `This list declares <n> rows, over the max_managed_items ceiling` | Load the rows through the API instead, or raise the ceiling with a reason. |
| `items[*].asn must be a non-negative 32-bit integer` | Fix the ASN. |
| `name must be 1-50 characters of lowercase letters, numbers and underscores only` | No hyphens or capitals in `name`. |

## Switching an existing list

From `false` to `true`: the next apply replaces every row with what is in `items`.
Copy any rows you want to keep into the file first, or they are deleted.

From `true` to `false`: nothing is deleted. Terraform stops managing the rows and
they stay as they are.

## Related

- [Lists layer](Layer-Lists)
- [Block addresses with an account IP blocklist](Lists-Block-Addresses-with-an-IP-Blocklist)
- [Rename, replace or remove a list](Lists-Rename-Replace-or-Remove-a-List)
- [Troubleshooting](Troubleshooting)
