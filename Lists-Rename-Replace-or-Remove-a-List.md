# Task: rename, replace or remove a list

| | |
|---|---|
| **Product** | Cloudflare Lists, Cloudflare WAF |
| **File you edit** | `deployment/accounts/<account>/lists.tfvars` and `waf.tfvars` |
| **Layer** | `lists` (tier 2), `waf` (tier 3) |
| **Prerequisite** | You know every rule that names the list. Search `waf.tfvars` for `$<name>` and `waf_ip_blocklist_name` |

Changing a list's `name` or `kind`, or deleting it, can leave a rule that matches
nothing. The plan does not warn you, because a rule finds its list by name and
Terraform cannot see that link.

Do it in separate pull requests, one step at a time.

## What changes are risky

| Change | What happens |
|---|---|
| Edit `description` | Safe. No rule reads it. |
| Edit `items` on a managed list | Safe. Reviewed in the plan. |
| Change `name` | Every rule still using the old name stays valid and enabled, and matches nothing. |
| Change `kind` | The list is destroyed and recreated. Rules that use it match nothing in between. |
| Change the map key | Terraform sees a new list and a deleted one. Treat it like a remove and add. |
| Remove the list | Any rule still naming it is left pointing at nothing. |

For a list with `manage_items = false`, the rows are not in code. A recreated or new
list starts empty, and someone has to load the rows again.

## Replace a list (rename, or change its kind)

Add the new one next to the old one, move the rules over, then remove the old one.

1. In `lists.tfvars`, add the new list under a new key. Leave the old one alone.

   ```hcl
   account_lists = {
     global_ip_blocklist = {
       name = "example_ip_blocklist"
       kind = "ip"
     }
     global_ip_blocklist_v2 = {
       name = "example_ip_blocklist_v2"
       kind = "ip"
     }
   }
   ```

2. Open a pull request, merge and apply. The plan should create one list and change
   nothing else.
3. If the list is operational (`manage_items = false`), load its rows now, using
   the ID from the `list_ids_for_api_load` output.
4. In `waf.tfvars`, point every rule at the new name: `waf_ip_blocklist_name` and
   any `$example_ip_blocklist` in a `custom_block_rules` expression.
5. Open a second pull request, merge and apply. The `waf` plan should only change
   expressions.
6. Search `waf.tfvars` again for the old name. Nothing should still use it.
7. Remove the old entry from `lists.tfvars` in a third pull request. The plan should
   destroy exactly one `cloudflare_list`.

## Remove a list

1. Remove every rule that names it from `waf.tfvars`. Merge and apply.
2. Search `waf.tfvars` again for the list's name. Nothing should still use it.
3. Remove the entry from `lists.tfvars`. Merge and apply.

Why two pull requests: `lists` applies before `waf`. In a single pull request the
list would go before the rule that reads it.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Two account_lists entries share a name` | The old and new list need different names while both exist. |
| `A baseline WAF rule was selected without the input it depends on` | You removed `waf_ip_blocklist_name` but kept `block_listed_ips`. Remove the rule too, or keep the name. |
| `name must be 1-50 characters of lowercase letters, numbers and underscores only` | Fix the new `name`. |

## What to check in the plan

- A `lists` plan that destroys and creates the same list means a `kind` or key
  change. Stop and use the replace steps above.
- A `lists` plan that changes `name` means a rename. Check every rule has moved
  first.

## Related

- [Lists layer](Layer-Lists)
- [Block addresses with an account IP blocklist](Lists-Block-Addresses-with-an-IP-Blocklist)
- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [Troubleshooting](Troubleshooting)
