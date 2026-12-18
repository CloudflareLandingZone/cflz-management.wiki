# Task: take over existing client settings

| | |
|---|---|
| **Product** | Cloudflare One Client (WARP) device settings and device profiles |
| **File you edit** | `deployment/accounts/<account>/devices.tfvars` |
| **Layer** | `devices` (tier 2, account scoped) |
| **Prerequisite** | The `<account>-devices-apply` environment and its token exist. See [Platform administration](Platform-Administration) |
| **Read the plan** | Line by line. The first apply can change every enrolled device at once |

Every Zero Trust account already has device settings and a default profile. This
task brings them under the pipeline without changing what devices do today.

The safe rule: copy what the dashboard holds first, then change things in a
later pull request.

```hcl
device_settings = {
  gateway_proxy_enabled                 = true
  gateway_udp_proxy_enabled             = true
  root_certificate_installation_enabled = false
  use_zt_virtual_ip                     = false
  disable_for_time                      = 3600
}

device_default_profile = {
  service_mode = { mode = "warp" }
  captive_portal = 180
  support_url    = "https://help.example.com/cloudflare-one"
}
```

Copy the real values from the dashboard. The values above are placeholders.

## Why this needs care

| Object | What happens on the first apply |
|---|---|
| `device_settings` | Cannot be imported. The first apply writes it from your file alone |
| `device_default_profile` | Imported by `imports.tf`, then updated to match your file |
| Custom profiles from the dashboard | Not matched by name. List them in `device_custom_profile_import_ids`, or the layer creates a second profile |
| Split tunnel and fallback lists | Written whole. Anything you do not list is gone |

An attribute you leave unset is not left alone. The provider sends its own
default, such as `captive_portal = 180`, and the plan shows it as a change.

## Steps

1. Open the dashboard at Settings, then Cloudflare One Client, then Global
   settings. Write down the four switches: Gateway proxy (TCP), Gateway proxy
   (UDP), root certificate installation and virtual IPs.
2. Set `device_settings` with all four. They are required, because a switch
   left out would be written as unset. Turning the Gateway proxy off by omission
   removes network and HTTP filtering from every device.
3. Open the default profile in the dashboard. Copy its client mode, split
   tunnel entries, Local Domain Fallback entries and any other setting you want
   to keep into `device_default_profile`.
4. Check for custom profiles made in the dashboard. If there are none, skip to
   step 7.
5. Add each one to `device_custom_profiles` with the same name, precedence and
   match. Then find its policy ID. The API query is in the comments of
   `deployment/layers/devices/imports.tf`. It needs a read token.
6. In the same `devices.tfvars`, map each `device_custom_profiles` key to its
   existing policy ID in `device_custom_profile_import_ids` (example below).
   Do not edit `imports.tf`: every account runs it.
7. Open the pull request. In the plan, check:
   - the default profile, and each custom profile you listed, shows as
     imported, not created;
   - `device_settings` shows the four switches with the values you copied;
   - every other changed attribute on the default profile is one you meant.
8. Approve the apply.
9. Read the `device_settings` output. `gateway_proxy_enabled = false` means no
   Gateway network or HTTP policy sees device traffic.
10. Once the custom profiles are in state, remove
    `device_custom_profile_import_ids` on a follow-up pull request. An entry
    left in place does nothing.

## Adopting dashboard custom profiles

The key on the left must be a key in `device_custom_profiles`. The value is the
profile's existing policy ID.

```hcl
device_custom_profile_import_ids = {
  engineering = "00000000-0000-0000-0000-000000000000"
}
```

The import ID becomes `<account_id>/<policy_id>`. After the import, the profile
is held to that `device_custom_profiles` entry.

## The lock-down switches change on purpose

`switch_locked`, `allowed_to_leave` and `allow_mode_switch` take the platform
defaults when the profile does not set them. The client is locked on, users
cannot leave the organisation, and users cannot change mode.

If the dashboard holds different values today, the first plan shows them
changing. Set them on the profile to keep the current behaviour, and say why in
the pull request.

## What the plan will refuse

| Message | Fix |
|---|---|
| Terraform's `attribute "..." is required` on `device_settings` | State all four switches |
| `device_settings.disable_for_time must be zero or a positive number of seconds` | Use `0`, or a number of seconds such as `3600` |
| `device_settings.external_emergency_signal.url must be an https:// URL whose host is an IPv4 or bracketed IPv6 literal` | Use an IP address in the URL, not a hostname |
| `device_settings.external_emergency_signal.fingerprint must be the SHA-256 fingerprint of the server certificate` | 64 hex characters, no colons |
| `device_settings.external_emergency_signal.interval must be a duration such as "30s", "5m" or "2m30s"` | Use that format, 30 seconds or more |
| `These profiles use a client mode outside allowed_device_service_modes` | The dashboard profile uses a mode the platform does not allow. Use `warp`, or get the mode allowed on its own pull request |
| `names no match selector and would apply to every device` | A dashboard profile that matched everyone. Give it a real match, or fold its settings into the default profile |
| `Every device_custom_profile_import_ids key must match an entry in device_custom_profiles` | Add the profile to `device_custom_profiles` under that key, or fix the key |
| `device_custom_profile_import_ids values must be existing policy IDs` | The value is empty. Copy the `policy_id` from the `imports.tf` query |

## Stopping management later

| To stop managing | Do this |
|---|---|
| `device_settings` | Add a `removed` block with `lifecycle { destroy = false }` in the same change. Setting it to `null` alone plans a delete |
| `device_default_profile` | Remove it. It drops from state and keeps its last settings at Cloudflare |
| A `fallback_domains` list | Remove it. Same as above: the last list stays at Cloudflare |

## Related

- [Layer: devices](Layer-Devices)
- [Add a device profile](Devices-Add-a-Device-Profile)
- [Change a split tunnel or Local Domain Fallback](Devices-Change-a-Split-Tunnel)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
