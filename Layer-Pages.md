# Layer: Pages

| | |
|---|---|
| **Product** | Cloudflare Pages |
| **File you edit** | `deployment/accounts/<account>/pages.tfvars` |
| **Layer folder** | `deployment/layers/pages` |
| **Tier/order** | Tier 3 of 3. Planned only after tier 2 (`zones`) has applied |
| **Depends on** | `zones`, but only for a custom domain with a `zone_key`. Hands over to `zerotrust` by hand |
| **Module(s)** | [`terraform-cloudflare-lz-pages-project`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-pages-project), pinned to `1.0.0`, once per project |
| **Apply environment** | `<account>-pages-apply`: `Cloudflare Pages:Edit` on the account, plus `Zone:Read` and `DNS:Edit` where a custom domain names a `zone_key`. Nothing in Zero Trust |
| **Secrets** | `TF_VAR_PAGES_PROJECT_SECRETS` in `<account>-plan`, only where a project lists `secret_names` |
| **State** | `<account>/pages.tfstate`. Holds every Pages secret value in plain text |

This layer declares Pages projects. It never deploys a site.

## Terraform sets up the project, the site's pipeline ships it

| Job | Who does it |
|---|---|
| Create the project and its `pages.dev` name | This layer |
| Git source, production branch, which branches get previews | This layer |
| Build command, output folder, root folder | This layer (Git projects only) |
| Env vars, secrets, bindings, compatibility date | This layer |
| Custom domains, and the proxied CNAME behind each | This layer |
| Build and publish a Git project | Cloudflare, on every push to the repository |
| Publish a Direct Upload project | The application's own pipeline, with `wrangler pages deploy` |
| Install Cloudflare's GitHub or GitLab app on the repository owner | A person, once. Terraform cannot do it |
| Put Cloudflare Access in front of the project | The `zerotrust` layer, from this layer's output |

A new project serves nothing until its first deployment lands.

## What this layer manages

- Pages projects, keyed by a logical key in `pages_projects`.
- The Git source and branch rules: production branch, preview setting, branch and path filters.
- Build settings for Git projects.
- Runtime configuration per environment (`production` and `preview`): env vars, secrets, KV, D1, R2, service and queue bindings.
- Custom domains, plus a proxied CNAME for each one that names a `zone_key`.
- The `pages_access_applications` output: the Access entries to copy into `zerotrust.tfvars`.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The zone itself | `zones` layer. See [Add a zone](Zones-Add-a-Zone) |
| Other DNS records | `dns` layer, `dns.tfvars`. Do not declare a Pages custom domain there as well: two layers would fight over one record. See [Layer: DNS](Layer-DNS) |
| Access applications and policies | `zerotrust.tfvars`. See [Protect a Pages project with Access](Pages-Protect-a-Project-with-Access) |
| KV namespaces, D1 databases, queues, Workers | The `workers` and `d1` layers. Paste their IDs here; this layer reads no other state |
| R2 buckets | `r2` layer, `r2.tfvars`. See [Layer: R2](Layer-R2) |
| Deployments | The site's own repository or pipeline |

## Inputs at a glance

Each project in `pages_projects` takes these. The full reference, including every nested field, is in `deployment/layers/pages/variables.tf`.

| Input | What it is for |
|---|---|
| `name` | Project name and requested `pages.dev` subdomain. Fixed at creation |
| `production_branch` | Optional. Defaults to `main` |
| `source` | Optional. Git repository and preview rules. Leave it out for Direct Upload |
| `build` | Optional. Build command, output folder, root folder, caching. Git projects only |
| `production` | Optional. Runtime settings, env vars, `secret_names` and bindings for production |
| `preview` | Optional. The same for previews. Inherits nothing from `production` |
| `custom_domains` | Optional. List of `{ hostname, zone_key }` served by production |
| `access_protection` | Optional. `none`, `previews` or `all`. Defaults to `previews` |

