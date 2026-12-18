# Task: adopt Turnstile widgets that already exist

| | |
|---|---|
| **Product** | Cloudflare Turnstile |
| **File you edit** | `deployment/accounts/<account>/turnstile.tfvars`, and `deployment/layers/turnstile/imports.tf` |
| **Layer** | `turnstile` (tier 2, account scoped) |
| **Prerequisite** | A token of your own that can read Turnstile widgets, to list them |
| **Watch out** | `imports.tf` is shared by every account that runs this layer |

Do this before the first apply of this layer on an account that already has widgets.
Turnstile widgets usually do exist, because one is created in the dashboard the moment
somebody protects a form.

If you skip it, the layer creates its own widgets with new sitekeys. The apply succeeds
and the plan looks clean, but live pages still carry the old sitekeys.

## Steps

1. List the widgets already in the account, with your own token:

   ```bash
   curl -s -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
     "https://api.cloudflare.com/client/v4/accounts/<account_id>/challenges/widgets" \
     | jq -r '.result[] | [.sitekey, .name, (.domains | join(","))] | @tsv'
   ```

2. Declare each widget in `turnstile.tfvars`. Copy its name, hostnames, mode and region
   exactly as Cloudflare has them.

   ```hcl
   turnstile_widgets = {
     primary = {
       name    = "Primary site (example.com)"
       domains = ["example.com"]
       mode    = "managed"
       region  = "world"
     }
   }
   ```

3. In `deployment/layers/turnstile/imports.tf`, uncomment the `import` block and map
   each key to its **existing** sitekey:

   ```hcl
   import {
     for_each = {
       primary = "0x4AAAAAAA000000000000aa"
     }

     to = module.turnstile.cloudflare_turnstile_widget.this[each.key]
     id = "${var.cloudflare_account_id}/${each.value}"
   }
   ```

4. Open a pull request. CI no longer plans this layer offline while an `import` block is
   live, so CI passing tells you nothing about the import.
5. After merge, run `Terraform Apply` with `account` set to your account and `layer` set
   to `turnstile`. See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).
6. Read the plan log in `plan (tier 2)`. Look for `to import`, and for anything else.
   Approve only if every other change is one you expect.
7. After the apply, check `turnstile_sitekeys` in the apply log matches the sitekeys you
   imported. See [Get the sitekey and secret](Turnstile-Get-the-Sitekey-and-Secret).
8. Open a second pull request that comments the `import` block out again, or deletes it.
   Once a widget is in state the block is no longer needed.

## Read the first plan carefully

It reconciles what is at Cloudflare today against your `turnstile.tfvars`.

| You see | It means |
|---|---|
| A hostname being removed | Somebody added it in the dashboard and you did not copy it. Add it to `domains`, or confirm it should go |
| An `update` to `mode` or `name` | Your tfvars differs from Cloudflare. Match it, or confirm the change |
| `must be replaced` | Usually `region` differs. Fix it before approving. A replacement issues a new sitekey |

## Why `imports.tf` needs care

The file belongs to the layer, not to your account. While the block is live:

- every account that runs this layer plans it, using its own account ID;
- an account whose `turnstile.tfvars` does not declare the same keys fails its plan;
- the layer drops out of the CI offline plan.

So keep the window short: land it, apply your account, then comment it out again. If
more than one account runs this layer, talk to a platform maintainer first.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Configuration for import target does not exist` | A key in the `import` map is not in `turnstile_widgets` for the account being planned. Add it to that account's `turnstile.tfvars`, or comment the block out |
| `turnstile_widgets keys must be lowercase alphanumeric with underscores` | Pick a valid key. It is new, so nothing breaks |
| `Two widgets share a name` | Cloudflare allows duplicate names; this layer does not. Rename one in `turnstile.tfvars`, then check the plan shows an `update`, not a replacement |
| `These hostnames are claimed by more than one widget` | Two existing widgets share a hostname. Decide which one the page actually uses (check its sitekey), and drop the hostname from the other |
| `These hostnames are already covered by another entry in the same widget` | Drop the subdomain. The apex already covers it |
| `These widgets use invisible mode` | An existing widget is invisible. See [the layer guardrails](Layer-Turnstile#guardrails) |
| `These widgets set offlabel = true` | An existing widget has branding removed. See [the layer guardrails](Layer-Turnstile#guardrails) |

## Related

- [Turnstile layer](Layer-Turnstile)
- [Add a Turnstile widget](Turnstile-Add-a-Widget)
- [Get the sitekey and secret](Turnstile-Get-the-Sitekey-and-Secret)
- [Troubleshooting](Troubleshooting)
