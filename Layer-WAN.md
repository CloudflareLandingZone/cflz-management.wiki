# Layer: Cloudflare WAN

Site-to-site tunnels into Cloudflare's network, and the routes that decide what goes
down them. Cloudflare WAN was called Magic WAN, and the Terraform resources still
carry the old name.

| | |
|---|---|
| **Product** | Cloudflare WAN (formerly Magic WAN): IPsec and GRE tunnels, BGP, static routes |
| **File you edit** | `deployment/accounts/<account>/wan.tfvars` |
| **Layer folder** | `deployment/layers/wan/` |
| **Tier/order** | Tier 2 of 3, alongside `zones`. Account scoped, touches no zone |
| **Depends on** | Nothing. It reads only `account.tfvars` and `wan.tfvars`, and makes no API lookup at plan time |
| **Module** | `terraform-cloudflare-lz-wan` (`CloudflareLandingZone/lz-wan/cloudflare`, pinned `1.0.0`) |
| **Apply environment** | `<account>-wan-apply`, token scope `Magic Transit:Edit` |
| **Secrets** | `TF_VAR_WAN_IPSEC_TUNNEL_PSKS` and `TF_VAR_WAN_BGP_MD5_KEYS`, in the `<account>-plan` environment |
| **State key** | `<account>/wan.tfstate`. Holds every supplied pre-shared key in plain text |

The token's permission group is named after Magic Transit, but it covers the
Cloudflare WAN tunnel and route API. It can delete a tunnel or move a route, so
treat its reviewer list like the one for `account_governance`.

## What this layer manages

- IPsec tunnels, one per entry in `wan_ipsec_tunnels`.
- GRE tunnels, one per entry in `wan_gre_tunnels`.
- A health check on every tunnel, declared even when it matches Cloudflare's default.
- A BGP session on any tunnel that sets `bgp_customer_asn`.
- Static routes in the Magic routing table, one per entry in `wan_static_routes`.
- The next hop of each static route, worked out from the tunnel's /31.

## What it does not manage

| Thing | Where it lives |
|---|---|
| Turning Cloudflare WAN on | Cloudflare, when the account buys it. There is no resource for it. Without it, every call in this layer fails on authorisation |
| The device at the customer end | Nobody in this repository. Configure it by hand from the outputs |
| Magic Transit (public prefixes) and Magic Firewall | Out of scope. Not in this repository |
| Cloudflare Tunnel (`cloudflared`) and WARP private routes | The `tunnels` layer, `tunnels.tfvars`. See [Tunnels layer](Layer-Tunnels) |
| Cloudflare Network Interconnects | No resource here. Reach one only as a static route `nexthop` |
| Who reaches a private app over the network | `zerotrust` layer: [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access) |

## How the pieces fit

A site needs tunnels, and routes pointing down them. A tunnel with no route carries
nothing.

1. Each tunnel is numbered from a /31 in private space. The address you write in
   `interface_address` is Cloudflare's end. The customer device takes the other one.
2. A static route names the tunnel by its key, `tunnel_key`. The layer works out the
   customer end of that /31 and uses it as the next hop.
3. Health checks tell Cloudflare when a tunnel is down. Cloudflare then withdraws it
   from the routing table and traffic moves to the next route for the prefix.

So every prefix needs two routes down two tunnels, and every tunnel needs its health
check on. The plan refuses anything else unless you switch the guardrail off.

## IPsec or GRE

| | IPsec (`wan_ipsec_tunnels`) | GRE (`wan_gre_tunnels`) |
|---|---|---|
| Encrypted | Yes | No. It encapsulates only |
| Use it over | The public internet | A private circuit or a Cloudflare Network Interconnect |
| `customer_endpoint` | Optional. Leave it out for a dynamic address | Required |
| Pre-shared key | Yes, from the environment | None |
| Extra fields | `replay_protection`, `custom_remote_identity_label` | `mtu` (576 to 1476), `ttl` |

GRE and IPsec tunnels share one name space on the account. A `name` must be unique
across both, and a key must not appear in both maps.

## Secrets