Three more inputs sit next to `pages_projects`, only for adopting what already exists. See [Adopting projects that already exist](#adopting-projects-that-already-exist).

| Input | What it is for |
|---|---|
| `pages_project_import_keys` | Keys from `pages_projects` whose project already exists at Cloudflare |
| `pages_domain_import_hostnames` | Project key to the custom domains already attached to it |
| `pages_dns_record_import_ids` | Project key to hostname to the ID of a CNAME that already exists |

Layer defaults, in `deployment/layers/pages/defaults.auto.tfvars`:

| Setting | Default | Effect |
|---|---|---|
| `default_production_branch` | `"main"` | Used when a project does not set `production_branch` |
| `default_preview_deployment_setting` | `"all"` | Every pushed branch gets a preview |
| `default_access_protection` | `"previews"` | Previews go into the Access hand-over unless a project says otherwise |
| `allow_unprotected_previews` | `false` | Previews with `access_protection = "none"` fail the plan |
| `allow_unmanaged_pages_hostnames` | `false` | A custom domain with no `zone_key` fails the plan |
| `allow_credential_like_plain_env_vars` | `false` | A plain env var named like a credential fails the plan |

Change a default only on its own pull request that says why.

## Two things that are permanent

- The key in `pages_projects` is the state address. Renaming it destroys the project and every deployment.
- `name` is fixed at creation. Changing it replaces the project and issues a new `pages.dev` hostname.

## Outputs

Read these in the `Terraform apply` step log of the `<account>-pages-apply` job.

| Output | What it tells you |
|---|---|
| `pages_projects` | Each project's real `subdomain`. It differs from `name` if somebody else already had that name on `pages.dev` |
| `pages_custom_domains` | Each custom domain's status. Anything but `active` some minutes after apply usually means a missing or unproxied CNAME |
| `pages_access_applications` | Entries to copy into `zerotrust.tfvars` |

## Guardrails

### Layer checks

| Message starts with | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | Use a key from `zones.tfvars`. |
| `A custom domain is not inside the zone it references` | The hostname must be the zone's domain or end in `.<zone domain>`. |
| `These custom domains name no zone_key` | Add the `zone_key`. Only if the CNAME really is managed elsewhere, set `allow_unmanaged_pages_hostnames = true` on its own pull request. |
| `Two projects request the same name` | Give each project a different `name`. |
| `These hostnames are a custom domain of more than one project` | Keep each hostname on one project only. |
| `These projects publish preview deployments with access_protection = "none"` | Set `access_protection = "previews"` or `"all"` and add the Access entry, or set `source.preview_deployment_setting = "none"`. |
| `These secret_names have no value in TF_VAR_pages_project_secrets` | Add the value to `TF_VAR_PAGES_PROJECT_SECRETS` in the `<account>-plan` environment. |
| `TF_VAR_pages_project_secrets holds values no project declares` | Add the name to that environment's `secret_names`, or remove the value. |
| `These secrets use a prefix that front-end frameworks inline into the browser bundle` | Rename it without `VITE_`, `NEXT_PUBLIC_`, `PUBLIC_` and similar. There is no override. |
| `These plain env vars look like credentials` | Move it to `secret_names`. If it is not a secret, set `allow_credential_like_plain_env_vars = true` on its own pull request. |
| `pages_projects keys must be lowercase alphanumeric with underscores` | Use a key like `docs_site`. |
| `access_protection must be one of: none, previews, all.` | Fix the spelling. |
| `Every pages_project_import_keys entry must be a key in pages_projects` | Add the project to `pages_projects` under that key first. |
| `Every pages_domain_import_hostnames entry must name a key in pages_projects and hostnames listed in that project's custom_domains` | Add the hostname to the project's `custom_domains`, or fix the key. |
| `Every pages_dns_record_import_ids entry must name a key in pages_projects and a hostname in that project's custom_domains that has a zone_key` | Only a domain with a `zone_key` gets a record from this layer. Add the `zone_key`, or drop the entry. |
| `pages_dns_record_import_ids values must be DNS record IDs (32 hexadecimal characters)` | Copy the record `id` from `GET /zones/<zone_id>/dns_records?name=<hostname>`. |

### Module checks

| Message starts with | Fix |
|---|---|
| `name must be 1-58 characters of lowercase letters, digits and hyphens` | It becomes a DNS label. No underscores, no leading or trailing hyphen. |
| `git_source.type must be github or gitlab.` | Set `source.type` to `github` or `gitlab`. |
| `preview_branch_includes and preview_branch_excludes are only read when preview_deployment_setting = "custom"` | Set `preview_deployment_setting = "custom"`, or remove the branch lists. |
| `compatibility_date must be YYYY-MM-DD.` | Write the date as `2026-09-01`. |
| `placement_mode must be "smart"` | Use `"smart"` or leave it out. |
| `Variable and binding names must be valid JavaScript identifiers` | Letters, digits and underscores, not starting with a digit. |
| `These names are declared as both a plain env var and a secret` | Keep the secret, remove the plain entry. |
| `These names are used by more than one binding in the same environment` | Give each binding its own name. |
| `Each custom_domains[*].hostname must be a fully qualified, lowercase ASCII hostname` | No scheme, port, path, wildcard or capitals. |
| `custom_domains[*].hostname must be unique within a project.` | Remove the duplicate. |

## Adopting projects that already exist

A project name is unique per account, so a project made in the dashboard makes the
apply fail. Adopt it instead, in the same `pages.tfvars`. Never in
`deployment/layers/pages/imports.tf`: every account runs that file.

```hcl
pages_project_import_keys = ["docs_site"]

pages_domain_import_hostnames = {
  docs_site = ["docs.example.com"]
}

pages_dns_record_import_ids = {
  docs_site = {
    "docs.example.com" = "00000000000000000000000000000000"
  }
}
```

1. List the account's projects with the API query in the comments of `imports.tf`. It needs a read token.
2. Add each one to `pages_projects` with the same `name`. The import uses that `name` as the project's ID, so a different name would import one project and then replace it.
3. Add its key to `pages_project_import_keys`.
4. For each custom domain already attached, add the hostname under the project key in `pages_domain_import_hostnames`.
5. For each of those with a `zone_key` whose CNAME already exists, add the record ID in `pages_dns_record_import_ids`. Skip this and the apply tries to create a second record, which the API refuses.
6. Open a pull request. Read the plan line by line: a binding or env var added in the dashboard shows up as a removal.
7. After the apply, remove the entries on a follow-up pull request. An entry left in place does nothing.

A project with secret env vars cannot be imported: the API never returns the
value. Remove the secrets in the dashboard, import, then let this layer set them
again from `TF_VAR_PAGES_PROJECT_SECRETS`. The site runs without the secret in
between, so schedule it.

## Known gaps

- After the first apply, the API may fill in `production` or `preview` fields you left unset. That shows as drift. Pin the field in `pages.tfvars` if it does.
- Unicode (IDN) custom domains are rejected. On an IDN zone, a custom domain needs `allow_unmanaged_pages_hostnames` and a CNAME managed elsewhere.
- Not exposed yet: web analytics token, Durable Object, Hyperdrive, AI, Vectorize and mTLS bindings, Analytics Engine datasets, browser bindings, limits, usage model and build image version.

## Related

- [Add a Pages project](Pages-Add-a-Project)
- [Protect a Pages project with Access](Pages-Protect-a-Project-with-Access)
- [Add env vars, secrets and bindings to a Pages project](Pages-Add-Variables-Secrets-and-Bindings)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
- The `## Pages` section of `deployment/README.md` in `cflz-management`
