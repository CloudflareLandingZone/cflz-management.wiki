# Layer: Turnstile

| | |
|---|---|
| **Product** | Cloudflare Turnstile |
| **File you edit** | `deployment/accounts/<account>/turnstile.tfvars` |
| **Layer folder** | `deployment/layers/turnstile` |
| **Tier/order** | Tier 2 of 3, alongside `zones`. It reads no zone, so nothing waits on it |
| **Depends on** | `account.tfvars` only. It never reads `zones.tfvars` |
| **Module(s)** | `lz-turnstile` (`CloudflareLandingZone/lz-turnstile/cloudflare`, version `1.0.0`) |

A Turnstile widget is two keys plus a list of hostnames. The **sitekey** is public and
goes in the page. The **secret** stays in the backend, which sends it to Cloudflare's
`/siteverify` endpoint to check a visitor's token.

This layer creates the widgets. It cannot put the sitekey in a page or the secret in a
backend, and it cannot tell whether anybody has.

## What this layer manages

- Turnstile widgets in the account, one per `turnstile_widgets` entry.
- Each widget's name, hostnames, mode, region, branding and Enterprise options.
- Nothing else. Its token reaches widgets only, so an apply here cannot touch a zone, a
  ruleset or a DNS record.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The sitekey in the page, and the secret in the backend | Outside this repository. See [Get the sitekey and secret](Turnstile-Get-the-Sitekey-and-Secret) |
| The WAF challenge a widget's pre-clearance cookie satisfies (`clearance_level`) | The [WAF layer](Layer-WAF). See [Add a WAF rule](WAF-Add-a-WAF-Rule) |
| DNS for the hostnames a widget lists | Not needed. A widget's hostname list is free text and is not checked against `zones.tfvars` |

A typo in a hostname does not fail the plan or the apply. The widget just refuses to
render on that page.

## Inputs at a glance

Set in `deployment/accounts/<account>/turnstile.tfvars`:

| Input | What it is for |
|---|---|
| `turnstile_widgets` | Map of widgets. The key is the Terraform address and the key every output uses. Renaming a key replaces the widget |
| `turnstile_widget_import_ids` | Optional. Widget key to the sitekey of a widget that already exists, to adopt it rather than create a new one. See [Adopt widgets that already exist](Turnstile-Adopt-Existing-Widgets) |

Fields on each widget:

| Field | What it is for |
|---|---|
| `name` | Dashboard label. Must be unique in the file, ignoring case |
| `domains` | Hostnames the widget runs on. `example.com` also covers `www.example.com`; the reverse is not true |
| `mode` | Optional. `managed`, `non-interactive` or `invisible`. Falls back to the platform default |
| `region` | Optional. `world` or `china`. Fixed at creation |
| `clearance_level` | Optional. Pre-clearance: `no_clearance`, `jschallenge`, `managed` or `interactive` |
| `bot_fight_mode` | Optional, Enterprise. Harder challenges for clients judged malicious |
| `ephemeral_id` | Optional, Enterprise. Adds an ephemeral ID to the `/siteverify` response |
| `offlabel` | Optional, Enterprise. Removes Cloudflare branding. Gated, see below |

Shared with other layers:

| Input | File | What it is for |
|---|---|---|
| `cloudflare_account_id` | `account.tfvars` | The account that owns the widgets. A sitekey only works for the account that issued it |

Platform defaults, in `deployment/layers/turnstile/defaults.auto.tfvars`:

| Input | Value | What it does |
|---|---|---|
| `default_widget_mode` | `"managed"` | Mode for a widget that sets none |
| `default_widget_region` | `"world"` | Region for a widget that sets none |
| `max_domains_per_widget` | `200` | Most hostnames in one widget. 200 is the Enterprise limit; other plans allow 10 |
| `allow_offlabel_widgets` | `false` | Blocks `offlabel = true` until somebody changes this on a pull request that says why |
| `invisible_mode_privacy_addendum_accepted` | `false` | Blocks `invisible` mode until Cloudflare's privacy addendum is accepted |

On a non-Enterprise account, set `max_domains_per_widget = 10` in that account's
`turnstile.tfvars`. Otherwise 11 to 200 hostnames pass the plan and fail the apply.

For the full wording of each field, read the `description` blocks in
`deployment/layers/turnstile/variables.tf`.

## Outputs

| Output | Sensitive | What it holds |
|---|---|---|
| `turnstile_sitekeys` | No | Widget key to sitekey. The value each page embeds |
| `turnstile_domain_coverage` | No | Hostname to the widget key that covers it |
| `turnstile_widgets` | No | Per widget: id, sitekey, mode, hostnames, region, `deployed_via`, `last_modified_via` |

There is **no secret output**. The secret is in the module and in state only. See
[Get the sitekey and secret](Turnstile-Get-the-Sitekey-and-Secret) for how to read it.

