# Task: put an application behind Cloudflare Access

| | |
|---|---|
| **Product** | Cloudflare Zero Trust: Access applications |
| **File you edit** | `deployment/accounts/<account>/zerotrust.tfvars` |
| **Layer** | `zerotrust` (tier 3, account scoped). See [Layer: zerotrust](Layer-Zero-Trust) |
| **Prerequisite** | The account has a Zero Trust team name. The hostname has a proxied DNS record |
| **Read the plan** | As carefully as account governance. A destroy shuts a door somebody is standing at |

An application needs three things: a group (who), a policy (the decision) and
the application itself (what). Add all three to `zerotrust.tfvars`, then open a
pull request.

```hcl
access_groups = {
  platform_engineers = {
    name = "Platform Engineers"
    include = {
      # The Entra group's object ID, copied from Entra. Not its name.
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
    require  = { auth_methods = ["mfa"] }
  }
}

access_applications = {
  grafana = {
    name        = "Grafana"
    domain      = "grafana.example.com"
    policy_keys = ["platform_engineers_mfa"]
  }
}
```

This example assumes an identity provider with the key `entra_id`. See
[Add an identity provider](Zero-Trust-Add-an-Identity-Provider).

## Steps

1. Check the hostname has a DNS record with `proxied = true`.
   Without it, requests never reach Cloudflare and Access never sees them. See
   [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record).
2. Reuse a group if one already describes the audience. Otherwise add one
   under `access_groups`.
3. Reuse a policy if one already says what you need. Otherwise add one under
   `access_policies` with `decision = "allow"`.
4. Add the application under `access_applications`. Set `name`, `domain` and
   `policy_keys`.
5. Open the pull request and read the plan. Check the application, its
   destinations and its policy order.
6. Merge, run `Terraform Apply`, and approve it.
7. Open the hostname in a private browser window. You should see the Access
   login page.

Keys, not IDs. A policy names groups by key, and an application names policies
by key. A wrong key fails the plan and lists the keys that do exist.

## How Access decides

`policy_keys` is ordered. Cloudflare checks the policies in that order and the
first match decides.

- Put `deny` policies first.
- Reordering the list is a real change, and the plan shows it.

Inside one policy or group, the three rule sets work like this:

| Rule set | Matches when |
|---|---|
| `include` | Any one of its values matches. Required |
| `require` | Every value matches. Each value is its own rule |
| `exclude` | Any one value matches. Then the policy does not match, whatever `include` said |

Two values in one `require` field must both be true. Two country codes in
`require.country_codes` can never both match, so nobody gets in.

`auth_methods = ["mfa"]` means the identity provider said the user did
multi-factor. Cloudflare does not prompt for a second factor itself.

### Policy decisions

| Decision | Use it for |
|---|---|
| `allow` | People who log in and match the rules |
| `deny` | Refuse matching requests. List it first |
| `non_identity` | Machines, matched by service token, IP or posture, with no login. See [Create a service token](Zero-Trust-Create-a-Service-Token) |
| `bypass` | Refused by the platform. It removes login entirely |

## Example: deny first, then allow

```hcl
access_policies = {
  block_untrusted_countries = {
    name     = "Block Untrusted Countries"
    decision = "deny"
    include  = { country_codes = ["KP"] }
  }

  platform_engineers_mfa = {
    name             = "Platform Engineers with MFA"
    decision         = "allow"
    session_duration = "8h"
    include          = { group_keys = ["platform_engineers"] }
    require = {
      auth_methods      = ["mfa"]
      login_method_keys = ["entra_id"]
    }
  }
}

access_applications = {
  grafana = {
    name                 = "Grafana"
    domain               = "grafana.example.com"
    policy_keys          = ["block_untrusted_countries", "platform_engineers_mfa"]
    session_duration     = "8h"
    app_launcher_visible = true
  }
}
```

Here `require` needs MFA **and** a login through `entra_id`.

## More than one hostname, or a private one

Add them under `extra_destinations`:

