# Layer: tunnels

| | |
|---|---|
| **Product** | Cloudflare Tunnel, Cloudflare Mesh, private network routes |
| **File you edit** | `deployment/accounts/<account>/tunnels.tfvars` |
| **Also reads** | `account.tfvars` (account ID) and `zones.tfvars` (zone inventory) |
| **Layer folder** | `deployment/layers/tunnels/` |
| **Tier / order** | Tier 3: planned after tier 2 (`zones`) has applied |
| **Depends on** | `zones`, only for public hostnames. The zone must already exist |
| **Module** | [`terraform-cloudflare-lz-tunnel`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-tunnel) `2.0.0` |
| **Apply environment** | `<account>-tunnels-apply`, with required reviewers |

This layer decides **what** is reachable through Cloudflare. It does not decide **who** may reach it.
That is the `zerotrust` layer, kept separate on purpose so one cannot loosen the other.

## What this layer manages

- Cloudflare Tunnels (`cloudflared` connectors), one per entry in `cloudflare_tunnels`.
- The remote configuration of each tunnel: its ingress rules and origin settings.
- The proxied DNS record for each public hostname, a CNAME to `<tunnel-id>.cfargotunnel.com`.
- Cloudflare Mesh nodes (the API still calls them WARP Connectors).
- Virtual networks, for sites whose address ranges overlap.
- Private network routes: which range a WARP client reaches through which tunnel or Mesh node.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The connector token, and running `cloudflared` on a host | Nobody in this repository. See [Install the connector for a tunnel](Tunnels-Install-the-Connector-for-a-Tunnel) |
| Who may open a public hostname | An Access application in `zerotrust.tfvars`. See [Put an application behind Access](Zero-Trust-Protect-an-Application-with-Access) |
| Who may use a private route | A Gateway network policy, or an Access application with a private destination |
| Whether a WARP device sends a private range to Cloudflare at all | The device profile's split tunnel, in `devices.tfvars`. See [Layer: devices](Layer-Devices) |
| Other DNS records in the zone | `dns.tfvars`. See [Layer: DNS](Layer-DNS) |
| Cloudflare WAN (IPsec and GRE site tunnels) | `wan.tfvars`. See [Connect a site over Cloudflare WAN](WAN-Connect-a-Site) |

### DNS for public hostnames is created here

Every ingress rule with a `zone_key` gets its proxied CNAME from this layer, in the same apply as the tunnel.
Do **not** also put that hostname in `dns.tfvars`. Cloudflare refuses a second record of the same name, so one of the two applies fails.

## The connector token never passes through Terraform

- No tunnel secret is sent. Cloudflare generates one and never returns it.
- The layer never reads the connector token.
- State, outputs and the plan summary hold nothing that can run a connector.
- The `tunnels` apply environment has no `TF_VAR_` secret.

After the apply, somebody fetches the token and puts it on the host.
The steps are on [Install the connector for a tunnel](Tunnels-Install-the-Connector-for-a-Tunnel).

## Inputs at a glance

In `tunnels.tfvars`:

| Input | What it is for |
|---|---|
| `cloudflare_tunnels` | Tunnels by logical key. Each has a `name`, and optionally `ingress` rules (public hostnames), `config_src`, `catch_all_service` and tunnel-wide `origin_request` settings. |
| `mesh_nodes` | Cloudflare Mesh nodes by logical key: `name`, and `ha` (default `false`). |
| `mesh_node_import_ids` | Adopts a Mesh node that already exists (made in the dashboard) instead of creating a duplicate. Logical key to existing node ID. |
| `tunnel_virtual_networks` | Extra virtual networks, for overlapping address space: `name`, `comment`, `is_default_network`. |
| `tunnel_routes` | Private routes: `network` (CIDR), exactly one of `tunnel_key` or `mesh_node_key`, and optionally `virtual_network_key` or `virtual_network_id`, and `comment`. |

Shared with other layers:

| Input | File |
|---|---|
| `cloudflare_account_id` | `account.tfvars` |
| `zones` | `zones.tfvars`. Only zones a public hostname names are looked up |

Platform defaults in `deployment/layers/tunnels/defaults.auto.tfvars`:

| Setting | Default | Effect |
|---|---|---|
| `default_tunnel_config_src` | `"cloudflare"` | Ingress rules in this repository are what every connector runs. A dashboard edit shows as drift. |
| `default_catch_all_service` | `"http_status:404"` | A request matching no rule gets a 404. |
| `allow_no_tls_verify` | `false` | Refuses `no_tls_verify = true`. |
| `allow_unmanaged_tunnel_hostnames` | `false` | Refuses an ingress rule with no `zone_key`. |
| `allow_default_tunnel_route` | `false` | Refuses `0.0.0.0/0` and `::/0` routes. |
| `allow_public_tunnel_route_prefixes` | `false` | Refuses routes outside RFC 1918, RFC 6598 and IPv6 unique-local space. |

Full reference: the `description` blocks in `deployment/layers/tunnels/variables.tf`.

