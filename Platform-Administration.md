# For platform administrators

One-time setup, not part of a normal change. You need repository admin rights.

The full reference, with every token scope and the security trade-offs, is in
[VARIABLES_AND_SECRETS.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/VARIABLES_AND_SECRETS.md)
and [the workflows README](https://github.com/CloudflareLandingZone/cflz-management/blob/main/.github/workflows/README.md).
This page is the checklist.

## 1. State bucket

1. Create a private R2 bucket for Terraform state. No public access, no public bucket
   URL, no custom domain.
2. Create an R2 API token with Object Read & Write on that bucket only.

State holds secrets in plain text, so treat the bucket as a secret store. R2 has no
object versioning: take periodic copies if state loss would be expensive.

Nothing else needs creating. The first apply for each account and layer writes its
own state object, `<account>/<layer>.tfstate`.

## 2. Repository variables and secrets

Settings, then Secrets and variables, then Actions.

| Name | Kind | Value |
|---|---|---|
| `TF_BACKEND_BUCKET` | Variable | The state bucket name |
| `TF_BACKEND_ENDPOINT` | Variable | `https://<state-account-id>.r2.cloudflarestorage.com` |
| `R2_ACCESS_KEY_ID` | Secret | The R2 token's access key ID |
| `R2_SECRET_ACCESS_KEY` | Secret | Its secret |
| `DRIFT_ISSUE_ASSIGNEES` | Variable, optional | GitHub logins assigned to the drift issue |
| `DRIFT_ISSUE_MENTION` | Variable, optional | A user or team mention for the drift issue |
| `MODULES_APP_ID` | Variable, private module forks only | The modules-reader GitHub App ID |
| `MODULES_APP_PRIVATE_KEY` | Secret, private module forks only | That App's private key, the whole `.pem` |

Leave the two `MODULES_APP_*` settings unset unless you use private module forks.
Every layer takes its modules from the public Terraform Registry, so the
`modules-auth` action skips itself and no workflow asks for them.

If you point the layers at private forks:

1. Create the modules-reader GitHub App, as the
   [workflows README](https://github.com/CloudflareLandingZone/cflz-management/blob/main/.github/workflows/README.md#reading-the-private-modules-repository)
   describes.
2. Set both settings above.
3. Set the `repository` input's default in `.github/actions/modules-auth/action.yml`
   to the fork names, comma-separated. No workflow passes it, so the default is what
   every job uses.

From then on `modules-auth` checks the two settings before `terraform init`. A
missing one fails the run with `variable MODULES_APP_ID is empty or not set` or
`secret MODULES_APP_PRIVATE_KEY is empty or not set`.

## 3. Environments

Settings, then Environments. Per account you need one plan environment, one apply
environment per layer, and one for the resource tags job.

| Environment | Reviewers | Deployment branches | Made by |
|---|---|---|---|
| `<account>-plan` | None | Any, so plans run from feature branches | You, by hand |
| `<account>-<layer>-apply`, one per layer | Required | `main` only | `bootstrap-environments.sh` |
| `<account>-tags-apply` | None | `main` only | `bootstrap-environments.sh` |

Run the script on your own machine with `gh` signed in:

```bash
REVIEWER_TEAMS="cf-admins" bash .github/scripts/bootstrap-environments.sh
```

- It reads accounts and layers from the tree, so re-run it after adding either.
- `PREVENT_SELF_REVIEW` defaults to `true`. That needs a second reviewer, or nobody can
  approve.
- `DRY_RUN=1` prints what it would change. `ONLY_LAYER=<layer>` limits it to one layer.
- It never sets a token. It prints the commands to set them at the end.

`Terraform State Unlock` and `Terraform State Forget` borrow the apply environments
for their reviewer gate. They need nothing extra.

## 4. Cloudflare API tokens

Every environment holds its own `CLOUDFLARE_API_TOKEN`, scoped to one account and one
layer. Never reuse a token across two environments.

`bootstrap-account-tokens.sh` creates most of them as account-owned tokens and writes
them to a CSV. It needs a user token with `Account API Tokens:Edit`, which you delete
afterwards. Upload each token, then delete the CSV.

| Environment | Token |
|---|---|
| `<account>-plan` | Bootstrap: `terraform-plan`, every Read group |
| `<account>-tags-apply` | Bootstrap: `terraform-tags-apply` |
| Every other `<account>-<layer>-apply` | Bootstrap: `terraform-<layer>-apply`. The names drop the underscore, for example `terraform-loadbalancing-apply`, and `zones` uses `terraform-zone-apply` |
| `<account>-bulk_redirects-apply` | **By hand.** Not created by the script |
| `<account>-lists-apply` | **By hand.** Not created by the script |
| `<account>-rules-apply` | **By hand.** Not created by the script |

The bootstrap tokens do not match the minimum scopes exactly. Several are broader, and
two fall short:

- `terraform-waf-apply` has no `Zone:Read`.
- `terraform-workers-apply` has no `Zone:Read` or `DNS:Edit`. A Worker custom domain
  needs `DNS:Edit`.

Run the script with `DRY_RUN=1` to see exactly what each token gets. The minimum
scope for each environment is in
[VARIABLES_AND_SECRETS.md section 4](https://github.com/CloudflareLandingZone/cflz-management/blob/main/VARIABLES_AND_SECRETS.md#4-cloudflare_api_token---one-per-environment).

Pipe a token in, or type it at the prompt. Never pass it as an argument:

```bash
gh secret set CLOUDFLARE_API_TOKEN --repo <owner/repo> --env <account>-waf-apply
```

A stray space or newline makes Cloudflare reject the token with 6003/6111. Every run
checks the token's shape before `terraform init`.

## 5. Layer secrets

Eight layers take a `TF_VAR_*` secret besides their token. They all go in the
`<account>-plan` environment, not the apply one: the plan reads them, and the apply
reuses the saved plan.

| Secret | Layer | Needed when |
|---|---|---|
| `TF_VAR_IDENTITY_PROVIDER_SECRETS` | `zerotrust` | **Always.** Set it to `{}` if the account has no OAuth-type identity provider |
| `TF_VAR_CUSTOM_CERTIFICATES` | `certificates` | A zone uploads a custom certificate |
| `TF_VAR_DEVICE_POSTURE_INTEGRATION_SECRETS` | `device_posture` | An MDM or EDR integration is declared |
| `TF_VAR_LOGPUSH_DESTINATION_SECRETS` | `logpush` | A destination URI carries a credential |
| `TF_VAR_LOGPUSH_OWNERSHIP_CHALLENGES` | `logpush` | A destination asks for an ownership challenge |
| `TF_VAR_NOTIFICATION_WEBHOOK_SECRETS` | `notifications` | A webhook URL is a credential, or a receiver checks `cf-webhook-auth` |
| `TF_VAR_ORIGIN_PULL_CERTIFICATES` | `origin_pulls` | A zone uploads its own client certificate |
| `TF_VAR_PAGES_PROJECT_SECRETS` | `pages` | A project lists `secret_names` |
| `TF_VAR_WAN_IPSEC_TUNNEL_PSKS` | `wan` | Optional. Without it Cloudflare generates each PSK |
| `TF_VAR_WAN_BGP_MD5_KEYS` | `wan` | Optional. Only for a tunnel that sets `bgp_customer_asn` |

Without `TF_VAR_IDENTITY_PROVIDER_SECRETS`, every `zerotrust` plan fails with
`Missing expression`.

The plan environment has no reviewer, so anyone who can dispatch a plan can reach
these. Every value also lands in the saved plan and in that layer's state.

## 6. Required checks on `main`

Make these the required status checks, from
[CONTRIBUTING.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/CONTRIBUTING.md):

- `terraform fmt`
- `tflint`
- `terraform validate`
- `terraform plan (offline)`
- `config guards`
- `API rate limiter`
- `betterleaks & token guard`

Do not require `plan complete`. It belongs to `Terraform Plan`, which never runs on a
pull request.

## Where to go next

| Document | For |
|---|---|
| [VARIABLES_AND_SECRETS.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/VARIABLES_AND_SECRETS.md) | Every variable, secret and environment, and the minimum token scopes |
| [Workflows README](https://github.com/CloudflareLandingZone/cflz-management/blob/main/.github/workflows/README.md) | The pipeline, rate limiting, remote state, drift detection, security notes |
| [deployment/README.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/deployment/README.md) | How layers and accounts fit together, and why |
| [CONTRIBUTING.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/CONTRIBUTING.md) | Changing the Terraform itself rather than a customer's configuration |

Looking for what an input does or what values it accepts? Read the `description` and
`validation` blocks in the relevant layer's `variables.tf`, or the module's.

## Related

- [Onboard a customer account](Accounts-Onboard-a-Customer-Account): the per-account
  half of this
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
