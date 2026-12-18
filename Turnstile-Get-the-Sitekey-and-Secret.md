# Task: get a widget's sitekey and secret

| | |
|---|---|
| **Product** | Cloudflare Turnstile |
| **File you edit** | None |
| **Layer** | `turnstile` (tier 2, account scoped) |
| **Prerequisite** | The widget has been applied |
| **Sitekey** | Public. Printed in the apply log as the `turnstile_sitekeys` output |
| **Secret** | Not an output at all. Read it from Cloudflare, or from state |

A widget has two keys, and they go to two different places.

| Key | Goes in | Who can see it |
|---|---|---|
| Sitekey | The page that shows the widget | Every visitor. It is not sensitive |
| Secret | The backend, which sends it to Cloudflare's `/siteverify` endpoint | Nobody else. Whoever holds it can forge a passing check |

Nothing in this repository puts either key anywhere. Somebody has to hand them over.

## Get the sitekey

Read it from the apply log.

1. Open the `Terraform Apply` run that applied the widget.
2. Open the `apply (tier 2)` stage, then the job `apply <account> / turnstile`.
3. Open the `Terraform apply` step and scroll to `Outputs:` at the end.
4. Find your widget key under `turnstile_sitekeys`.

```hcl
Outputs:

turnstile_domain_coverage = {
  "example.com" = "primary"
  "example.net" = "shop"
  "example.org" = "shop"
}
turnstile_sitekeys = {
  "primary" = "0x4AAAAAAA000000000000aa"
  "shop" = "0x4AAAAAAA000000000000bb"
}
```

`turnstile_domain_coverage` tells you which widget key a hostname belongs to, so you
can work out which sitekey a page should embed. The `turnstile_widgets` output carries
the sitekey too, with each widget's mode, hostnames and region.

If the log has expired, run `Terraform Apply` again with `account` set to your account
and `layer` set to `turnstile`. With no changes, approving it changes nothing and prints
the outputs again. See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).

There is no `terraform output` route for you. It needs a directory initialised against
the layer's state, which only the pipeline does.

## Get the secret

The secret is deliberately **not** a root output. It is not in the apply log, not even
as `<sensitive>`. Use one of these routes instead.

| Route | Who can use it |
|---|---|
| The widget in the Cloudflare dashboard, under Turnstile | Anyone with dashboard access to the account |
| The Cloudflare API, reading the widget by its sitekey | Anyone with a token that can read Turnstile widgets |
| This layer's state | A repository admin with the R2 state credentials |

Do not fish it out of a saved plan artifact. A plan of this layer can hold secrets, so
treat the artifact as a secret too. It expires after five days.

### From the Cloudflare API

Reading one widget returns its secret in the `secret` field.

```bash
curl -s -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  "https://api.cloudflare.com/client/v4/accounts/<account_id>/challenges/widgets/<sitekey>" \
  | jq -r '.result.secret'
```

Use your own token with Turnstile access. The pipeline's tokens live in GitHub
Environments and are not for this.

### From state

From a directory initialised against `<account>/turnstile.tfstate`, change `primary` to
your widget key:

```bash
terraform show -json | jq -r '.values.root_module.child_modules[]
  | select(.address == "module.turnstile") | .resources[]
  | select(.type == "cloudflare_turnstile_widget" and .index == "primary") | .values.secret'
```

This only reads state. It does not change anything.

## Hand them over

1. Give the sitekey to whoever owns the page. It can go in an issue, a chat or the page source.
2. Put the secret straight into the backend's secret store. Never put it in git, a
   `.tfvars` file, a pull request, an issue or a chat.
3. Ask the page owner to confirm the widget renders on every hostname it lists.

A widget renders only on the hostnames in its `domains`. A wrong hostname fails quietly.

## If a secret leaks

This layer cannot rotate a secret in place. A new secret means a new widget, and a new
widget means a new sitekey.

1. Tell the page and backend owners first. Every page with the old sitekey breaks when
   the widget is replaced, until it is redeployed.
2. Agree the change with a platform maintainer. It shows in the plan as a replacement.
3. Hand over the new sitekey and secret as above, straight after the apply.

## What the plan will refuse

Nothing on this page changes configuration. If a later change to the widget fails the
plan, see [the layer's guardrails](Layer-Turnstile#guardrails).

| Watch for | Why |
|---|---|
| `must be replaced` on a `cloudflare_turnstile_widget` in the live plan | The sitekey and secret will change. Hand both over again |

## Related

- [Turnstile layer](Layer-Turnstile)
- [Add a Turnstile widget](Turnstile-Add-a-Widget)
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
- [Platform administration](Platform-Administration)
