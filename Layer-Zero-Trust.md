# Layer: zerotrust

| | |
|---|---|
| **Product** | Cloudflare Zero Trust: Access |
| **File you edit** | `deployment/accounts/<account>/zerotrust.tfvars` (resource tags in `tags.tfvars`) |
| **Layer folder** | `deployment/layers/zerotrust/` |
| **Tier / order** | Tier 3, declared in its own `tier.tf`. Applies after `zones` and `device_posture` (tier 2) |
| **Depends on** | A Zero Trust organisation created once by hand. A proxied DNS record for each public hostname (`dns` layer) |
| **Module** | [`terraform-cloudflare-lz-zerotrust`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-zerotrust), version `1.0.0`, plus a local `modules/schema` that types groups and policies |
| **Apply environment** | `<account>-zerotrust-apply`, token `terraform-zerotrust-apply` |
| **Secrets** | `TF_VAR_IDENTITY_PROVIDER_SECRETS` in `<account>-plan`. Always set it, to `{}` if there is nothing in it |

This layer decides who reaches internal applications through Cloudflare Access.

Read every plan from it as carefully as an
[account governance](Account-Governance-Grant-Dashboard-Access) plan. A destroy
here can lock people out of a system they use every day.

## What this layer manages

- The Zero Trust organisation: team name, display name, session lengths, seat
  expiry, dashboard lock, login page branding.
- Identity providers: the login methods Access offers.
- Service tokens: credentials for machines that call an application.
- Access groups: reusable audiences, such as "Platform Engineers".
- Access policies: a decision (`allow`, `deny`, `non_identity`) plus the rules
  it rests on. Reusable across applications.
- Access applications: a hostname (or private destination) and the ordered list
  of policies that protect it.

One account is one Zero Trust organisation, so there is one module call per
account.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The DNS record for an application's hostname | `dns` layer, see [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record) |
| Device posture checks | `device_posture` layer, see [Layer: device posture](Layer-Device-Posture). You copy the rule ID into `device_posture_ids` here |
| WARP client settings and split tunnels | `devices` layer, see [Layer: devices](Layer-Devices) |
| Tunnels and private network routes | `tunnels` layer, see [Layer: tunnels](Layer-Tunnels) |
| Gateway policies | `gateway` layer, see [Layer: gateway](Layer-Gateway) |
| Pages projects | `pages` layer, see [Layer: Pages](Layer-Pages). It outputs Access entries that you copy into `zerotrust.tfvars` |
| Who can sign in to the Cloudflare dashboard | `account_governance`, see [Give somebody dashboard access](Account-Governance-Grant-Dashboard-Access) |
| Choosing the team name for the first time | Nobody. Done once, by hand. See below |

A tunnel hostname is open to the internet unless an Access application here
covers it. The `tunnels` layer cannot check that for you.

## Before the first apply on a new account: the team name

Terraform cannot create a Zero Trust organisation. It can only adopt and update
one that exists. On an account that has never used Zero Trust, every plan of
this layer fails while reading the organisation.

1. In the Cloudflare dashboard, open Zero Trust, then Settings, then Custom
   Pages. Cloudflare asks for a team name the first time.
2. Set it in `zerotrust.tfvars`:

   ```hcl
   zero_trust_team_name         = "acme"
   zero_trust_organization_name = "Acme Internal Applications"
   ```

3. Open the pull request.

Leave `zero_trust_team_name` out and the layer adopts whatever team name the
account already has. Use that when taking over an account somebody set up by
hand.

The first apply overwrites the dashboard's session, seat and login settings
with this layer's values.

### Renaming the team is refused

A rename changes `<team>.cloudflareaccess.com`. Every Access URL changes, every
WARP device has to re-enrol, and the old name is free for anybody to claim.

If the rename is deliberate: set `allow_team_name_change = true` in
`deployment/layers/zerotrust/defaults.auto.tfvars`, apply, then set it back.

## Keys and names

Every entry has a key (the map key) and a `name`.

- The **key** is a handle. Other entries refer to it: a policy names groups by
  key, an application names policies by key.
- The **name** is the identity at Cloudflare. Changing a `name` destroys and
  recreates the object.

Renaming an identity provider signs everybody out of it. Renaming a service
token issues a new secret and breaks every caller.

## Inputs at a glance

You set these in `zerotrust.tfvars`:

| Input | What it is for |
|---|---|
| `zero_trust_team_name` | The `acme` in `acme.cloudflareaccess.com`. Leave out to adopt the existing one |
| `zero_trust_organization_name` | Display name on the login page. Defaults to the team name |
| `identity_providers` | Login methods. See [Add an identity provider](Zero-Trust-Add-an-Identity-Provider) |
| `service_tokens` | Machine credentials. See [Create a service token](Zero-Trust-Create-a-Service-Token) |
| `access_groups` | Reusable audiences, with `include`, `exclude` and `require` rule sets |
| `access_policies` | A `decision` plus rule sets. Also approval, purpose justification, isolation, session length |
| `access_applications` | What Access protects: `domain`, `extra_destinations`, ordered `policy_keys`, cookie and login settings |
| `login_design` | Login page colours, header, footer and logo |

Resource tags for applications go in `tags.tfvars`, under `access_applications`.
These are not the same as `access_applications[*].tags`, which group
applications in the Zero Trust dashboard.

For every nested attribute, read the descriptions in
`deployment/layers/zerotrust/variables.tf`. Groups and policies are typed in
`deployment/layers/zerotrust/modules/schema/variables.tf`.

## Platform defaults

