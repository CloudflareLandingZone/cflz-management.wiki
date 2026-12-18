# Task: remove or change somebody's dashboard access

| | |
|---|---|
| **Product** | Cloudflare account members, roles and user groups |
| **File you edit** | `deployment/accounts/<account>/account_governance.tfvars` |
| **Layer** | `account_governance` (tier 1, applies first) |
| **Prerequisite** | The person is managed in this file |
| **Read the plan** | Every `delete` should be the person you meant. Nobody else |

To remove somebody, delete their `account_members` entry and every `member_keys`
mention of their key.

```hcl
# Before
account_members = {
  dns_operator = { email = "dns.operator@example.com" }
  leaver       = { email = "leaver@example.com" }
}

user_groups = {
  dns_operators = {
    name        = "DNS Operators"
    member_keys = ["dns_operator", "leaver"]
    policies    = [{ permission_group_names = ["DNS Write", "Zone Read"] }]
  }
}

# After
account_members = {
  dns_operator = { email = "dns.operator@example.com" }
}

user_groups = {
  dns_operators = {
    name        = "DNS Operators"
    member_keys = ["dns_operator"]
    policies    = [{ permission_group_names = ["DNS Write", "Zone Read"] }]
  }
}
```

They lose access when the apply runs. Merging alone changes nothing.

## Steps to remove somebody

1. **Find their key.** Search the file for their email address.
2. **Delete the `account_members` entry.**
3. **Delete the key from every `member_keys` list.** Miss one and the plan fails, naming the group.
4. **Open a pull request and run the plan.** See
   [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare).
5. **Read the plan.** Expect a `delete` on
   `module.account_governance.cloudflare_account_member.this["leaver@example.com"]`,
   and an `update` on each group they were in. The plan job raises a
   `Destroy planned` warning. That is expected here.
6. **Check nobody else is deleted.** Every other `delete` is somebody else losing access.
7. **Approve the apply** in the `<account>-account_governance-apply` environment.

## Other changes, and what the plan shows

| Change | Plan shows | Effect |
|---|---|---|
| Take somebody out of one group | `update` on that group's `cloudflare_user_group_members` | They lose that group's permissions and keep their membership |
| Take the last member out of a group | `delete` on that group's `cloudflare_user_group_members` | The group stays, empty |
| Move somebody between groups | `update` on both groups' members | Permissions switch on apply |
| Change `role_names` | A change on their `cloudflare_account_member` | Their roles change. If it shows `delete+create`, they are re-invited |
| Change their `email` | `delete` on the old address, `create` on the new | Old address loses access. New address gets an invitation and must accept it |
| Rename their key | No change in Cloudflare | Update every `member_keys` that used the old key |
| Delete a group | `delete` on the group and its members | Its members lose its permissions. Their memberships and other groups stay |
| Rename a group's `name` | `delete` and `create` on the group | Members lose its permissions until the apply finishes |

## Things to avoid

- **Setting `status`.** Leave it unset. Forcing an accepted member back to `pending` replaces the membership: they lose access and are re-invited.
- **Removing someone in the dashboard instead.** The file still lists them, so the next plan shows a `create` that would invite them again.

## People this file does not manage

Somebody invited by hand in the dashboard is not in this file, so this layer cannot
remove them. Ask whoever administers the account to remove them in the dashboard.

A person listed by membership ID in a group's `member_ids` is only removed from that
group. Their membership is not revoked by this layer.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `member_keys does not match any entry in var.account_members` | A group still mentions the removed key. Delete it from that group's `member_keys`. |
| `Two account_members entries share an email address` | Two keys point at the same person. Keep one. |
| `members[*].status must be "accepted" or "pending" when set` | Remove `status` from the entry. |
| `A restricted role was requested` | A role change asked for a restricted role. Choose another. |
| `Unknown account role name` | A changed `role_names` value does not exist. Copy one from the list in the message. |

## Related

- [Layer: account governance](Layer-Account-Governance)
- [Give somebody access to the Cloudflare dashboard](Account-Governance-Grant-Dashboard-Access)
- [Set up a user group](Account-Governance-Set-Up-a-User-Group)
- [Troubleshooting](Troubleshooting)
