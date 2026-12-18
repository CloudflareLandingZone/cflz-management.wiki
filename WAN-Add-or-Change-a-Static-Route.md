# Task: add or change a static route

| | |
|---|---|
| **Product** | Cloudflare WAN static routes (the Magic routing table) |
| **File you edit** | `deployment/accounts/<account>/wan.tfvars` |
| **Layer** | `wan` (tier 2, account scoped). See [Cloudflare WAN layer](Layer-WAN) |
| **Prerequisite** | The tunnels the route uses are already in `wan_ipsec_tunnels` or `wan_gre_tunnels` |

A static route tells Cloudflare which tunnel leads to one of your prefixes. Add one
route per tunnel for each prefix.

```hcl
wan_static_routes = {
  # A new network at an existing site, down both of its tunnels
  london_voice_primary = {
    prefix      = "10.11.0.0/16"
    tunnel_key  = "london_primary"
    priority    = 100
    description = "London voice VLAN, preferred path"
  }

  london_voice_secondary = {
    prefix      = "10.11.0.0/16"
    tunnel_key  = "london_secondary"
    priority    = 200
    description = "London voice VLAN, standby path"
  }
}
```

## Steps

1. Add the routes to `wan_static_routes` in `deployment/accounts/<account>/wan.tfvars`.
   Keep the routes already there.
2. Give each prefix two routes, each with a different `tunnel_key`.
3. Choose priorities. See [Active and standby, or load-sharing](#active-and-standby-or-load-sharing).
4. Open a pull request. CI's offline plan of `wan` must pass.
5. Merge. Run the Terraform Apply workflow from `main` with your account and layer
   `wan`. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
6. Read the plan. Expect one `cloudflare_magic_wan_static_route` create per new route,
   and no tunnel changes.
7. Approve the `<account>-wan-apply` environment.
8. In the `static_routes` output, check each new route's `nexthop` is the
   `customer_interface_address` of its tunnel.

The site device must also know to send traffic for the prefix back down the tunnel.
That is configured on the device, not here.

## The fields

| Field | Required | What it does |
|---|---|---|
| `prefix` | Yes | The network behind the tunnel, in CIDR. A bare address is refused |
| `tunnel_key` | One of these two | The key of a tunnel in this file. The layer works out the next hop |
| `nexthop` | One of these two | A next hop address, for a tunnel managed outside this layer |
| `priority` | No | Lower wins. Baseline `100` |
| `weight` | No | Relative share within an ECMP scope. At least `1` |
| `description` | No | Shown in the dashboard |
| `colo_names`, `colo_regions` | No | Limit the route to named Cloudflare colos or regions. Leave both out for a route the whole edge holds |

## Active and standby, or load-sharing

| You want | Set |
|---|---|
| One preferred path, one standby | Different priorities on the two routes, for example `100` and `200` |
| Traffic shared across both | The same priority on both, or leave `priority` out on both |

Health checks drive the failover. When a tunnel fails its check, Cloudflare withdraws
it and the other route takes the traffic.

## An IPv6 prefix

The tunnel needs an `interface_address6`, a /127. The layer takes the next hop from
it, the same way as for IPv4.

```hcl
wan_ipsec_tunnels = {
  bristol_primary = {
    name                = "bri-ipsec-01"
    cloudflare_endpoint = "192.0.2.30"
    customer_endpoint   = "203.0.113.30"
    interface_address   = "10.252.2.0/31"
    interface_address6  = "fd00:0:0:252::/127"
  }
  # bristol_secondary as above, with its own /31 and /127
}

wan_static_routes = {
  bristol_lan_v6_primary = {
    prefix     = "fd00:0:0:40::/64"
    tunnel_key = "bristol_primary"
    priority   = 100
  }
  bristol_lan_v6_secondary = {
    prefix     = "fd00:0:0:40::/64"
    tunnel_key = "bristol_secondary"
    priority   = 200
  }
}
```

The prefix must be IPv6 unique-local space (`fc00::/7`) unless you relax the public
prefix guardrail.

## A tunnel this layer does not manage

Use `nexthop` instead of `tunnel_key`, for example for a Cloudflare Network
Interconnect or a tunnel another team owns.

The plan refuses a `nexthop` that is not the customer end of a tunnel in this file.
Set `allow_static_routes_to_unmanaged_nexthops = true` in the account's `wan.tfvars`,
and say in the pull request which tunnel the address belongs to.

## Changing a route

The route's address in state is `<prefix> via <next hop>`.

| You change | What the plan shows |
|---|---|
| `priority`, `weight`, `description`, colos or regions | The same route address, changed |
| `prefix` or `tunnel_key` | The old route destroyed and a new one created |
| The tunnel's `interface_address` | Every route down that tunnel destroyed and created again, because the next hop moves |
| The map key only | Nothing at Cloudflare. The map key is not part of the route's address |

To move a prefix to a different tunnel without a gap, use two pull requests. Add the
new route and apply it. Then remove the old route and apply again.

Why: in one apply, the delete and the create are separate resources, and nothing
orders them.

## Removing a prefix

Delete both of its routes in the same pull request. Removing only one leaves a prefix
with one route, and the plan refuses it.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These prefixes are reachable over exactly one tunnel` | Add a second route down a different tunnel. Two routes down the same tunnel still count as one |
| `These static routes carry the default route` | List real prefixes instead of `0.0.0.0/0` or `::/0`. Set `allow_default_static_route = true` only if internet egress at the site is the design |
| `These static routes name a prefix outside private address space` | Use RFC 1918, `100.64.0.0/10` or `fc00::/7`. Set `allow_public_static_route_prefixes = true` only if the customer uses that space privately |
| `These static routes name a next hop that belongs to no tunnel in this layer` | Use `tunnel_key`, or see [A tunnel this layer does not manage](#a-tunnel-this-layer-does-not-manage) |
| `These static routes point at Cloudflare's own end of a tunnel's /31` | You wrote the tunnel's `interface_address` as a `nexthop`. Use `tunnel_key` |
| `These static routes carry an IPv6 prefix over a tunnel with no IPv6 addressing` | Add `interface_address6` to the tunnel |
| `These prefix and next hop pairs are declared more than once` | A copied route. Change its `tunnel_key` |
| `tunnel_key does not match any entry` | Use the tunnel's map key, not its `name` |
| `Each wan_static_routes entry must set exactly one of tunnel_key or nexthop` | Remove one of them |
| `Each static_routes[*].prefix must be a valid CIDR block` | Add the prefix length, for example `10.11.0.0/16` |
| `wan_static_routes keys must be lowercase alphanumeric with underscores` | Rename the key. No hyphens or capitals |

## Related

- [Cloudflare WAN layer](Layer-WAN)
- [Connect a site over Cloudflare WAN](WAN-Connect-a-Site)
- [Peer a tunnel over BGP](WAN-Peer-a-Tunnel-over-BGP)
- [Troubleshooting](Troubleshooting)