Set in `deployment/layers/zerotrust/defaults.auto.tfvars`. An account can
override one in `zerotrust.tfvars`, but review that as a policy exception.

| Setting | Default | Effect |
|---|---|---|
| `default_session_duration` | `"24h"` | Session length when an application or policy sets none |
| `default_warp_auth_session_duration` | `"24h"` | The same, for WARP authentication |
| `user_seat_expiration_inactive_time` | `"730h"` | Frees the seat of a user who has not logged in. Cloudflare's minimum |
| `default_service_token_duration` | `"8760h"` | One year, for a token that sets no `duration` |
| `restricted_policy_decisions` | `["bypass"]` | A policy using one of these fails the plan |
| `allowed_email_domains` | `[]` | When set, `include` rules may only admit these domains. Empty allows any |
| `lock_dashboard_to_read_only` | `false` | Turn on once the account is steady, so this repository is the only way to change Access |
| `auto_redirect_to_identity` | `false` | Skip the login method chooser |
| `allow_authenticate_via_warp` | `false` | Let a WARP device stand in for a browser login |
| `allow_team_name_change` | `false` | Refuse a team rename |

## Outputs

Read them at the end of the `Terraform apply` step in the
`<account>-zerotrust-apply` job log.

| Output | Use it for |
|---|---|
| `team_domain`, `team_name` | Login URL, and the value WARP clients enrol with |
| `access_applications` | Each application's ID and AUD tag. An origin checks the `Cf-Access-Jwt-Assertion` header against the AUD |
| `service_token_client_ids` | The `CF-Access-Client-Id` a caller sends. Not a secret on its own |
| `service_token_expires_at` | When each token expires. Check this first when a machine caller stops working |
| `identity_providers`, `access_groups`, `access_policies` | IDs, for anything that must refer to them by ID |

## State holds live credentials

This layer's state holds every service token secret and every identity provider
client secret in plain text. A saved plan file does too.

Treat a leak of either as a credential compromise. Rotate every secret in it.

## Guardrails

Messages from `preflight.tf`, `variables.tf`, the local schema module and the
module. The task pages list the ones you will meet most.

| Message starts with | Fix |
|---|---|
| `Account ... has no Zero Trust team name, and none was configured` | Create the team name by hand once. See [the team name](#before-the-first-apply-on-a-new-account-the-team-name) |
| `zero_trust_team_name is "..." but account ... already uses "..."` | Correct the typo. For a real rename, see [Renaming the team is refused](#renaming-the-team-is-refused) |
| `zero_trust_team_name must be 1-63 characters` | Lower-case letters, digits and hyphens only |
| `group_keys does not match any entry in var.access_groups` | Fix the key. The message lists the valid ones |
| `service_token_keys does not match any entry in var.service_tokens` | Fix the key, or use `service_token_ids` for a token managed elsewhere |
| `An identity provider key matches no entry in var.identity_providers` | Fix the key, or use the matching `*_id` field |
| `policy_keys does not match any entry in var.access_policies` | Fix the key, or use `policy_ids` for a policy managed elsewhere |
| `These rules set both identity_provider_key and identity_provider_id, or neither` | Give exactly one of the two |
| `A restricted policy decision was requested` | Do not use `bypass`. Allowing it is a platform change on its own pull request |
| `An access_policies[*] entry combines decision = "bypass" with include.everyone` | Refused even if `bypass` is allowed. Name the IPs, tokens or countries the bypass is for |
| `An Access rule admits an email address or domain outside the permitted domains` | Use an address in `allowed_email_domains`. Only `include` is checked |
| `These identity providers authenticate against an OAuth application but have no entry` | Add the secret to `TF_VAR_IDENTITY_PROVIDER_SECRETS` in `<account>-plan` |
| `identity_provider_secrets holds entries for keys that are not in var.identity_providers` | Remove the stale secret from the environment, or fix the misspelt key |
| `Missing expression` on `<value for var.identity_provider_secrets>` | `TF_VAR_IDENTITY_PROVIDER_SECRETS` is not set in `<account>-plan`. Set it, to `{}` if empty |
| `access_groups[*] rules must not use group_keys` | Use `group_ids` for a group managed elsewhere, or merge the two rule sets |
| `These rule sets name no conditions at all` | Give the `include`, `exclude` or `require` a condition, or remove it |
| `Each access_applications entry must attach at least one policy` | Add a key to `policy_keys` |
| `Every policy attached to these applications refuses the request` | Attach an `allow` or `non_identity` policy |
| `An access_applications[*] entry attaches the same policy twice` | Remove the duplicate from `policy_keys` |
| `An access_applications[*].extra_destinations list names the same destination twice` | Remove it. `domain` is added for you, so do not restate it |
| `An access_policies[*] entry sets approval_required without any approval_groups` | Add `approval_groups`, or remove `approval_required` |
| `Each access_policies[*].decision must be` | Use `allow`, `deny` or `non_identity` |
| `... keys must be lowercase alphanumeric with underscores` | Rename the key, for example `platform_engineers` |
| `Two ... entries share a name` | Give each entry its own `name`. Names are compared lower-cased |
| `resource_tags in accounts/<account>/tags.tfvars` | Fix the tag the message names |
| `default_session_duration must be a Go duration` (and the other duration messages) | Use a value such as `"24h"` or `"2h45m"` |

## Related

- [Put an application behind Access](Zero-Trust-Protect-an-Application-with-Access)
- [Add an identity provider](Zero-Trust-Add-an-Identity-Provider)
- [Create a service token](Zero-Trust-Create-a-Service-Token)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
