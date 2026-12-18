# Task: change a split tunnel or Local Domain Fallback

| | |
|---|---|
| **Product** | Cloudflare One Client (WARP) split tunnels and Local Domain Fallback |
| **File you edit** | `deployment/accounts/<account>/devices.tfvars` |
| **Layer** | `devices` (tier 2, account scoped) |
| **Prerequisite** | The profile is already managed here, as `device_default_profile` or under `device_custom_profiles` |
| **Read the plan** | Closely. Excluded traffic never reaches Gateway and is never logged |

Each profile has one `split_tunnel`. Edit its `entries`, then open a pull request.

```hcl
device_default_profile = {
  service_mode = { mode = "warp" }

  split_tunnel = {
    mode = "exclude"
    entries = [
      { host = "videoconf.example.com", description = "Latency-sensitive media, inspected at the vendor" },
    ]
  }
}
```

## Exclude or include

| Mode | What goes through Cloudflare |
|---|---|
| `exclude` | Everything except the entries |
| `include` | Only the entries |

Cloudflare keeps one mode per profile. The layer sends only that mode's list.

## The baseline exclusions

In `exclude` mode, the layer puts `baseline_split_tunnel_excludes` in front of
your entries. These are Cloudflare's own defaults: RFC 1918, CGNAT, link-local,
multicast and reserved ranges.

Without them, one added entry would replace Cloudflare's list. Printers, NAS
boxes and captive portals would then go through Cloudflare.

An entry you list that is also in the baseline is sent once, with your
`description`. In `include` mode the baseline is ignored.

## Steps

1. Find the profile in `devices.tfvars`.
2. Add, change or remove entries under `split_tunnel.entries`. Each entry has
   exactly one of:
   - `address`: a CIDR range, written as its network address. One host is
     `192.0.2.10/32`.
   - `host`: a domain, such as `app.example.com`, or a wildcard,
     `*.example.com`.
3. Add a `description`. Users see it in the client.
4. Open the pull request. Read every added or removed line in the profile's
   `exclude` or `include` list in the plan.
5. Approve the apply only if each exclusion is meant to bypass Gateway.

Whether `example.com` also covers its subdomains is Cloudflare's behaviour, and
the layer does not check it. Use `*.example.com` where you mean subdomains.

## Sending a private range through the client

To reach a private range such as `10.0.0.0/8` through a tunnel, it must not be
excluded. Set `include_baseline = false` and list the local ranges you still
want excluded.

```hcl
split_tunnel = {
  mode             = "exclude"
  include_baseline = false
  entries = [
    { address = "192.168.0.0/16", description = "Home and office LANs" },
    { address = "169.254.0.0/16", description = "Link local" },
    { address = "fe80::/10", description = "IPv6 link local" },
  ]
}
```

To change that for every profile instead, edit
`baseline_split_tunnel_excludes` in `deployment/layers/devices/defaults.auto.tfvars`
on its own pull request.

If `device_settings.use_zt_virtual_ip` is `true`, devices are addressed from
`100.96.0.0/12`, inside the baseline's `100.64.0.0/10`. Drop that baseline entry
for device-to-device traffic to reach the tunnel.

## Resolve internal names locally

`fallback_domains` lists suffixes the client resolves with the device's own
resolver, or the `dns_servers` you give, instead of Gateway.

```hcl
fallback_domains = {
  domains = [
    { suffix = "corp.example.com", description = "Internal zone", dns_servers = ["192.0.2.53", "192.0.2.54"] },
  ]
}
```

- `baseline_fallback_domains` (`local`, `home.arpa`, `corp` and the rest) is
  prepended unless you set `include_baseline = false`.
- A suffix has no leading dot and no scheme.
- A name covered here never reaches a Gateway resolver policy. If the DNS
  server is reachable from Cloudflare's network, a `gateway` resolver policy may
  be the better fit. See [Layer: gateway](Layer-Gateway).

## What the plan will refuse

| Message | Fix |
|---|---|
| `These split tunnel exclusions take a broad slice of the internet out of the client` | Exclude specific ranges or hosts, or use `include` mode. A wider limit is a platform change with a reason |
| `split_tunnel is in include mode with no entries` | Add the destinations that should go through Cloudflare |
| `split_tunnel.mode must be "exclude" or "include"` | Use one of those two words |
| `split_tunnel.entries[N] must set exactly one of address or host` | Give each entry one of `address` or `host`. Split an entry that has both into two |
| `...address "..." is not a CIDR range - a single address needs an explicit /32 or /128` | Add the prefix length |
| `...is not written as its network address; use "..."` | Use the value the message gives |
| `...host "..." is not a domain name` | Use a bare domain, optionally `*.`. No scheme, no path |
| `split_tunnel.entries lists the same address or host twice` | Remove the duplicate |
| `fallback_domains lists the same suffix twice` | Remove the duplicate |
| `fallback_domains[N].suffix "..." is not a domain suffix - no leading dot, no scheme` | Write `corp.example.com`, not `.corp.example.com` |
| `fallback_domains[N].dns_servers entry "..." is not an IP address` | Use a plain IP, no prefix length |

"Broad" means an exclusion wider than a /8 of routable space, such as
`0.0.0.0/0` or `2000::/3`, or a wildcard over a whole top-level domain, such as
`*.com`. Multicast, reserved and IPv6 unique local ranges are not counted.

## Before you approve

- Removing a `fallback_domains` block does not empty the list at Cloudflare. It
  drops it from state and leaves the last list in place.
- If a later plan shows the same entries reordered on every run, Cloudflare is
  returning them in a different order. Reorder them in the file to match.

## Related

- [Layer: devices](Layer-Devices)
- [Add a device profile](Devices-Add-a-Device-Profile)
- [Layer: tunnels](Layer-Tunnels)
- [Troubleshooting](Troubleshooting)
