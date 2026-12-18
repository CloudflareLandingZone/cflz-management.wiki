# Task: add a device profile

| | |
|---|---|
| **Product** | Cloudflare One Client (WARP) device profiles |
| **File you edit** | `deployment/accounts/<account>/devices.tfvars` |
| **Layer** | `devices` (tier 2, account scoped) |
| **Prerequisite** | The user group exists in your identity provider. Any profile already made in the dashboard is imported first, see [Take over existing client settings](Devices-Take-Over-Existing-Client-Settings) |

A custom profile gives a matched set of devices different client settings from
the default profile. Add it under `device_custom_profiles`, then open a pull
request.

```hcl
device_custom_profiles = {
  contractors = {
    name       = "Contractors"
    precedence = 20
    match = {
      user_group_names = ["Contractors"]
    }

    service_mode = { mode = "warp" }

    split_tunnel = {
      mode = "include"
      entries = [
        { address = "198.51.100.0/24", description = "Contracted application range" },
        { host = "app.example.com", description = "Contracted application" },
      ]
    }
  }
}
```

## How a device picks a profile

A device gets the first enabled custom profile it matches, lowest `precedence`
first. If it matches none, it gets the default profile.

`match` is compiled to `( identity terms OR'd ) and ( os_names )`. So a user in
any listed group, on any listed operating system, matches.

## Steps

1. Pick a key, such as `contractors`. Lowercase letters, digits and underscores.
   The key is the state address, so choose one you will not want to rename.
2. Set `name`. This is the label in the dashboard and the client, and it must be
   unique in the file.
3. Set `precedence` to a number no other profile uses. Leave gaps (10, 20, 30)
   so you can slot one in later.
4. Set `match` with one or more of `user_emails`, `user_group_names`,
   `user_group_ids`, `user_group_emails` and `os_names`. Group names are as the
   identity provider sends them.
5. Set `service_mode = { mode = "warp" }`. Other modes fail the plan unless the
   platform allows them.
6. Add `split_tunnel` and `fallback_domains` if this group needs them. Leave
   either out and the layer does not manage it. See
   [Change a split tunnel](Devices-Change-a-Split-Tunnel).
7. Open the pull request and read the plan. Every attribute you left unset shows
   the provider's default. Check each one is what you want.
8. After the apply, read `match` in the `device_custom_profiles` output. It shows
   exactly which devices the compiled expression selects.

## Lock-down switches

`switch_locked`, `allowed_to_leave` and `allow_mode_switch` fall back to the
platform defaults when unset: the client is locked on, users cannot leave the
organisation, and users cannot change mode.

Set one on the profile only when that group needs it, and say why in the pull
request.

## Matching on something else

Use `match_expression` for selectors `match` does not model, such as
`os.version` or a SAML attribute. It is raw Cloudflare wirefilter and is not
validated.

```hcl
match_expression = "identity.email matches \".*@contractor\\.example\\.net\""
```

Set `match` or `match_expression`, never both.

## What the plan will refuse

| Message | Fix |
|---|---|
| `names no match selector and would apply to every device` | Add a `match`. "Every device" is the default profile's job |
| `sets both match and match_expression` | Keep one of the two |
| `Two custom profiles share a precedence` | Give each profile its own number |
| `Two custom profiles share a name` | Give each profile its own `name` |
| `device_custom_profiles keys must be lowercase alphanumeric with underscores` | Rename the key |
| `custom_profiles[*].precedence must be a positive whole number` | Use 1 or higher, no decimals |
| `A custom_profiles[*].match value is empty or contains a double quote` | Remove the empty value or the quote |
| `Each custom_profiles[*].match.os_names entry must be one of windows, mac, linux, android, ios, chromeos` | Use one of those names |
| `These profiles use a client mode outside allowed_device_service_modes` | Use `warp`, or get the mode allowed on a separate platform pull request |

## Renaming and removing

- **Changing the key** destroys the profile and creates a new one with a new ID.
  Anything that targets the old ID, such as a DEX test, loses its target.
- **Changing `name`** keeps the key, so it is not a rename in state. Read the
  plan to confirm it shows an update, not a replace.
- **Removing the profile** destroys it. Its devices fall through to the next
  profile they match, or to the default profile.

## Related

- [Layer: devices](Layer-Devices)
- [Change a split tunnel or Local Domain Fallback](Devices-Change-a-Split-Tunnel)
- [Take over existing client settings](Devices-Take-Over-Existing-Client-Settings)
- [Troubleshooting](Troubleshooting)
