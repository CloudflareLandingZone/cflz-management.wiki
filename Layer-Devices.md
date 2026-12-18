# Layer: devices

| | |
|---|---|
| **Product** | Cloudflare One Client (WARP): device settings, device profiles, split tunnels, Local Domain Fallback |
| **File you edit** | `deployment/accounts/<account>/devices.tfvars` |
| **Layer folder** | `deployment/layers/devices/` |
| **Tier / order** | Tier 2, account scoped. Reads no zone, so nothing waits on it |
| **Depends on** | Nothing to plan. Virtual network IDs, if you use them, are copied by hand from the `tunnels` layer's `virtual_networks` output |
| **Module** | [`terraform-cloudflare-lz-device-profiles`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-device-profiles), version `1.0.0` |
| **Apply environment** | `<account>-devices-apply`, token `Zero Trust:Edit` |

This layer decides what traffic leaves each device through Cloudflare. Traffic it
sends around Cloudflare never reaches a Gateway policy and is never logged.

Read every plan from this file with that in mind. A bad split tunnel can take a
fleet out of filtering, or off the network, with nothing in the `gateway` plan to
show it.

## What this layer manages

- Account-wide client settings (`device_settings`): Gateway TCP and UDP proxy,
  root certificate install, virtual IPs, admin override codes, emergency
  disconnect signal.
- The default device profile (`device_default_profile`): what every device gets
  when no custom profile matches.
- Custom device profiles (`device_custom_profiles`): settings for a matched set
  of users, groups or operating systems.
- Each profile's split tunnel: one mode, `exclude` or `include`, and one list.
- Each profile's Local Domain Fallback list: suffixes resolved by a local or
  named DNS server instead of Gateway.

Each of the three inputs is optional. Leave one out and the layer does not touch
that part of the account.

## What it does not manage

| Thing | Where it lives |
|---|---|
| Gateway DNS, network and HTTP policies, TLS decryption | `gateway` layer, see [Layer: gateway](Layer-Gateway) |
| Device posture checks | `device_posture` layer, see [Layer: device posture](Layer-Device-Posture) |
| Tunnels, private network routes, virtual networks | `tunnels` layer, see [Layer: tunnels](Layer-Tunnels) |
| Access applications and policies | `zerotrust` layer, see [Put an application behind Access](Zero-Trust-Protect-an-Application-with-Access) |
| Installing the client and MDM enrolment | Your MDM. Not modelled here |
| Global acceleration, managed networks, device IP profiles, DEX tests, certificates on the default profile | Not modelled. Set in the dashboard |

## Inputs at a glance

You set these in `devices.tfvars`:

| Input | What it is for |
|---|---|
| `device_settings` | Account-wide client switches. All four switches are required once you set it |
| `device_default_profile` | Settings for every device no custom profile matches. Adopted by `imports.tf` |
| `device_custom_profiles` | Map of custom profiles. The key is the state address: renaming it recreates the profile |
| `device_custom_profile_import_ids` | Custom profiles made in the dashboard, to adopt: a `device_custom_profiles` key to its existing policy ID. Empty by default |

Each profile takes the same settings. The ones you will use most:

| Profile setting | What it is for |
|---|---|
| `name`, `precedence`, `enabled` | Custom profiles only. Lower `precedence` is checked first. Both must be unique |
| `match` or `match_expression` | Custom profiles only. Which devices get the profile. Exactly one of the two |
| `service_mode` | Client mode. Only `warp` (Traffic and DNS) passes the plan by default |
| `split_tunnel` | `{ mode, include_baseline, entries }`. What goes around, or through, the client |
| `fallback_domains` | `{ include_baseline, domains }`. Suffixes resolved locally, not by Gateway |
| `switch_locked`, `allowed_to_leave`, `allow_mode_switch` | Lock-down switches. Unset takes the platform default |
| `captive_portal`, `support_url`, `auto_connect`, `tunnel_protocol` | Client behaviour and the help link users see |
| `virtual_networks` | `{ allowed, default }` virtual network IDs from the `tunnels` layer |

For every other attribute, read the descriptions in
`deployment/layers/devices/variables.tf` and the module's `variables.tf`.

An attribute you leave unset does not keep the dashboard's value. The provider
sends its own default, and the plan shows each one as a change.

## Platform defaults

Set in `deployment/layers/devices/defaults.auto.tfvars`. Changing one is a pull
request that says why.

