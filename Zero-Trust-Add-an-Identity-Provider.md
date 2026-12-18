# Task: add an identity provider

| | |
|---|---|
| **Product** | Cloudflare Zero Trust: Access login methods |
| **File you edit** | `deployment/accounts/<account>/zerotrust.tfvars` |
| **Layer** | `zerotrust` (tier 3, account scoped). See [Layer: zerotrust](Layer-Zero-Trust) |
| **Secret** | `TF_VAR_IDENTITY_PROVIDER_SECRETS` in the `<account>-plan` environment. Never in a file |
| **Who** | You, plus somebody who can edit the repository's environment secrets |

An identity provider is a login method on the Access login page. Add it under
`identity_providers`, give the pipeline its client secret, then open a pull
request.

```hcl
identity_providers = {
  entra_id = {
    name = "Entra ID"
    type = "azureAD"

    config = {
      client_id    = "00000000-0000-0000-0000-000000000000"
      directory_id = "11111111-1111-1111-1111-111111111111"

      # Without this, Entra never sends group membership and every
      # entra_groups rule silently matches nobody.
      support_groups = true
    }

    scim_config = {
      enabled          = true
      user_deprovision = true
      seat_deprovision = true
    }
  }
}
```

## Does it need a secret?

| `type` | Secret needed |
|---|---|
| `azureAD` (Microsoft Entra ID), `oidc`, `okta`, `onelogin`, `pingone`, `centrify`, `google`, `google-apps`, `github`, `facebook`, `linkedin`, `yandex` | Yes |
| `saml`, `onetimepin`, `cloudflare` | No |

Entra ID is `azureAD`. The value kept its old Azure AD name.

## Steps for Microsoft Entra ID

1. Create an app registration in Entra. Follow Cloudflare's Entra ID guide in
   the Cloudflare One docs for the redirect URL and API permissions. Your team
   domain is in the `team_domain` output.
2. Copy the Application (client) ID and the Directory (tenant) ID. Create a
   client secret.
3. Ask somebody with access to the repository's environments to add the secret
   to `TF_VAR_IDENTITY_PROVIDER_SECRETS` in `<account>-plan`. See
   [Setting the secret](#setting-the-secret).
4. Add the entry under `identity_providers`. The key (here `entra_id`) must
   match the key in the secret.
5. Set `support_groups = true` if any rule will match on an Entra group.
6. Add `scim_config` if you want somebody disabled in Entra to lose access
   without a Terraform run.
7. Open the pull request and read the plan. You should see one identity
   provider created.
8. Merge, run `Terraform Apply`, and approve it.
9. Use it in a group or policy. See
   [Using the provider in rules](#using-the-provider-in-rules).

## Setting the secret

The secret is a JSON object, keyed the same way as `identity_providers`:

```
TF_VAR_IDENTITY_PROVIDER_SECRETS = {"entra_id":"<the client secret>"}
```

- It goes in `<account>-plan`, not the apply environment. The plan reads it,
  and the apply runs the saved plan.
- One object holds every OAuth provider's secret. Keep the existing entries when
  you add one.
- With no OAuth provider, set it to `{}`. Unset, every plan fails with
  `Missing expression`.
- Set it just before you open the pull request. Until that pull request
  merges, other `zerotrust` plans for this account fail, because a secret with
  no provider is refused.

Never type the secret into a `.tfvars` file. Account files are committed, and
the next `git add` publishes it.

The secret still ends up in this layer's state in plain text. That is why state
and plan files for this layer count as credentials.

## A login method with no secret

The built-in email one-time PIN needs no secret and no `config`:

```hcl
identity_providers = {
  one_time_pin = {
    name = "One-time PIN"
    type = "onetimepin"
  }
}
```

For SAML, OIDC and the others, the `config` fields are listed in
`deployment/layers/zerotrust/variables.tf`. Which ones a type needs is
Cloudflare's rule, so check the provider's documentation.

## Using the provider in rules

Refer to it by key.

```hcl
access_groups = {
  platform_engineers = {
    name = "Platform Engineers"
    include = {
      entra_groups = [
        { identity_provider_key = "entra_id", group_id = "22222222-2222-2222-2222-222222222222" },
      ]
    }
  }
}

access_policies = {
  platform_engineers_mfa = {
    name     = "Platform Engineers with MFA"
    decision = "allow"
    include  = { group_keys = ["platform_engineers"] }
    require = {
      auth_methods      = ["mfa"]
      login_method_keys = ["entra_id"]
    }
  }
}
```

- `group_id` is the Entra group's object ID, not its name.
- `login_method_keys` in `require` forces this login method. It works in the
  same pull request that creates the provider.
- `allowed_idp_keys` on an application does not. It cannot name a provider
  created in the same run. Apply the provider first.
- For a provider managed outside this file, use `identity_provider_id` or
  `login_method_ids`. Give a key or an ID, never both.

## Changing or removing a provider

| Change | What happens |
|---|---|
| Rename the key | Nothing at Cloudflare. Update every rule that uses the key, and the key in the secret |
| Change `name` | The provider is destroyed and recreated. Everybody signed in through it is signed out |
| Remove the entry | The login method goes. Anybody who could only log in that way loses access |
| Rotate the client secret | Rotate it in Entra, update the environment secret, then [run the pipeline by hand](Pipeline-Run-a-Workflow-Manually) for this account and `zerotrust` |

When you remove an OAuth provider, also remove its secret from the
environment. A leftover secret fails the plan.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `These identity providers authenticate against an OAuth application but have no entry in var.identity_provider_secrets` | Add the secret to `TF_VAR_IDENTITY_PROVIDER_SECRETS` in `<account>-plan`, under the same key |
| `identity_provider_secrets holds entries for keys that are not in var.identity_providers` | Remove the stale secret from the environment, or fix a misspelt key |
| `Missing expression` on `<value for var.identity_provider_secrets>` | The environment secret is not set. Set it, to `{}` if empty |
| `An identity provider key matches no entry in var.identity_providers` | Fix the key in the rule or application |
| `These rules set both identity_provider_key and identity_provider_id, or neither` | Give exactly one of the two |
| `Each identity_providers[*].type must be one of` | Use a listed type. Entra ID is `azureAD` |
| `Two identity_providers entries share a name` | Give each provider its own `name` |
| `identity_providers keys must be lowercase alphanumeric with underscores` | Rename the key, for example `entra_id` |
| `identity_providers[*].config.prompt must be` | Use `login`, `select_account` or `none` |
| `identity_providers[*].scim_config.identity_update_behavior must be` | Use `automatic`, `reauth` or `no_action` |

## Related

- [Layer: zerotrust](Layer-Zero-Trust)
- [Put an application behind Access](Zero-Trust-Protect-an-Application-with-Access)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Platform administration](Platform-Administration): who manages environment secrets
- [Troubleshooting](Troubleshooting)
