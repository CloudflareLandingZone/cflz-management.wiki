# Task: route a private network to WARP clients

| | |
|---|---|
| **Product** | Cloudflare Tunnel private networks, Cloudflare Mesh |
| **File you edit** | `deployment/accounts/<account>/tunnels.tfvars` |
| **Layer** | `tunnels` (tier 3) |
| **Prerequisite** | None. Private routes read no zone |
| **Also needed** | A split tunnel that sends the range through the client, and a policy for who may use it |

Add a route that sends a private range down a tunnel, then open a pull request.
Devices running the Cloudflare One Client (WARP) can then reach that range through the tunnel's connector.

```hcl
cloudflare_tunnels = {
  office = {
    name = "office-01"
  }
}

tunnel_routes = {
  office_lan = {
    network    = "10.60.0.0/16"
    tunnel_key = "office"
    comment    = "Office LAN"
  }
}
```

A tunnel used only for private routes needs no `ingress` rules and no zone.

## Steps

1. **Pick the tunnel or Mesh node** the range sits behind. Add a new tunnel entry if there is none.
2. **Add the route** to `tunnel_routes`. Give exactly one of `tunnel_key` or `mesh_node_key`.
3. **Write `network` as a CIDR network address**, such as `10.60.0.0/16`. One host is `/32`.
4. **Check the address space overlaps nothing** already routed. If it does, see [Overlapping ranges](#overlapping-ranges).
5. **Open the pull request** and read the plan. Approve the apply.
6. **Install the connector** if the tunnel is new. See [Install the connector for a tunnel](Tunnels-Install-the-Connector-for-a-Tunnel).
7. **Make sure devices send the range to Cloudflare.** See below.
8. **Decide who may use it.** See below.

## Devices must send the range through the client

The platform's default split tunnel excludes private ranges such as `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`.
While that is so, a device keeps traffic for the range local and never uses the route.

Fix it in `devices.tfvars`: a device profile with `include_baseline = false` in its `split_tunnel`, listing only the ranges that should stay local.
`deployment/accounts/account_a/devices.tfvars` has a worked example. See [Change a split tunnel](Devices-Change-a-Split-Tunnel).

## A route is not an access policy

A route makes a range reachable by an enrolled **device**, not by a person.
Restrict who may use it with a Gateway network policy, or an Access application with a private destination (`extra_destinations` with `type = "private"`, see [Put an application behind Access](Zero-Trust-Protect-an-Application-with-Access)).

## Overlapping ranges

Two sites that both use `172.16.10.0/24` cannot share the default virtual network.
Put the second site's copy in a virtual network of its own.

```hcl
tunnel_virtual_networks = {
  manchester = {
    name    = "man-dc"
    comment = "Manchester DC - overlaps London's server range"
  }
}

tunnel_routes = {
  london_servers = {
    network    = "172.16.10.0/24"
    tunnel_key = "london_dc"
  }

  manchester_servers = {
    network             = "172.16.10.0/24"
    tunnel_key          = "manchester_dc"
    virtual_network_key = "manchester"
  }
}
```

- A route with no virtual network lands in the account's built-in `default` network.
- Use `virtual_network_id` instead of `virtual_network_key` for a virtual network managed outside this layer.
- The `virtual_networks` output gives the IDs an Access private destination or a WARP profile needs.
- Think before setting `is_default_network = true`. It changes where every unscoped route resolves, for every user at once.
- Renaming a virtual network recreates it and every route scoped to it.

## Routing through a Mesh node

A Mesh node carries traffic both ways, so hosts behind it can also reach WARP devices and other sites.
Use `mesh_node_key` instead of `tunnel_key`.

```hcl
mesh_nodes = {
  leeds_branch = {
    name = "leeds-branch-01"
  }
}

tunnel_routes = {
  leeds_lan = {
    network       = "10.70.0.0/16"
    mesh_node_key = "leeds_branch"
    comment       = "Leeds branch LAN, through the Mesh node"
  }
}
```

The apply token needs `Cloudflare One Connector: WARP Write` for Mesh nodes. A token created before Mesh support may lack it.
If the node already exists in the dashboard, adopt it first: see [Adopting a node made in the dashboard](Tunnels-Install-the-Connector-for-a-Tunnel#adopting-a-node-made-in-the-dashboard).

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `These tunnel routes carry the default route` | List the ranges the site owns. `0.0.0.0/0` would make one connector the internet exit for every device. |
| `These tunnel routes name a range outside private address space` | Use RFC 1918, RFC 6598 or IPv6 unique-local ranges. A genuine public range needs `allow_public_tunnel_route_prefixes = true` on its own pull request. |
| `These networks are routed more than once within the same virtual network` | Put the overlapping copy in its own virtual network. |
| `Each tunnel_routes entry must set exactly one of tunnel_key or mesh_node_key` | Give one of the two. |
| `tunnel_key does not match any entry in cloudflare_tunnels` | Use a tunnel key that exists. The valid keys are listed. |
| `mesh_node_key does not match any entry in mesh_nodes` | Use a Mesh node key that exists. |
| `virtual_network_key does not match any entry in tunnel_virtual_networks` | Use a declared key, an ID, or neither. |
| `A tunnel_routes entry sets both virtual_network_key and virtual_network_id` | Keep one. |
| `Each routes[*].network must be a CIDR range` | Add the prefix length, `/32` for one host. |
| `Each IPv4 routes[*].network must be written as its network address` | `10.20.0.0/16`, not `10.20.1.5/16`. |
| `Each routes[*].comment must be 100 characters or fewer` | Shorten the comment. |
| `More than one virtual_networks entry sets is_default_network` | Only one may. |

## Related

- [Layer: tunnels](Layer-Tunnels)
- [Install the connector for a tunnel](Tunnels-Install-the-Connector-for-a-Tunnel)
- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
- [Change a split tunnel](Devices-Change-a-Split-Tunnel)
- [Connect a site over Cloudflare WAN](WAN-Connect-a-Site): the other way to join a site, with IPsec or GRE
- [Troubleshooting](Troubleshooting)