```hcl
access_applications = {
  grafana = {
    name        = "Grafana"
    domain      = "grafana.example.com"
    policy_keys = ["platform_engineers_mfa"]

    extra_destinations = [
      # Another public hostname. Needs its own proxied DNS record.
      { uri = "metrics.example.com" },

      # Reached over WARP, by IP range or by SNI.
      { type = "private", cidr = "10.10.0.0/24", l4_protocol = "tcp", port_range = "5432" },
      { type = "private", hostname = "db.internal" },
    ]
  }
}
```

- Do not repeat `domain` here. The layer adds it for you, and listing it twice
  fails the plan.
- A public entry takes `uri` and nothing else. Wildcards are allowed.
- A private entry takes `hostname` or `cidr`, never `uri`. A single IP needs
  `/32`.
- A `*.` wildcard does not match the bare hostname. List both if you need both.

The layer always adds `domain` because Cloudflare treats the destination list
as the complete set it protects.

## Protecting a Pages project

The `pages` layer outputs ready-made entries in `pages_access_applications`.
Copy them into `access_applications` under the same key. See
[Layer: Pages](Layer-Pages).

## Restricting the login page to one provider

There are two ways. They behave differently.

| Setting | Effect |
|---|---|
| `login_method_keys` in a policy's `require` | Enforced. Works with a provider created in the same pull request |
| `allowed_idp_keys` on the application | Only changes which buttons the login page shows |

`allowed_idp_keys` cannot name a provider created in the same run. The plan
fails with a provider error about unknown values. Apply the provider first, or
use `login_method_keys`.

## Lock the origin as well

Access only sees requests that come through Cloudflare. Make the origin check
the `Cf-Access-Jwt-Assertion` header against the application's AUD tag.

Read the AUD from the `access_applications` output, in the
`<account>-zerotrust-apply` job log.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `policy_keys does not match any entry in var.access_policies` | Fix the key. The message lists the valid ones |
| `group_keys does not match any entry in var.access_groups` | Fix the key, or use `group_ids` for a group managed elsewhere |
| `An identity provider key matches no entry in var.identity_providers` | Fix the key in `entra_groups`, `login_method_keys` or `allowed_idp_keys` |
| `Each access_applications entry must attach at least one policy` | Add a key to `policy_keys` |
| `Every policy attached to these applications refuses the request` | Every policy is `deny`. Add an `allow` or `non_identity` policy |
| `An access_applications[*] entry attaches the same policy twice` | Remove the duplicate |
| `These rule sets name no conditions at all` | An empty `include`, `exclude` or `require`. Add a condition or remove it |
| `access_groups[*] rules must not use group_keys` | A group cannot include another group from this file. Use `group_ids`, or merge the rules |
| `A restricted policy decision was requested` | `bypass` is not allowed. Changing that is a platform pull request that says why |
| `An Access rule admits an email address or domain outside the permitted domains` | Use an address inside `allowed_email_domains`. Only `include` rules are checked |
| `An access_applications[*].extra_destinations list names the same destination twice` | Remove the duplicate. Do not restate `domain` |
| `Each public access_applications[*].extra_destinations[*] must set uri` | Add `uri`, or set `type = "private"` |
| `A public access_applications[*].extra_destinations[*] entry sets hostname, cidr` | Those are private fields. Set `type = "private"` |
| `Each private access_applications[*].extra_destinations[*] must set hostname or cidr` | Add one of them and remove `uri` |
| `Each access_applications[*].extra_destinations[*].cidr must be a CIDR range` | A single address needs `/32` |
| `Each access_applications[*] entry of a hostname-based type must set domain` | Add `domain` |
| `Each ip_cidrs entry must be a CIDR range` | Use `203.0.113.10/32`, not a bare address |
| `Each country_codes entry must be a two-letter ISO 3166-1 country code` | For example `"GB"` |
| `Two access_applications entries share a name` | Give each application its own `name` |

The full list for the layer is on [Layer: zerotrust](Layer-Zero-Trust#guardrails).

## Related

- [Layer: zerotrust](Layer-Zero-Trust): team name, defaults, outputs
- [Add an identity provider](Zero-Trust-Add-an-Identity-Provider)
- [Create a service token](Zero-Trust-Create-a-Service-Token): for machine callers
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record): the proxied record Access depends on
- [Troubleshooting](Troubleshooting#the-apply-ran-but-nothing-works)
