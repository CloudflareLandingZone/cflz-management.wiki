# Layer: account governance

| | |
|---|---|
| **Product** | Cloudflare account members, roles and user groups (dashboard access) |
| **File you edit** | `deployment/accounts/<account>/account_governance.tfvars` |
| **Layer folder** | `deployment/layers/account_governance/` |
| **Tier/order** | Tier 1. Applies on its own, before every other layer |
| **Depends on** | Nothing. Takes only `account.tfvars` and `account_governance.tfvars` |
| **Module** | `CloudflareLandingZone/lz-account-governance/cloudflare`, version `1.0.0` |
| **Apply environment** | `<account>-account_governance-apply`, token scope `Account Settings:Edit` |

This layer decides who can sign in to the Cloudflare dashboard, and what they can do there.

It goes first because every other layer's token is checked against the permissions it sets. The tier is declared in the layer's `tier.tf`.

## What this layer manages

- **Account members.** Each person who can sign in, and the account roles they hold.
- **User groups.** Named bundles of permission policies, each one allow or deny.
- **Group membership.** Which members sit in which group.
- **Name lookups.** Role, permission group and resource group names are turned into IDs at plan time, so the file never holds a hex ID.

## What it does not manage

| Not here | Where it lives |
|---|---|
| Who reaches internal applications through Cloudflare Access | `zerotrust` layer: [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access) |
| The Cloudflare account itself | [Onboard a customer account](Accounts-Onboard-a-Customer-Account) |
| API tokens, including the pipeline's own | Never in Terraform. See [Platform administration](Platform-Administration) |
| Resource groups | Read only. The layer looks them up but never creates them |
| People invited by hand in the dashboard | Left alone. Use `member_ids` to put one in a managed group |

## Inputs at a glance

| Input | Set in | What it is for |
|---|---|---|
| `account_members` | `account_governance.tfvars` | People who can sign in, keyed by a handle. Each has an `email`, and optionally `role_names`, `role_ids` and `status`. |
| `user_groups` | `account_governance.tfvars` | Named permission bundles. Each has a `name`, `member_keys` or `member_ids`, and at least one entry in `policies`. |
| `default_role_names` | `layers/account_governance/defaults.auto.tfvars` | Roles for any member that sets no `role_names`. Default `["Minimal Account Access"]`. |
| `restricted_role_names` | `layers/account_governance/defaults.auto.tfvars` | Roles the plan refuses to grant to a member, by name or ID. Default `["Super Administrator - All Privileges"]`. An empty list turns the check off. |
| `allowed_email_domains` | `layers/account_governance/defaults.auto.tfvars` | Domains a member may be invited from. Empty, the default, allows any domain. |
| `cloudflare_account_id` | `account.tfvars` | The account this run targets. |

The full reference, with every nested attribute, is the `description` text in
`deployment/layers/account_governance/variables.tf`.

A value set in an account's `account_governance.tfvars` overrides the layer
default for that account only. That is useful for `allowed_email_domains`.
Reviewers should question any account file that sets `restricted_role_names`.

## Keys, names and what a rename costs

| You change | What happens in Cloudflare |
|---|---|
| An `account_members` key | Nothing. Members are tracked by email. Update any `member_keys` that use the old key. |
| A member's `email` | The old membership is revoked and a fresh invitation goes to the new address. |
| A `user_groups` key | Nothing. Groups are tracked by their `name`. |
| A group's `name` | The group is destroyed and recreated. Its members lose its permissions until the apply finishes. |
| Delete an `account_members` entry | That person loses access on the next apply. |

## Outputs

These print at the end of the apply job's log.

| Output | What it tells you |
|---|---|
| `member_statuses` | `pending` or `accepted` per email. `pending` means the person has not accepted the invitation and cannot sign in yet. |
| `member_ids` | Membership ID per email. This is the ID `member_ids` in a group expects. |
| `user_groups` | Group ID and display name, keyed by the lower-cased group name. |

## Things to expect in a plan

- A deprecation warning for the `cloudflare_account_roles` data source. It is used knowingly: see `permission_lookup.tf`.
- An `update` on `terraform_data.preflight` when the number of members or groups changes. It is the guardrail resource and changes nothing in Cloudflare.
- Members appear as `module.account_governance.cloudflare_account_member.this["<email>"]`.
- Groups appear as `cloudflare_user_group.this["<name>"]` and `cloudflare_user_group_members.this["<name>"]`, with the name lower-cased.

## Guardrails

| Message starts with | Fix |
|---|---|
| `Unknown account role name` | Copy a role from the list the message prints. Names are matched without regard to case. |
| `Unknown permission group name` | Check the exact wording in the dashboard under Manage Account, then Members, then Permission Groups. Or use `permission_group_ids`. |
| `Unknown resource group name` | Copy a name from the `Available:` list in the message, or leave `resource_group_names` empty to cover the whole account. |
| `member_keys does not match any entry in var.account_members` | Fix the typo, add the member, or remove the key from the group. |
| `A restricted role was requested` | Choose another role. Granting a restricted one is a separate pull request to `defaults.auto.tfvars` that says why. |
| `Member email outside the permitted domains` | Fix the address, or add the domain to `allowed_email_domains`. Each subdomain needs its own entry. |
| `These policies name no resource group and so should cover the whole account` | The account has no single account-wide resource group. Set `resource_group_names` on the policies listed. |
| `account_members keys must be lowercase alphanumeric with underscores` | Rename the key, for example `jane_doe`. Same rule for `user_groups` keys. |
| `Each account_members[*].email must be a single valid email address` | One address per member, with no spaces. |
| `Two account_members entries share an email address` | One key per person. Put every role they need on that one entry. |
| `Each account_members[*].role_ids entry must be a 32-character hexadecimal` | Use `role_names` instead, or paste the full ID. |
| `Two user_groups entries share a name` | Give each group a different `name`. Case does not count as a difference. |
| `Each user_groups entry must declare at least one policy` | Add a policy, or delete the group. |
| `Each user_groups[*].policies[*] must name at least one permission group` | Add `permission_group_names` or `permission_group_ids` to that policy. If the message goes on to say `and at least one resource group`, a name did not resolve and left the list empty: fix the `Unknown ... name` error first. |
| `Each user_groups[*].policies[*].access must be "allow" or "deny"` | Fix the spelling, or leave `access` out to get `allow`. |
| `members[*].status must be "accepted" or "pending" when set` | Remove `status`. It should normally be left unset. |
| `Each user_groups[*].member_ids entry must be a 32-character hexadecimal` | Use the membership ID, not the user's ID. The `member_ids` output lists them. |
| `Each allowed_email_domains entry must be a bare domain` | Write `example.com`, with no `@`, scheme or path. |

The restricted role check covers member roles only. It does not inspect the
permission groups in `user_groups` policies, so read group policies in review.

## Related

- [Give somebody access to the Cloudflare dashboard](Account-Governance-Grant-Dashboard-Access)
- [Set up a user group](Account-Governance-Set-Up-a-User-Group)
- [Remove or change somebody's dashboard access](Account-Governance-Remove-or-Change-Access)
- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
