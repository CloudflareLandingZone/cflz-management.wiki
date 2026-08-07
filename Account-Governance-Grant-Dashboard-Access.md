# Task: give somebody access to the Cloudflare dashboard

| | |
|---|---|
| **Product** | Cloudflare account members, roles, user groups |
| **File you edit** | `deployment/accounts/<account>/account_governance.tfvars` |
| **Layer** | `account_governance` |
| **Read the plan** | More carefully than any other. A destroy here locks a real person out |

Edit `deployment/accounts/<account>/account_governance.tfvars`. Two things happen
there: people are invited, and permissions are handed out through named groups.

Read a plan from this file more carefully than any other. It is the one that grants
and revokes real people's access, and deleting an entry locks that person out on the
next apply.

Add the person, then put them in the group that carries the permissions they need:

```hcl
account_members = {
  new_starter = {
    email = "new.starter@example.com"
    # No role_names, so they get the platform default: enough to sign in and
    # nothing else. The real permissions come from the group below.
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

Names, not IDs. Roles and permission groups are named exactly as the dashboard shows
them under Manage Account, then Members. Get one wrong and the plan fails listing
what the account actually has, which is usually faster than hunting for the right
wording in the dashboard.

They will not be able to sign in until they accept the invitation Cloudflare emails
them. Until then the `member_statuses` output says `pending`, and that is the first
thing to check when access has apparently been granted but nothing works.

## Three things the plan will refuse

- **Super Administrator.** Restricted by default, whether asked for by name or by
  ID, because it is the one role that can rewrite the account's own access model.
  Granting it means editing `restricted_role_names` in
  `deployment/layers/account_governance/defaults.auto.tfvars` on a pull request that
  says why.
- **An address outside the permitted domains**, if `allowed_email_domains` is set for
  this deployment.
- **A `member_keys` entry that matches no member**, which would otherwise leave
  somebody signed in and staring at an empty dashboard.

## Removing somebody

Delete their `account_members` entry and any `member_keys` mentioning them. Expect
the plan to show a destroy, and check it is only theirs.

## Related

- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
  — access to applications, rather than to the dashboard
- [Onboard a customer account](Accounts-Onboard-a-Customer-Account)
- [Troubleshooting](Troubleshooting)