## Things that replace a tunnel

A replaced tunnel gets a new ID and a new token. Every connector running the old one disconnects until somebody installs the new token.

| Change | Result |
|---|---|
| Change a tunnel's `name` | Tunnel destroyed and recreated |
| Change a tunnel's `config_src` | Tunnel replaced |
| Change a Mesh node's `name` | Node destroyed and recreated |
| Change a Mesh node's `ha` | Node replaced |
| Rename a virtual network | Network recreated, with every route scoped to it |

The logical key (the map key) is only a handle. The module tracks tunnels, nodes and virtual networks by their lower-cased `name`, so renaming a key alone should plan no change. Read the plan to confirm.

## Guardrails

Layer checks (`preflight.tf` and `variables.tf`):

| Message starts with | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | Use a key from `zones.tfvars`. The valid keys are listed in the message. |
| `A tunnel hostname is not inside the zone it references` | Fix the hostname or the `zone_key` so the hostname sits in that zone's domain. |
| `These tunnels are locally managed but declare ingress rules` | Remove the rules, or set `config_src = "cloudflare"`. |
| `tunnel_key does not match any entry in cloudflare_tunnels` | Use a tunnel key that exists. |
| `mesh_node_key does not match any entry in mesh_nodes` | Use a Mesh node key that exists. |
| `virtual_network_key does not match any entry in tunnel_virtual_networks` | Use a declared key, `virtual_network_id` for one managed elsewhere, or neither for the default. |
| `These origin settings switch off certificate verification` | Use `ca_pool` or `origin_server_name` instead of `no_tls_verify`. |
| `These ingress rules name no zone_key` | Add the `zone_key`. Only if the record really lives elsewhere, set `allow_unmanaged_tunnel_hostnames = true`. |
| `These tunnel routes carry the default route` | List the ranges the site owns. |
| `These tunnel routes name a range outside private address space` | Check for a typo. A real public range needs `allow_public_tunnel_route_prefixes = true` on its own pull request. |
| `Each tunnel_routes entry must set exactly one of tunnel_key or mesh_node_key` | Give one, not both and not neither. |
| `A tunnel_routes entry sets both virtual_network_key and virtual_network_id` | Keep one. |
| `Two cloudflare_tunnels entries share a name` | Names are compared lower-cased and trimmed. Make each unique. |
| `Two mesh_nodes entries share a name` | Make each unique. |
| `Every mesh_node_import_ids key must match an entry in mesh_nodes` | Declare the node in `mesh_nodes` first. |
| `mesh_node_import_ids values must be Mesh node IDs` | Use the node's lower-case UUID. |
| `... keys must be lowercase alphanumeric with underscores` | Rename the map key, for example `london_dc`. |

Module checks (`terraform-cloudflare-lz-tunnel`):

| Message starts with | Fix |
|---|---|
| `Each tunnels[*].ingress[*].hostname must be a fully-qualified hostname` | No scheme, port or path. A path goes in `path`. |
| `Each tunnels[*].ingress[*].service must be a URL using http, https, tcp, ssh, rdp, smb, unix or unix+tls` | For example `http://grafana.internal:3000`, or `http_status:404`. |
| `A tunnels[*].ingress list repeats a hostname and path pair` | Delete the second rule. It could never match. |
| `The same ingress hostname appears in more than one tunnel` | Keep the hostname in one tunnel. For redundancy, run more connectors on that tunnel. |
| `Rules for the same hostname within a tunnel disagree on zone_id` | Give every rule for that hostname the same `zone_key`. |
| `Each origin_request.access must name the Zero Trust team_name` | Set `team_name` and at least one AUD tag in `aud_tags`. |
| `These networks are routed more than once within the same virtual network` | Put the second site's copy in its own virtual network. |
| `Each routes[*].network must be a CIDR range` | Write `10.20.0.0/16`. A single address needs `/32` or `/128`. |
| `Each IPv4 routes[*].network must be written as its network address` | `10.20.0.0/16`, not `10.20.1.5/16`. |
| `Each routes[*].comment must be 100 characters or fewer` | Shorten the comment. |
| `More than one virtual_networks entry sets is_default_network` | Only one may. |

## Apply token

The `<account>-tunnels-apply` token needs:

- `Cloudflare Tunnel:Edit` at account scope.
- `Cloudflare One Connector: WARP Write`, only if `mesh_nodes` is set.
- `Zone:Read` and `DNS:Edit`, only if an ingress rule names a `zone_key`.

That token can publish any internal service and fetch the token of any tunnel on the account.
Give its environment the same reviewer list as `zerotrust`.

## Related

- [Publish an internal app on a public hostname](Tunnels-Publish-an-Internal-App-on-a-Public-Hostname)
- [Install the connector for a tunnel](Tunnels-Install-the-Connector-for-a-Tunnel)
- [Route a private network to WARP clients](Tunnels-Route-a-Private-Network-to-WARP-Clients)
- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