| Setting | Default | Effect |
|---|---|---|
| `default_device_switch_locked` | `true` | Users cannot switch the client off |
| `default_device_allowed_to_leave` | `false` | Users cannot log the device out of the organisation |
| `default_device_allow_mode_switch` | `false` | Users cannot move the client to a mode Gateway sees less of |
| `allowed_device_service_modes` | `["warp"]` | Any other client mode fails the plan |
| `allow_broad_split_tunnel_excludes` | `false` | An exclusion broader than a /8, or `*.<tld>`, fails the plan |
| `baseline_split_tunnel_excludes` | Cloudflare's default exclusions | Prepended to every exclude-mode list |
| `baseline_fallback_domains` | Cloudflare's default suffixes | Prepended to every managed fallback list |

The two baseline lists exist because a managed list replaces Cloudflare's own.
Without them, one added entry would silently drop every default.

## Guardrails

Messages from the layer's `preflight.tf` and `variables.tf`, and from the module.
The module calls your `device_custom_profiles` `custom_profiles`, and your
`device_default_profile` `default_profile`.

| Message starts with | Fix |
|---|---|
| `These split tunnel exclusions take a broad slice of the internet out of the client` | Exclude the specific ranges or hosts, or use include mode. Raising the limit is a platform change |
| `These profiles use a client mode outside allowed_device_service_modes` | Use `service_mode = { mode = "warp" }`, or widen the list in `defaults.auto.tfvars` on its own pull request |
| `device_custom_profiles keys must be lowercase alphanumeric with underscores` | Rename the key, for example `field_sales`. A rename recreates the profile |
| `custom_profiles.<key> is not valid: names no match selector and would apply to every device` | Add a `match` or `match_expression`. Use `device_default_profile` for "every device" |
| `custom_profiles.<key> is not valid: sets both match and match_expression` | Keep one of the two |
| `split_tunnel is in include mode with no entries` | Add the destinations that should go through Cloudflare, or use exclude mode |
| `split_tunnel.entries[N] must set exactly one of address or host` | Give each entry either `address` or `host`, not both |
| `...address "..." is not a CIDR range` | Add the prefix. One host is `/32` (IPv4) or `/128` (IPv6) |
| `...is not written as its network address; use "..."` | Use the value the message suggests |
| `split_tunnel.entries lists the same address or host twice` | Remove the duplicate |
| `fallback_domains lists the same suffix twice` | Remove the duplicate |
| `fallback_domains[N].suffix "..." is not a domain suffix` | No leading dot, no scheme: `corp.example.com` |
| `service_mode.mode "proxy" needs a port` | Add `port`, or use another mode |
| `Two custom profiles share a precedence` | Give each profile its own number |
| `Two custom profiles share a name` | Give each profile its own `name` |
| `A custom_profiles[*].match value is empty or contains a double quote` | Remove the empty value or quote. Use `match_expression` for anything hand-written |
| `Each custom_profiles[*].match.os_names entry must be one of` | Use `windows`, `mac`, `linux`, `android`, `ios` or `chromeos` |
| `device_settings.external_emergency_signal.url must be an https:// URL whose host is an IPv4 or bracketed IPv6 literal` | Use an IP address in the URL, not a hostname |
| `Every device_custom_profile_import_ids key must match an entry in device_custom_profiles` | Add the profile under that key, or fix the key |
| `device_custom_profile_import_ids values must be existing policy IDs` | The value is empty. Copy the ID from the query in `imports.tf` |
| Terraform's `attribute "..." is required` on `device_settings` | State all four switches. See [Take over existing client settings](Devices-Take-Over-Existing-Client-Settings) |

## Things that behave differently

- **Removing `device_settings`** plans a delete at Cloudflare, and what it resets
  to is not documented. To stop managing it, add a `removed` block with
  `lifecycle { destroy = false }` in the same change.
- **Removing `device_default_profile` or a `fallback_domains` list** drops it
  from state and leaves its last configuration at Cloudflare.
- **Dashboard-made custom profiles** are not matched by name. Adopt them with
  `device_custom_profile_import_ids` in `devices.tfvars`, or the layer creates a
  second profile. See
  [Take over existing client settings](Devices-Take-Over-Existing-Client-Settings).
- **This layer is not in CI's offline plan**, because the default profile import
  reads Cloudflare at plan time. The real plan on the pull request still runs.

## Not yet verified against a live account

The repository README says nothing in this layer has been applied yet. Two open
questions:

- If Cloudflare returns split tunnel or fallback entries in a different order,
  every later plan shows a diff. Reorder the entries to match.
- Moving a profile from one split tunnel mode to the other has not been seen
  live. Read that plan closely.

## Related

- [Add a device profile](Devices-Add-a-Device-Profile)
- [Change a split tunnel or Local Domain Fallback](Devices-Change-a-Split-Tunnel)
- [Take over existing client settings](Devices-Take-Over-Existing-Client-Settings)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
