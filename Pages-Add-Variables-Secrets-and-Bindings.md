# Task: add env vars, secrets and bindings to a Pages project

| | |
|---|---|
| **Product** | Cloudflare Pages |
| **File you edit** | `deployment/accounts/<account>/pages.tfvars` |
| **Layer** | `pages` (tier 3) |
| **Secrets** | `TF_VAR_PAGES_PROJECT_SECRETS` in the `<account>-plan` GitHub environment, never the file |
| **Prerequisite** | The project exists in `pages.tfvars`. See [Add a Pages project](Pages-Add-a-Project) |

Add values under the project's `production` block, its `preview` block, or both. Then open a pull request.

Previews inherit nothing from production. A preview is built from any branch, so give it only what it needs.

```hcl
pages_projects = {
  admin_portal = {
    name = "account-a-admin"

    production = {
      compatibility_date = "2026-09-01"

      env_vars = {
        SITE_URL = "https://admin.example.com"
      }

      secret_names = ["SESSION_SECRET"]

      kv_namespaces = {
        CONFIG = "00000000000000000000000000000000"
      }
      services = {
        TELEMETRY = { service = "account-a-telemetry" }
      }
    }

    preview = {
      compatibility_date = "2026-09-01"
    }
  }
}
```

## Plain env vars

Use `env_vars` for values that are not secret.

- Anyone with the dashboard, the API or this layer's plan can read them.
- The build reads them too. A framework prefix such as `PUBLIC_` or `VITE_` puts the value in the browser JavaScript. That is fine for a public URL, never for a credential.

## Secrets

A secret is two halves: its name in the file, its value in GitHub.

1. Add the name to `secret_names` in the right environment block.
2. Add the value to the `TF_VAR_PAGES_PROJECT_SECRETS` secret in the `<account>-plan` GitHub environment.
   It is one JSON object for every project in the account, keyed by project key, then `production` or `preview`, then name:

   ```
   {"admin_portal":{"production":{"SESSION_SECRET":"<value>"}}}
   ```

3. GitHub never shows a saved secret again, so re-enter the whole object, including the values already in it.
4. Open the pull request and read the plan.
5. Merge, run `Terraform Apply`, and approve it.

Plan and apply in the right order:

- Value set before the pull request merges: other `pages` plans for that account fail with `holds values no project declares` until it merges. Merge promptly.
- Value set after the pull request opens: its plan fails with `have no value`. Set the value and re-run the plan. See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).

The plan, not the apply, reads this secret. That is why it lives in the `-plan` environment.

### What a secret does not protect against

- The value is in this layer's Terraform state and saved plan in plain text. Cloudflare hides it, Terraform does not.
- A secret is only secret at runtime. Read it from a Pages Function, never into a build step that bundles it.

## Bindings

Bindings take IDs from other layers. This layer reads no other state, so copy them by hand from that layer's outputs.

| Input | Map of binding name to |
|---|---|
| `kv_namespaces` | KV namespace ID |
| `d1_databases` | D1 database UUID |
| `r2_buckets` | `{ name, jurisdiction }`, `jurisdiction` optional |
| `services` | `{ service, environment, entrypoint }`, only `service` required |
| `queue_producers` | Queue name |

Every name, across env vars, secrets and bindings in one environment, must be unique. A Function reads each one as `env.<NAME>`.

## Runtime settings

| Input | What it does |
|---|---|
| `compatibility_date` | Pages Functions runtime date, `YYYY-MM-DD` |
| `compatibility_flags` | Runtime flags |
| `always_use_latest_compatibility_date` | Track the latest date |
| `fail_open` | Serve static files when a Function fails. Leave it off for a site behind a Function-based login check |
| `placement_mode` | `"smart"` to run Functions near their backend |

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `These secret_names have no value in TF_VAR_pages_project_secrets` | Add the value to `TF_VAR_PAGES_PROJECT_SECRETS` in the `<account>-plan` environment, then re-run the plan. |
| `TF_VAR_pages_project_secrets holds values no project declares` | Add the name to that environment's `secret_names`, or remove the value. Check the project key and `production` or `preview`. |
| `These secrets use a prefix that front-end frameworks inline into the browser bundle` | Rename the secret without `VITE_`, `NEXT_PUBLIC_`, `PUBLIC_`, `REACT_APP_`, `GATSBY_`, `NUXT_PUBLIC_`, `EXPO_PUBLIC_`, `VUE_APP_` or `STORYBOOK_`. There is no override. |
| `These plain env vars look like credentials` | The name contains `SECRET`, `TOKEN`, `PASSWORD`, `PASSWD`, `API_KEY`, `PRIVATE_KEY` or `CREDENTIAL`, in any case. Move it to `secret_names`. |
| `These names are declared as both a plain env var and a secret` | Keep the secret, remove the plain entry. |
| `These names are used by more than one binding in the same environment` | Rename one of them. |
| `Variable and binding names must be valid JavaScript identifiers` | Letters, digits and underscores, not starting with a digit. |
| `compatibility_date must be YYYY-MM-DD.` | Write it as `2026-09-01`. |
| `placement_mode must be "smart"` | Use `"smart"` or leave it out. |

## Removing a secret

Remove the name from `secret_names` and the value from `TF_VAR_PAGES_PROJECT_SECRETS` together. Either half on its own fails the plan.

## Related

- [Layer: Pages](Layer-Pages)
- [Add a Pages project](Pages-Add-a-Project)
- [Add an R2 bucket](R2-Add-a-Bucket)
- [Troubleshooting](Troubleshooting)
- `VARIABLES_AND_SECRETS.md` in `cflz-management`, section 5