Neither secret ever goes in a `.tfvars` file. Both live in the **`<account>-plan`**
environment, not the apply one.

Why the plan environment: the plan step reads `TF_VAR_*`, and the apply runs the
saved plan without reading them again.

| Secret | Becomes | Keyed by | When to set it |
|---|---|---|---|
| `TF_VAR_WAN_IPSEC_TUNNEL_PSKS` | `wan_ipsec_tunnel_psks` | The key in `wan_ipsec_tunnels` | When you want to choose each IPsec tunnel's key |
| `TF_VAR_WAN_BGP_MD5_KEYS` | `wan_bgp_md5_keys` | The key of a tunnel that sets `bgp_customer_asn` | When a BGP peer wants a session key |

- Both are optional. The pipeline exports each one only when it is set.
- Leave a tunnel out of the PSK object and Cloudflare generates a key it never
  returns. The dashboard is then the only copy.
- Every supplied PSK sits in plain text in this layer's state and in the saved plan.
  A PSK plus the two endpoints, also in state, is enough to stand up the customer
  end of a tunnel. Treat a leak of `wan` state as a network compromise.
- The `<account>-plan` environment has no reviewer gate. Anyone who can dispatch a
  plan can reach these values.

Full details, including rotation, are in
[Connect a site](WAN-Connect-a-Site#the-pre-shared-key-does-not-go-in-the-file).

## Inputs at a glance

Set in `wan.tfvars`, except where the table says otherwise. The full reference is the
`description` block of each variable in `deployment/layers/wan/variables.tf`, and in
the module's `variables.tf`.

| Input | What it is for |
|---|---|
| `cloudflare_account_id` | The account. From `account.tfvars`, as for every layer |
| `wan_ipsec_tunnels` | IPsec tunnels. Key: lowercase letters, digits, underscores |
| `wan_gre_tunnels` | GRE tunnels. Same key rules |
| `wan_static_routes` | Static routes. Each sets `prefix` and one of `tunnel_key` or `nexthop` |
| `wan_ipsec_tunnel_psks` | Secret. IPsec pre-shared keys, from the `<account>-plan` environment |
| `wan_bgp_md5_keys` | Secret. BGP session keys, from the `<account>-plan` environment |
| `default_tunnel_health_check_enabled` | Baseline `true`. Health checks for a tunnel that says nothing |
| `default_tunnel_health_check_rate` | Baseline `mid`. One of `low`, `mid`, `high` |
| `default_tunnel_health_check_type` | Baseline `reply`. One of `reply`, `request` |
| `default_tunnel_health_check_direction` | Baseline `unidirectional`. One of `unidirectional`, `bidirectional` |
| `default_gre_tunnel_mtu` | `null` leaves Cloudflare's 1476. Otherwise 576 to 1476 |
| `default_gre_tunnel_ttl` | `null` leaves Cloudflare's default. Otherwise 1 to 255 |
| `default_ipsec_replay_protection` | `null` leaves Cloudflare's default. Set `false` only for a device that cannot cope |
| `default_automatic_return_routing` | `null` leaves Cloudflare's default. Replies follow the tunnel they arrived on |
| `default_static_route_priority` | Baseline `100`. Lower wins |
| `allow_*` | Five guardrail switches, all `false`. See below |

The `default_*` and `allow_*` baselines live in
`deployment/layers/wan/defaults.auto.tfvars` and apply to every account. Setting one
in an account's `wan.tfvars` overrides it for that account only. Review that as a
policy exception.

Each tunnel can override the health check with `health_check_enabled`,
`health_check_rate`, `health_check_type`, `health_check_direction` and
`health_check_target`.

## Outputs

Terraform prints these under `Outputs:` at the end of the `Terraform apply` step, in
the `<account>-wan-apply` job log.

| Output | What it tells you |
|---|---|
| `ipsec_tunnels` | Per tunnel name: ID, endpoints, `customer_interface_address`, `cloudflare_interface_address`, `psk_last_generated_on`. Never the PSK |
| `gre_tunnels` | The same for GRE tunnels, plus `mtu` |
| `static_routes` | Per route: ID, prefix, resolved `nexthop`, priority. Check each next hop is the customer end |
| `bgp_status` | Session state per peering tunnel. Expect `BGP_UP` a minute or two after an apply |
| `tunnel_names_by_key` | Key in `wan.tfvars` to tunnel name in the dashboard |

## Guardrails

### Switches you can turn off

Each of these fails the plan by default. Set the switch to `true` in the account's
`wan.tfvars`, on a pull request that says why.

| Message | Switch | Fix without the switch |
|---|---|---|
| `These tunnels have health checks switched off` | `allow_tunnels_without_health_checks` | Remove `health_check_enabled = false`. Without checks, a dead tunnel is never withdrawn |
| `These static routes carry the default route` | `allow_default_static_route` | List the prefixes the sites own instead of `0.0.0.0/0` or `::/0` |
| `These static routes name a prefix outside private address space` | `allow_public_static_route_prefixes` | Use RFC 1918, RFC 6598 (`100.64.0.0/10`) or IPv6 unique-local (`fc00::/7`). Public space is Magic Transit |
| `These prefixes are reachable over exactly one tunnel` | `allow_single_tunnel_prefixes` | Add a second route for the prefix down a second tunnel |
| `These static routes name a next hop that belongs to no tunnel in this layer` | `allow_static_routes_to_unmanaged_nexthops` | Use `tunnel_key`. The usual cause is an address one out |

### Mistakes the plan refuses outright

| Message | Fix |
|---|---|
| `wan_ipsec_tunnels keys must be lowercase alphanumeric with underscores` | Same for `wan_gre_tunnels` and `wan_static_routes`. No hyphens or capitals in a key |
| `These keys name both a GRE and an IPsec tunnel` | Rename one. Keys are resolved across both maps |
| `tunnel_key does not match any entry` | Fix the typo. It is the map key, not the tunnel `name` |
| `Each wan_static_routes entry must set exactly one of tunnel_key or nexthop` | Remove one of them |
| `wan_ipsec_tunnel_psks names keys that are not IPsec tunnels` | The PSK secret has a key with no IPsec tunnel. Fix the secret, or the tunnel key. GRE takes no PSK |
| `wan_bgp_md5_keys names keys that run no BGP session` | Set `bgp_customer_asn` on that tunnel, or drop the key from the secret |
| `Each ipsec_tunnels[*].psk, when set, must be at least 16 characters` | Use 32 or more random characters |
| `Each ipsec_tunnels[*].name must be 1-15 characters` | Also for `gre_tunnels`. Letters, digits, `_` and `-` only |
| `Two tunnels share a name` | Names are unique across GRE and IPsec |
| `Two tunnels are numbered from the same /31` | Give each tunnel its own /31 |
| `interface_address must be an IPv4 /31` | Write it as a /31, for example `10.252.0.0/31` |
| `interface_address must come from private space` | `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16` |
| `interface_address6, when set, must be an IPv6 /127` | Use a /127 |
| `cloudflare_endpoint must be a bare IPv4 address` | No prefix length. Same for `customer_endpoint` |
| `These static routes carry an IPv6 prefix over a tunnel with no IPv6 addressing` | Give the tunnel an `interface_address6` |
| `These static routes point at Cloudflare's own end of a tunnel's /31` | Use `tunnel_key` |
| `These prefix and next hop pairs are declared more than once` | A copied route. Point the second one down a different tunnel |
| `These tunnels set a bidirectional health check and a target` | Drop `health_check_target`, or use `unidirectional` |
| `bgp.customer_asn must be a valid 32-bit ASN` | 1 to 4294967295 |
| `bgp.md5_key, when set, must be non-empty printable ASCII` | No `"`, `?` or whitespace control characters |

The PSK and MD5 checks need the secrets, so they only run in a live plan. The offline
plan CI runs on a pull request does not see them.

## Related

- [Connect a site over Cloudflare WAN](WAN-Connect-a-Site)
- [Add or change a static route](WAN-Add-or-Change-a-Static-Route)
- [Peer a tunnel over BGP](WAN-Peer-a-Tunnel-over-BGP)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