`deployed_via` and `last_modified_via` are the drift signal. Anything other than
`"api"` means somebody last changed the widget in the dashboard or with wrangler.

## A replacement is an outage

Read every plan on this layer for a replacement before you approve it.

| Change | What happens | Sitekey |
|---|---|---|
| `domains`, `mode`, `offlabel` | Updated in place | Kept. Live pages keep working |
| `region` | Widget replaced | New sitekey |
| Renaming a widget key | Widget destroyed and recreated | New sitekey |
| Removing a widget | Widget destroyed | Gone |
| Apply against an empty or lost state | Fresh widgets created | New sitekeys, old widgets left behind |

A new sitekey breaks every page that still carries the old one, until those pages are
redeployed. Terraform cannot see that.

For any other field, read the live plan in the `Terraform Apply` run before you
approve. `update` keeps the sitekey. An action with both `delete` and `create` on a
`cloudflare_turnstile_widget` address is a replacement, and the plan log says
`must be replaced`.

The offline plan CI runs on a pull request cannot show this. It has no state, so every
widget looks like a create.

## Secrets live in state

- This layer's state holds every widget's secret in plain text.
- A saved plan of this layer can hold them too. The plan artifact is kept for five days.
- Anyone holding a secret can forge a passing `/siteverify` result for every hostname
  on that widget.
- This layer cannot rotate a secret in place. A new secret means a new widget, which
  means a new sitekey.

That is why one widget per backend is the right shape. Put a staging site on its own
widget, but only if it is on its own apex: `example.com` already covers
`staging.example.com`.

## Guardrails

| Message starts with | Fix |
|---|---|
| `turnstile_widgets keys must be lowercase alphanumeric with underscores` | Use a key like `primary` or `shop_eu`. Get it right before the first apply: renaming a key later replaces the widget |
| `These widgets set offlabel = true` | Remove `offlabel`, or change `allow_offlabel_widgets = true` in `defaults.auto.tfvars` on a pull request that says why |
| `These widgets use invisible mode` | Use `managed` or `non-interactive`, or accept Cloudflare's privacy addendum and set `invisible_mode_privacy_addendum_accepted = true` |
| `Two widgets share a name` | Rename one. Names are compared ignoring case |
| `These widgets list more hostnames than max_domains_per_widget` | Remove hostnames. A hostname already covers its subdomains, so the list is often shorter than it looks |
| `These hostnames are already covered by another entry in the same widget` | Remove the subdomain, or remove the apex if you meant to scope the widget to that subdomain |
| `These hostnames are claimed by more than one widget` | One hostname, one widget. Split the hostnames or merge the widgets |
| `domains must be fully qualified hostnames` | Hostname only: no `https://`, port, path or `*.`. List `example.com`, not `*.example.com` |
| `every widget must list at least one hostname` | Add at least one hostname to `domains` |
| `name must not be empty` | Give the widget a `name` |
| `mode must be one of: managed, non-interactive, invisible.` | Fix the spelling, or leave `mode` out to use the default |
| `clearance_level must be one of: no_clearance, jschallenge, managed, interactive.` | Fix the value, or leave it out |
| `region must be world or china` | Fix the value, or leave it out. Changing it later replaces the widget |
| `cloudflare_account_id must be a 32-character hexadecimal` | Fix the ID in `account.tfvars` |
| `Every turnstile_widget_import_ids key must match an entry in turnstile_widgets` | Declare the widget first, or fix the key |
| `turnstile_widget_import_ids values must be existing sitekeys (they start with 0x)` | Use the widget's sitekey, not its name |

From `Two widgets share a name` down to `region must be`, the message comes from the
module, so the error points at the module call rather than at your file.

## Pipeline and token

- On a pull request, CI plans this layer offline, with no token and no state. That catches every guardrail below, but not a replacement.
- The layer's only `import` block loops over `turnstile_widget_import_ids`, so it stays offline-plannable. CI skips the offline plan only for an account that sets `turnstile_widget_import_ids`, because then the import reads the API. See [Adopt widgets that already exist](Turnstile-Adopt-Existing-Widgets).
- The live plan runs inside `Terraform Apply`, in the `plan (tier 2)` stage, with the read-only `<account>-plan` token.
- The apply runs in the `apply (tier 2)` stage, in the `<account>-turnstile-apply` environment. Its token needs `Turnstile:Edit` at account scope, and nothing else.
- The bootstrap script creates that token as `terraform-turnstile-apply`. See [Platform administration](Platform-Administration).
- Reading a widget returns its secret, so the plan token and the apply token can both read every secret.
- State key: `<account>/turnstile.tfstate`.

## Related

- [Add a Turnstile widget](Turnstile-Add-a-Widget)
- [Get the sitekey and secret](Turnstile-Get-the-Sitekey-and-Secret)
- [Adopt widgets that already exist](Turnstile-Adopt-Existing-Widgets)
- [Add a WAF rule](WAF-Add-a-WAF-Rule)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
