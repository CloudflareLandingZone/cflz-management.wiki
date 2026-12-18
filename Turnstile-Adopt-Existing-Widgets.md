# Task: adopt Turnstile widgets that already exist

| | |
|---|---|
| **Product** | Cloudflare Turnstile |
| **File you edit** | `deployment/accounts/<account>/turnstile.tfvars` |
| **Layer** | `turnstile` (tier 2, account scoped) |
| **Prerequisite** | A token of your own that can read Turnstile widgets, to list them |
| **Watch out** | Copy each widget's settings exactly, or the first apply changes the live widget |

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

3. In the same `turnstile.tfvars`, map each key to its **existing** sitekey in
   `turnstile_widget_import_ids`:

   ```hcl
   turnstile_widget_import_ids = {
     primary = "0x4AAAAAAA000000000000aa"
   }
   ```

   `deployment/layers/turnstile/imports.tf` turns each entry into an import, with the
   ID `<account_id>/<sitekey>`. You do not edit that file.
4. Open a pull request. CI's offline plan skips this account for this layer while
   `turnstile_widget_import_ids` is set, because the import reads the API. CI passing
   tells you nothing about the import.
5. After merge, run `Terraform Apply` with `account` set to your account and `layer` set
   to `turnstile`. See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).
6. Read the plan log in `plan (tier 2)`. Look for `to import`, and for anything else.
   Approve only if every other change is one you expect.
7. After the apply, check `turnstile_sitekeys` in the apply log matches the sitekeys you
   imported. See [Get the sitekey and secret](Turnstile-Get-the-Sitekey-and-Secret).
8. Optional: open a second pull request that removes the entries. An entry is a no-op
   once its widget is in state, and removing them puts the account back in CI's
   offline plan.

## Read the first plan carefully

It reconciles what is at Cloudflare today against your `turnstile.tfvars`.

| You see | It means |
|---|---|
| A hostname being removed | Somebody added it in the dashboard and you did not copy it. Add it to `domains`, or confirm it should go |
| An `update` to `mode` or `name` | Your tfvars differs from Cloudflare. Match it, or confirm the change |
| `must be replaced` | Usually `region` differs. Fix it before approving. A replacement issues a new sitekey |

## Why the sitekeys go in your account file

Write the sitekeys in `turnstile.tfvars`, never in `imports.tf`. That file belongs to
the layer, and every account runs the same layer code, so a sitekey written there
would be imported in every account.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Every turnstile_widget_import_ids key must match an entry in turnstile_widgets` | Declare the widget in `turnstile_widgets` first, or fix the key |
| `turnstile_widget_import_ids values must be existing sitekeys (they start with 0x)` | Paste the `sitekey` column from step 1, not the widget name |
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
