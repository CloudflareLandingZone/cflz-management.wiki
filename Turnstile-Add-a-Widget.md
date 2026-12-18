# Task: add a Turnstile widget

| | |
|---|---|
| **Product** | Cloudflare Turnstile |
| **File you edit** | `deployment/accounts/<account>/turnstile.tfvars` |
| **Layer** | `turnstile` (tier 2, account scoped) |
| **Prerequisite** | The `<account>-turnstile-apply` environment exists. No zone is needed |
| **Outside this repository** | Putting the sitekey in the page and the secret in the backend |

Add an entry to `turnstile_widgets` in `deployment/accounts/<account>/turnstile.tfvars`,
then open a pull request. Create the file if the account does not have one yet.

```hcl
turnstile_widgets = {
  primary = {
    name    = "Primary site (example.com)"
    domains = ["example.com"]
  }

  shop = {
    name    = "Shop (example.net)"
    domains = ["example.net", "example.org"]
    mode    = "managed"
  }
}
```

That is a working widget. Leave `mode` and `region` out and you get `managed` and
`world`, the platform defaults.

## Steps

1. Check the widget does not already exist in the Cloudflare dashboard. If it does,
   adopt it instead: see [Adopt widgets that already exist](Turnstile-Adopt-Existing-Widgets).
2. Pick a key. Lowercase letters, digits and underscores, like `primary` or `shop_eu`.
   Treat it as permanent: renaming it later issues a new sitekey.
3. Give it a `name` nobody else in the file uses. It is the only label in the dashboard.
4. List the hostnames in `domains`. Bare hostnames only, like `example.com`.
5. Open a pull request. CI plans the layer offline and checks the guardrails below.
6. After merge, run `Terraform Apply` with `account` set to your account and `layer`
   set to `turnstile`. See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).
7. Read the `plan (tier 2)` result for your account. A new widget shows as `create`.
   Approve the `apply (tier 2)` job.
8. Hand the sitekey and secret to whoever owns the page and backend. See
   [Get the sitekey and secret](Turnstile-Get-the-Sitekey-and-Secret).

The widget protects nothing until step 8 is done. Nothing in this repository can check it.

## Choosing hostnames

- `example.com` covers itself and every subdomain, including `www.example.com`.
- `www.example.com` does **not** cover `example.com`.
- Do not list `example.com` and `www.example.com` in the same widget. The plan refuses it.
- Do not list the same hostname in two widgets. The plan refuses it.
- A typo is not caught. The widget just refuses to render on that page.

Use one widget per backend that validates it. Whoever holds the secret can validate a
token for every hostname the widget lists.

## Choosing a mode

| Mode | What the visitor sees | Use it for |
|---|---|---|
| `managed` | A click only when Cloudflare wants one | The default. Login and signup forms |
| `non-interactive` | A spinner, never a click | When the visitor must never be asked to click |
| `invisible` | Nothing | Blocked by default. Needs Cloudflare's privacy addendum first |

## What the plan will refuse

| Message | Fix |
|---|---|
| `turnstile_widgets keys must be lowercase alphanumeric with underscores` | Rename the key before the first apply. `shop-eu` becomes `shop_eu` |
| `Two widgets share a name` | Rename one. Names are compared ignoring case |
| `These hostnames are already covered by another entry in the same widget` | Remove the subdomain. The apex already covers it |
| `These hostnames are claimed by more than one widget` | Keep the hostname on one widget only |
| `domains must be fully qualified hostnames` | Remove `https://`, ports, paths and `*.` |
| `every widget must list at least one hostname` | Add a hostname to `domains` |
| `These widgets list more hostnames than max_domains_per_widget` | Fewer hostnames. Remember a hostname covers its subdomains |
| `These widgets use invisible mode` | Use `managed` or `non-interactive` |
| `These widgets set offlabel = true` | Remove `offlabel`. Turning it on is a platform decision, see [the layer page](Layer-Turnstile#guardrails) |

One thing the plan will not catch: on a non-Enterprise account, Cloudflare allows only
10 hostnames per widget. Set `max_domains_per_widget = 10` in that account's
`turnstile.tfvars`, or a widget with 11 or more passes the plan and fails the apply.

## Related

- [Turnstile layer](Layer-Turnstile)
- [Get the sitekey and secret](Turnstile-Get-the-Sitekey-and-Secret)
- [Adopt widgets that already exist](Turnstile-Adopt-Existing-Widgets)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
