# Task: onboard a customer account

| | |
|---|---|
| **Product** | The platform itself |
| **Files you create** | `deployment/accounts/<name>/`, at least `account.tfvars` and `zones.tfvars` |
| **Layers** | All of them, for this account |
| **Also needs** | A repository admin, for the GitHub Environments and tokens |

Part of this is configuration, in a pull request. Part is administration, done by a
repository admin. The apply cannot run until both are done.

No workflow edit and no `.tf` edit. The pipeline finds accounts from the directory
tree.

## Configuration, in a pull request

1. Create `deployment/accounts/<name>/`. The directory name is the account name the
   pipeline and environments use.
2. Add `account.tfvars` with the Cloudflare account ID:

   ```hcl
   cloudflare_account_id = "0123456789abcdef0123456789abcdef"
   ```

   It is the 32 character hex string in the dashboard URL. It is not a secret.
3. Add `zones.tfvars`. Most zone-scoped layers have no default for `zones`, so every
   account needs this file.
4. Add only the other files the account uses. Copy them from `account_a` as a guide,
   then replace the example entries. Every other input has a default, so a missing
   file is simply not passed.
5. Add `tags.tfvars` too. Without it, resources carry only the `managed-by` and
   `layer` tags.

Do not copy `account_a` examples you do not mean. In particular:

- Example account members use `example.com` addresses, and inviting people should not
  happen by accident on a first apply.
- The example Access application points at a hostname the account does not own.
- The example WAN tunnels point at documentation addresses that belong to nobody.
- The example `gateway.tfvars` generates an inspection certificate and turns TLS
  decryption on in one go. On a real account that gives every user a certificate
  error until their devices trust the new root. The file's comments describe the
  two-step rollout.

Each file must assign variables from one layer only, and each variable must be
assigned in one file only. See
[Which file goes to which layer](How-a-Change-Reaches-Cloudflare#which-file-goes-to-which-layer).

## If the account already has resources

An account that has been used through the dashboard usually has some of these
already. Adopt them in the same pull request, or the first apply creates second
copies or fails on a name that is taken.

| Already in the dashboard | What to do |
|---|---|
| Gateway settings | Nothing extra. Setting `gateway_settings` adopts them. Read the first plan for fields it would clear |
| Gateway policies | Map each policy `name` to its rule ID in `gateway_policy_import_ids` |
| Custom device profiles | Map each key to its policy ID in `device_custom_profile_import_ids` |
| Turnstile widgets | Map each key to its sitekey in `turnstile_widget_import_ids` |
| Notification policies or webhooks | Map each key to its ID in `notification_policy_import_ids` or `notification_webhook_import_ids` |
| Pages projects | List them in `pages_project_import_keys`, their domains in `pages_domain_import_hostnames`, and the domains' CNAME record IDs in `pages_dns_record_import_ids` |
| AI gateways | List them in `ai_gateway_import_keys`, and routes in `ai_gateway_route_import_ids` |

Each variable goes in that layer's own file, such as `turnstile.tfvars`. The layer's
`imports.tf` has the API query that lists the existing IDs. See
[Adopting what already exists](How-a-Change-Reaches-Cloudflare#adopting-what-already-exists).

## Administration, before the apply

A repository admin does this. Full steps are on
[Platform administration](Platform-Administration).

| Step | How |
|---|---|
| Create `<name>-plan` | By hand, in Settings, then Environments. No reviewers, any branch |
| Create `<name>-<layer>-apply` for every layer, and `<name>-tags-apply` | Re-run `bootstrap-environments.sh` |
| Create the tokens | `bootstrap-account-tokens.sh` against the new account. It does not make the `bulk_redirects`, `lists` or `rules` tokens: make those by hand |
| Upload one `CLOUDFLARE_API_TOKEN` per environment | `gh secret set ... --env <environment>`, piping the value in |
| Set `TF_VAR_IDENTITY_PROVIDER_SECRETS` in `<name>-plan` | `{}` if the account has no OAuth-type identity provider. Without it every `zerotrust` plan fails |
| Set any other `TF_VAR_*` secret the account needs | In `<name>-plan`. See [Layer secrets](Platform-Administration#5-layer-secrets) |

Every layer is planned for every account, even layers with no file. So the account
needs every apply environment and token, not only the ones for files you added.

## Zero Trust needs a team name first

On an account that has never used Zero Trust, every `zerotrust` plan fails until a
team name exists. Set one in the dashboard before the first apply. See
[Layer: zerotrust](Layer-Zero-Trust#before-the-first-apply-on-a-new-account-the-team-name).

## The first apply

1. Merge the pull request.
2. Run `Terraform Apply` from `main` with `account` set to the new account name.
3. Approve each layer's apply as its tier comes up.

With `layer` = `all`, every layer waits for approval in turn. You can narrow `layer`
and apply one at a time instead. See
[Run a workflow by hand](Pipeline-Run-a-Workflow-Manually#terraform-apply).

## Then, per product

Work through the task pages once the account exists. Tier order matters only for a
manual `Terraform Plan`. The apply handles it for you.

| Tier | Start with |
|---|---|
| 1 | [Give somebody dashboard access](Account-Governance-Grant-Dashboard-Access) |
| 2 | [Add a zone](Zones-Add-a-Zone), then [delegate at your registrar](Zones-Add-a-Zone#then-delegate-at-your-registrar) |
| 2 | [Lists](Layer-Lists), [Gateway](Layer-Gateway), [Devices](Layer-Devices), [Device posture](Layer-Device-Posture), [Cloudflare WAN](WAN-Connect-a-Site), [D1](Layer-D1), [Turnstile](Layer-Turnstile), [AI Gateway](Layer-AI-Gateway), [Bulk Redirects](Layer-Bulk-Redirects) |
| 3 | [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record), [Add a WAF rule](WAF-Add-a-WAF-Rule), [Add an R2 bucket](R2-Add-a-Bucket), [Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access) |
| 3 | [Certificates](Layer-Certificates), [Load Balancing](Layer-Load-Balancing), [Logpush](Layer-Logpush), [Notifications](Layer-Notifications), [Origin Pulls](Layer-Origin-Pulls), [Pages](Layer-Pages), [Rules](Layer-Rules), [Tunnels](Layer-Tunnels), [Workers](Layer-Workers) |

## What the plan will refuse

| Message | What happened |
|---|---|
| `missing secret CLOUDFLARE_API_TOKEN (environment '<name>')` | That environment does not exist yet, or has no token. Administration, not configuration. |
| `Missing expression` on `<value for var.identity_provider_secrets>` | `TF_VAR_IDENTITY_PROVIDER_SECRETS` is not set in `<name>-plan`. Set it, to `{}` if there are none. |
| `no layer declares the variables in <file>` | CI's `config guards`: a file assigns a variable no layer declares. Fix the name, or delete the file. |
| `assigns variables from more than one layer` | One file mixes two layers' variables. Split it. |
| `<variable> is assigned in both <file> and <file>` | Two files set the same variable, for example an older `dns.tfvars` that assigns `zone_config` next to a `zone_config.tfvars`. Keep it in one file. |

## Related

- [Platform administration](Platform-Administration)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
