# Task: protect a Pages project with Access

| | |
|---|---|
| **Product** | Cloudflare Pages and Cloudflare Access |
| **Files you edit** | `pages.tfvars`, then `zerotrust.tfvars` |
| **Layers** | `pages`, then `zerotrust` |
| **Prerequisite** | The account has a Zero Trust team name. See [Layer: zerotrust](Layer-Zero-Trust#before-the-first-apply-on-a-new-account-the-team-name) |
| **Pull requests** | Two. The second needs the first one's apply output |

Set `access_protection` in `pages.tfvars`, apply, then copy the `pages_access_applications` output into `zerotrust.tfvars`.

The `pages` layer has no Zero Trust permission. It only works out which hostnames need covering. Nothing is protected until the `zerotrust` change is applied.

## Why the custom domain is not enough

Every project also answers on its own hostnames:

- `<subdomain>`, for example `account-a-admin.pages.dev`, serves production.
- `*.<subdomain>` serves every branch and commit preview.

An Access application on `admin.example.com` covers neither. The wildcard does not match the bare `pages.dev` hostname either.

## Pick a level

| `access_protection` | Hostnames in the hand-over | Use for |
|---|---|---|
| `previews` (default) | `*.<subdomain>` | A public site whose unreleased branches should stay private |
| `all` | Every custom domain, `<subdomain>`, `*.<subdomain>` | An internal portal or admin site |
| `none` | Nothing | Only where previews are off. See [below](#turning-protection-off) |

```hcl
pages_projects = {
  admin_portal = {
    name              = "account-a-admin"
    access_protection = "all"

    custom_domains = [
      { hostname = "admin.example.com", zone_key = "primary" },
    ]
  }
}
```

## Steps

1. Set `access_protection` on the project in `pages.tfvars`, or leave it out for `previews`.
2. Open a pull request, merge, and approve the `<account>-pages-apply` job.
3. Open the `Terraform apply` step log of that job. Find `pages_access_applications` under `Outputs:`.
   It is not exported anywhere else.
4. Copy the entry into `access_applications` in `zerotrust.tfvars`, under the same key (`pages_<project key>`).
5. Add `policy_keys`. The output does not include them.
6. Open a second pull request for `zerotrust.tfvars`, merge, and approve its apply.

The entry you paste looks like this, with `policy_keys` added by you:

```hcl
access_applications = {
  pages_admin_portal = {
    name   = "Pages - account-a-admin"
    domain = "admin.example.com"
    extra_destinations = [
      { uri = "account-a-admin.pages.dev" },
      { uri = "*.account-a-admin.pages.dev" },
    ]

    policy_keys = ["platform_engineers_mfa"]
  }
}
```

Copy the hostnames from the output, not from the project `name`. If the name was taken on `pages.dev`, Cloudflare added a random suffix, and only the output has it.

## Keep the two files in step

The `zerotrust` entry is a copy. Nothing checks it against the `pages` output.

- Re-read the output after any apply that adds or removes a custom domain, or changes `access_protection`.
- A hostname added in `pages.tfvars` and not in `zerotrust.tfvars` is served without a login.

## Turning protection off

`access_protection = "none"` fails the plan while the project publishes previews. To use it:

- On a Git project, set `source.preview_deployment_setting = "none"`.
- A Direct Upload project always counts as publishing previews, because `wrangler pages deploy --branch=<anything>` makes one.

The only other way is `allow_unprotected_previews = true` in `deployment/layers/pages/defaults.auto.tfvars`. That affects every project in every account, so it needs its own pull request that says why.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `These projects publish preview deployments with access_protection = "none"` | Use `"previews"` or `"all"` and add the Access entry, or set `source.preview_deployment_setting = "none"`. |
| `access_protection must be one of: none, previews, all.` | Fix the spelling. |

## Related

- [Layer: Pages](Layer-Pages)
- [Add a Pages project](Pages-Add-a-Project)
- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
- [Troubleshooting](Troubleshooting)
