# Task: add a Pages project

| | |
|---|---|
| **Product** | Cloudflare Pages |
| **File you edit** | `deployment/accounts/<account>/pages.tfvars` |
| **Layer** | `pages` (tier 3) |
| **Prerequisite** | For a custom domain, the zone already exists in `zones.tfvars` |
| **Follow-up** | An Access entry in `zerotrust.tfvars`, unless `access_protection = "none"` |

Add an entry under `pages_projects`, then open a pull request.

This creates the project. It does not deploy anything. See [what Terraform does and does not do](Layer-Pages#terraform-sets-up-the-project-the-sites-pipeline-ships-it).

## Pick the kind of project first

| Kind | Set `source`? | Where builds come from |
|---|---|---|
| Git | Yes | Cloudflare builds on every push to the repository |
| Direct Upload | No | The application's own pipeline runs `wrangler pages deploy` |

Moving between the two, or to another repository, is not changed in place by Cloudflare. Choose before the first apply.

## A Git project with a custom domain

```hcl
pages_projects = {
  docs_site = {
    name = "account-a-docs"

    source = {
      type      = "github"
      owner     = "example-org"
      repo_name = "docs"
    }

    build = {
      build_command   = "npm run build"
      destination_dir = "dist"
    }

    custom_domains = [
      { hostname = "docs.example.com", zone_key = "primary" },
    ]
  }
}
```

## A Direct Upload project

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

No `source` and no `build`. The `build` block is ignored for Direct Upload anyway.

## Steps

1. For a Git project, check Cloudflare's GitHub or GitLab app is installed on the repository owner with access to the repository.
   Terraform cannot install it, and creating the project fails without it.
2. Check the project does not already exist in the dashboard.
   A project name is unique per account, so the apply fails after you approved it. To adopt an existing project, list it in `pages_project_import_keys` in the same `pages.tfvars`. See [Adopting projects that already exist](Layer-Pages#adopting-projects-that-already-exist).
3. Pick the key and `name`. Both are permanent.
   The key is the state address, and `name` becomes `<name>.pages.dev`. Renaming either destroys the project and every deployment.
4. Add the entry to `pages.tfvars`. Leave out `production_branch` to use `main`.
5. For each custom domain, set `zone_key` to a key from `zones.tfvars`.
   This layer then writes the proxied CNAME. Do not add the same hostname to `dns.tfvars`.
6. Open a pull request and read the plan.
   When it changes, the `terraform_data.preflight` resource lists each project's `access_protection`. That is what you will carry to `zerotrust` later.
7. Merge and approve the `<account>-pages-apply` job.
8. Open the `Terraform apply` step log of that job and read the outputs:
   - `pages_projects`: the real `subdomain`. It has a random suffix if the name was taken on `pages.dev`.
   - `pages_custom_domains`: each domain's `status`. Expect `active` after a few minutes.
9. Unless the project has `access_protection = "none"`, copy its entry from `pages_access_applications` into `zerotrust.tfvars`.
   See [Protect a Pages project with Access](Pages-Protect-a-Project-with-Access). Until that applies, previews are public.
10. Ship the first deployment.
    For Git, push to the production branch. For Direct Upload, run `wrangler pages deploy` from the application's pipeline.

## Only some branches should get a preview

The default is a preview for every pushed branch. To limit it:

```hcl
source = {
  type                       = "github"
  owner                      = "example-org"
  repo_name                  = "docs"
  preview_deployment_setting = "custom"
  preview_branch_includes    = ["release/*", "docs/*"]
}
```

Branch lists only work with `"custom"`. Set `preview_deployment_setting = "none"` to turn previews off.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | Use a key from `zones.tfvars`. |
| `A custom domain is not inside the zone it references` | The hostname must sit under that zone's domain. |
| `These custom domains name no zone_key` | Add the `zone_key`. |
| `Two projects request the same name` | Give each project its own `name`. |
| `These hostnames are a custom domain of more than one project` | One hostname, one project. |
| `These projects publish preview deployments with access_protection = "none"` | Use `"previews"` or `"all"`, or turn previews off with `preview_deployment_setting = "none"`. A Direct Upload project always counts as publishing previews. |
| `name must be 1-58 characters of lowercase letters, digits and hyphens` | No underscores, capitals or leading or trailing hyphen. |
| `preview_branch_includes and preview_branch_excludes are only read when preview_deployment_setting = "custom"` | Set `"custom"`, or remove the branch lists. |
| `pages_projects keys must be lowercase alphanumeric with underscores` | Use a key like `docs_site`. |

## When the custom domain stays at pending

`pending` some minutes after apply usually means the CNAME is missing or not proxied.

- Check the domain has a `zone_key`. Without one, nothing creates the record.
- Check nobody also declared the hostname in `dns.tfvars`.

## Related

- [Layer: Pages](Layer-Pages)
- [Protect a Pages project with Access](Pages-Protect-a-Project-with-Access)
- [Add env vars, secrets and bindings to a Pages project](Pages-Add-Variables-Secrets-and-Bindings)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
