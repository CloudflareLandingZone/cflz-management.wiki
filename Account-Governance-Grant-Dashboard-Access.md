# Task: give somebody access to the Cloudflare dashboard

| | |
|---|---|
| **Product** | Cloudflare account members, roles and user groups |
| **File you edit** | `deployment/accounts/<account>/account_governance.tfvars` |
| **Layer** | `account_governance` (tier 1, applies first) |
| **Prerequisite** | None. The account is already onboarded |
| **Read the plan** | More carefully than any other. This file grants and revokes real people's access |

Add the person to `account_members`, then put their key in the group that carries
the permissions they need.

```hcl
account_members = {
  new_starter = {
    email = "new.starter@example.com"
    # No role_names, so they get the platform default, "Minimal Account Access":
    # enough to sign in and nothing else. Real permissions come from the group.
  }
}

user_groups = {
  dns_operators = {
    name        = "DNS Operators"
    member_keys = ["new_starter"]
    policies = [
      { permission_group_names = ["DNS Write", "Zone Read"] },
    ]
  }
}
```

If the group already exists, add the key to its `member_keys` list. Do not declare
the group a second time.

## Steps

1. **Pick a key.** Lowercase letters, digits and underscores, for example `new_starter`.
   The key is only a handle. Cloudflare tracks the person by email.
2. **Add the member.** Put their `email` under `account_members`. Leave
   `role_names` out unless you have a reason.
3. **Add them to a group.** Put the key in the `member_keys` of the group that
   carries their permissions. No suitable group? See
   [Set up a user group](Account-Governance-Set-Up-a-User-Group).
4. **Open a pull request and run the plan.** See
   [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare).
5. **Read the plan.** Expect a `create` on
   `module.account_governance.cloudflare_account_member.this["new.starter@example.com"]`,
   a `create` or `update` on that group's `cloudflare_user_group_members`, and an
   `update` on `terraform_data.preflight`. There should be no `delete`.
6. **Approve the apply** in the `<account>-account_governance-apply` environment.
7. **Tell the person to accept the invitation.** Cloudflare emails it to them.
   They cannot sign in until they accept.

## Check they can sign in

Look at the `member_statuses` output at the end of the apply job's log.

- `pending`: they have not accepted the invitation yet. This is the usual reason access "has been granted but nothing works".
- `accepted`: they can sign in.

Do not set `status` in the file to hurry this along. Setting an accepted member back
to `pending` replaces the membership, and they lose access.

## Giving a role directly

Groups are the normal route. For a single account-wide role, `role_names` on the
member works too:

```hcl
account_members = {
  platform_admin = {
    email      = "platform.admin@example.com"
    role_names = ["Administrator Read Only"]
  }
}
```

- Names are written as the dashboard shows them under Manage Account, then Members. Case does not matter.
- Setting `role_names` replaces the default role, it does not add to it.
- Use `role_ids` only for a role whose name is ambiguous. A member with `role_ids` but no `role_names` still gets the default role as well.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `Unknown account role name` | The message lists the roles this account has. Copy one exactly. |
| `Unknown permission group name` | Check the wording under Manage Account, then Members, then Permission Groups. |
| `A restricted role was requested` | Super Administrator is refused by default, by name or by ID. Granting it means a separate pull request to `restricted_role_names` in `deployment/layers/account_governance/defaults.auto.tfvars` that says why. |
| `Member email outside the permitted domains` | The address is outside `allowed_email_domains`. Fix a typo, or add the domain if it really is allowed. |
| `member_keys does not match any entry in var.account_members` | A typo in `member_keys`, or the member entry is missing. Left unchecked, the person would sign in to an empty dashboard. |
| `Two account_members entries share an email address` | The person is already in the file under another key. Use that entry. |
| `account_members keys must be lowercase alphanumeric with underscores` | Rename the key, for example `jane_doe`. |

The full list is on the [layer page](Layer-Account-Governance#guardrails).

## Related

- [Layer: account governance](Layer-Account-Governance)
- [Set up a user group](Account-Governance-Set-Up-a-User-Group)
- [Remove or change somebody's dashboard access](Account-Governance-Remove-or-Change-Access)
- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access): access to applications, rather than to the dashboard
- [Onboard a customer account](Accounts-Onboard-a-Customer-Account)
- [Troubleshooting](Troubleshooting)
