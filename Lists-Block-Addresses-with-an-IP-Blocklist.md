# Task: block addresses with an account IP blocklist

| | |
|---|---|
| **Product** | Cloudflare Lists, Cloudflare WAF |
| **File you edit** | `deployment/accounts/<account>/lists.tfvars` and `waf.tfvars` |
| **Layer** | `lists` (tier 2), then `waf` (tier 3) |
| **Prerequisite** | The zone exists. The `<account>-lists-apply` environment exists (see [Lists layer](Layer-Lists#first-time-setup-for-an-account)) |

You create the list once, in code. After that, the security team adds and removes
addresses in the dashboard or through the API, with no pull request.

Why: a block added during an incident takes effect at once, and no later apply
reverts it.

```hcl
# lists.tfvars
account_lists = {
  global_ip_blocklist = {
    name         = "example_ip_blocklist"
    kind         = "ip"
    description  = "Blocked on every zone. Rows added by the SOC, not in Terraform."
    manage_items = false
  }
}
```

```hcl
# waf.tfvars
waf_ip_blocklist_name = "example_ip_blocklist"

waf_policies = {
  primary = {
    zone_key              = "primary"
    baseline_custom_rules = ["block_listed_ips"]
  }
}
```

## Steps

1. Add the list to `deployment/accounts/<account>/lists.tfvars`. Leave
   `manage_items = false` and do not add `items`.
2. In `waf.tfvars`, set `waf_ip_blocklist_name` to the list's `name`, not its key.
3. Add `"block_listed_ips"` to `baseline_custom_rules` on each policy that should
   block. Keep the rules already there.
4. Open one pull request with both files. Two plans come back: one for `lists`, one
   for `waf`.
5. Check the `lists` plan creates one `cloudflare_list` and nothing else.
6. Check the `waf` plan adds a rule named
   `Baseline - block addresses on the account IP blocklist` with expression
   `ip.src in $example_ip_blocklist`.
7. Merge and approve. `lists` applies first, so the list exists before the rule
   that names it.
8. Add addresses through the dashboard's account Lists page, or the Lists API with
   the ID from the `list_ids_for_api_load` output.

The list starts empty. Until step 8, the rule blocks nothing.

## Using it on more zones

The list is account-wide. Add `"block_listed_ips"` to another policy's
`baseline_custom_rules` and that zone uses the same list. Only `waf.tfvars` changes.

## Writing your own rule instead

Use the list in `custom_block_rules` if you need a different action or a narrower
match:

```hcl
custom_block_rules = [
  {
    name       = "Challenge blocklisted addresses on login"
    expression = "ip.src in $example_ip_blocklist and http.request.uri.path contains \"/login\""
    action     = "managed_challenge"
  },
]
```

You do not need `waf_ip_blocklist_name` for this. The name in the expression must
match the list's `name` exactly.

## What the plan will refuse

| Message | Fix |
|---|---|
| `A baseline WAF rule was selected without the input it depends on` | You selected `block_listed_ips` but `waf_ip_blocklist_name` is unset. Set it. |
| `waf_ip_blocklist_name must be 1-50 characters of lowercase letters, numbers and underscores` | Copy the list's `name` exactly. |
| `These lists supply items but leave manage_items false` | You added `items` to an operational list. Remove them and load the rows through the dashboard or API. |
| `Two account_lists entries share a name` | Pick a different `name`. |

## What the plan will not catch

A `waf_ip_blocklist_name` that matches no list. Nothing links the two in Terraform,
so the plan passes and Cloudflare rejects the rule at apply time.

If the apply succeeds but nothing is blocked, check the `unreferenced_lists` output
and the list's row count in the `lists` output.

## Related

- [Lists layer](Layer-Lists)
- [Keep a small list in code](Lists-Keep-a-Small-List-in-Code)
- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [Troubleshooting](Troubleshooting)
