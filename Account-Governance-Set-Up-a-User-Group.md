# Task: set up a user group

| | |
|---|---|
| **Product** | Cloudflare user groups (account permission policies) |
| **File you edit** | `deployment/accounts/<account>/account_governance.tfvars` |
| **Layer** | `account_governance` (tier 1, applies first) |
| **Prerequisite** | The members you add are already in `account_members`, or added in the same change |
| **Read the plan** | Check every permission group in every policy. The plan only refuses restricted roles, not broad permission groups |

Add an entry under `user_groups`. Give it a display name, the members, and at least
one policy.

```hcl
user_groups = {
  security_reviewers = {
    name        = "Security Reviewers"
    member_keys = ["security_analyst"]

    policies = [
      {
        permission_group_names = ["Firewall Services Read", "Zone Read", "Logs Read"]
        # No resource_group_names, so this covers the whole account.
      },
      {
        # Deny is evaluated before allow, so this takes DNS Write back out
        # even if another policy or role would grant it.
        access                 = "deny"
        permission_group_names = ["DNS Write"]
      },
    ]
  }
}
```

A group is the place to grant permissions. One group, named once, is easier to
audit than the same permissions typed on each member.

## Steps

1. **Pick a key and a name.** The key is a handle, for example `security_reviewers`.
   The `name` is what the dashboard shows, and it is the group's identity.
2. **Add members.** List `account_members` keys in `member_keys`. A new member and
   their group can go in the same pull request.
3. **Add policies.** Each policy needs at least one permission group. Leave
   `access` out for `allow`.
4. **Choose the scope.** Leave `resource_group_names` out to cover the whole
   account, or name resource groups to narrow it. See below.
5. **Open a pull request and run the plan.** See
   [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare).
6. **Read the plan.** Expect a `create` on
   `module.account_governance.cloudflare_user_group.this["security reviewers"]` and
   on `cloudflare_user_group_members.this["security reviewers"]`. The key is the
   name in lower case.
7. **Approve the apply** in the `<account>-account_governance-apply` environment.

## Naming permission groups

Write them as the dashboard shows them under Manage Account, then Members, then
Permission Groups. Case does not matter.

The catalogue is long and differs per account. If a name is wrong, the plan fails
and names the policy, for example `user_groups.security_reviewers.policies[0]`.
Where a name is ambiguous, use `permission_group_ids` instead. IDs and names in
one policy are merged.

## Narrowing a policy to some resources

A policy with no `resource_group_names` and no `resource_group_ids` covers the whole
account. To narrow it, name the resource groups:

```hcl
policies = [
  {
    permission_group_names = ["DNS Write", "Zone Read"]
    resource_group_names   = ["<resource group name>"]
  },
]
```

Resource group names are specific to each account, and this layer does not create
them. Not sure of the name? Run the plan. The `Unknown resource group name` error
lists every name the account has under `Available:`.

## Adding people managed outside this file

`member_ids` puts somebody in the group without managing their membership here.
Use their membership ID, which the `member_ids` output lists. This layer does not
revoke their membership.

The layer owns each group's full member list. Somebody added to a managed group by
hand in the dashboard is not in that list. If a plan shows an unexpected `update` on
a group's `cloudflare_user_group_members`, check for this before approving.

## Renaming a group

| You change | What happens |
|---|---|
| The key, for example `security_reviewers` to `sec_reviewers` | Nothing in Cloudflare |
| The `name` | The group is destroyed and recreated. Its members lose its permissions until the apply finishes |

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `Unknown permission group name` | Check the exact wording in the dashboard, or use `permission_group_ids`. |
| `Unknown resource group name` | Copy a name from the `Available:` list, or leave `resource_group_names` empty for the whole account. |
| `These policies name no resource group and so should cover the whole account` | The layer could not find exactly one account-wide resource group. Set `resource_group_names` on the policies listed. |
| `member_keys does not match any entry in var.account_members` | Fix the typo, or add the member to `account_members`. |
| `Two user_groups entries share a name` | Give each group a different `name`. Case does not count as a difference. |
| `Each user_groups entry must declare at least one policy` | Add a policy. A group with none grants nothing. |
| `Each user_groups[*].policies[*] must name at least one permission group` | Add `permission_group_names` or `permission_group_ids`. If it also says `and at least one resource group`, fix any `Unknown ... name` error first. |
| `Each user_groups[*].policies[*].access must be "allow" or "deny"` | Fix the spelling, or leave `access` out. |
| `Each user_groups[*].member_ids entry must be a 32-character hexadecimal` | Use a membership ID from the `member_ids` output. |
| `user_groups keys must be lowercase alphanumeric with underscores` | Rename the key. |

## Related

- [Layer: account governance](Layer-Account-Governance)
- [Give somebody access to the Cloudflare dashboard](Account-Governance-Grant-Dashboard-Access)
- [Remove or change somebody's dashboard access](Account-Governance-Remove-or-Change-Access)
- [Troubleshooting](Troubleshooting)
