# Task: connect a site over Cloudflare WAN

| | |
|---|---|
| **Product** | Cloudflare WAN (formerly Magic WAN) |
| **File you edit** | `deployment/accounts/<account>/wan.tfvars` |
| **Layer** | `wan` (tier 2, account scoped). See [Cloudflare WAN layer](Layer-WAN) |
| **Secrets** | Pre-shared keys come from the `<account>-plan` environment, never the file |
| **Prerequisite** | The account has the Cloudflare WAN entitlement, and the `<account>-wan-apply` environment exists |

A site needs two things: tunnels, and routes pointing down them. Use IPsec over the
internet. The example is one site with two circuits.

```hcl
wan_ipsec_tunnels = {
  london_primary = {
    name                = "lon-ipsec-01"
    description         = "London HQ, primary circuit"
    cloudflare_endpoint = "192.0.2.10"      # the anycast IP Cloudflare gave the account
    customer_endpoint   = "203.0.113.10"    # the site device's public IP
    interface_address   = "10.252.0.0/31"   # Cloudflare's end of the /31
  }

  london_secondary = {
    name                = "lon-ipsec-02"
    description         = "London HQ, secondary circuit"
    cloudflare_endpoint = "192.0.2.10"
    customer_endpoint   = "203.0.113.11"    # the second circuit
    interface_address   = "10.252.0.2/31"
  }
}

wan_static_routes = {
  london_lan_primary = {
    prefix     = "10.10.0.0/16"
    tunnel_key = "london_primary"
    priority   = 100
  }

  london_lan_secondary = {
    prefix     = "10.10.0.0/16"
    tunnel_key = "london_secondary"
    priority   = 200
  }
}
```

## Before you start

Collect these. None of them is yours to invent.

| Value | Where it comes from |
|---|---|
| `cloudflare_endpoint` | Cloudflare allocates the anycast IPs to the account |
| `customer_endpoint` | The public IP of the device on each circuit. Optional for IPsec: leave it out for a dynamic address |
| `interface_address` | A /31 per tunnel from `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16`, not used by any other tunnel |
| The site's prefixes | The private networks behind the device |

## Steps

1. Add two tunnels to `wan_ipsec_tunnels` in `deployment/accounts/<account>/wan.tfvars`.
   One per circuit or device.
2. Add two routes per prefix to `wan_static_routes`, one down each tunnel. Use
   `tunnel_key`, never a hand-written next hop.
3. Decide how each tunnel gets its pre-shared key (PSK). See
   [the pre-shared key](#the-pre-shared-key-does-not-go-in-the-file) below.
4. If you are supplying PSKs, have a repository admin update
   `TF_VAR_WAN_IPSEC_TUNNEL_PSKS` in the `<account>-plan` environment before the
   apply runs.
5. Open a pull request. CI runs an offline plan of the `wan` layer for the account.
   It must pass.
6. Optional: dispatch the Terraform Plan workflow against your branch, with your
   account and layer `wan`, for a live plan. Only a live plan checks the PSKs.
7. Merge. Then run the Terraform Apply workflow from `main` with your account and
   layer `wan`. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
8. Read the plan. Expect two `cloudflare_magic_wan_ipsec_tunnel` and two
   `cloudflare_magic_wan_static_route` creates, and nothing else.
9. Approve the `<account>-wan-apply` environment.
10. Open the apply job log and read the outputs. `ipsec_tunnels` gives each tunnel's
    `customer_interface_address`. `static_routes` shows each route's `nexthop`, which
    must match it.
11. Configure the site device: the PSK, the tunnel's customer interface address and
    Cloudflare's endpoint. Then watch the tunnel health in the dashboard.

A tunnel is half a tunnel until somebody sets up the far end. The health check tells
you which half you have.

## Two tunnels, not one

The plan refuses a prefix with only one route.

Why: one tunnel is a single point of failure. The health check notices it fail, and
there is nowhere for the traffic to go.

| You want | Set |
|---|---|
| Active and standby | Different `priority` on the two routes. Lower wins: `100` and `200` |
| Load-sharing across both | The same `priority`, or leave it out on both (baseline `100`) |

## The next hop is worked out for you

Write Cloudflare's end of the /31 in `interface_address`. The device takes the other
address. In the example, Cloudflare is `10.252.0.0` and the London device is
`10.252.0.1` on the first tunnel.

A route must point at the device's address. Cloudflare accepts a route to its own
end, shows it as configured, and drops the traffic. `tunnel_key` does the arithmetic
so nobody gets it the wrong way round.

## Naming

| Field | Rule | Changing it later |
|---|---|---|
| Map key, for example `london_primary` | Lowercase letters, digits, underscores | The PSK secret, any MD5 key and every `tunnel_key` refer to it. Change them together |
| `name`, for example `lon-ipsec-01` | 1 to 15 letters, digits, `_` or `-`. Unique across GRE and IPsec | Destroys and recreates the tunnel, which drops its traffic |

## The pre-shared key does not go in the file

A PSK is the whole of a tunnel's authentication. It lives in a GitHub Environment
secret, and only the pipeline can read it.

### Where it goes

| | |
|---|---|
| **Secret name** | `TF_VAR_WAN_IPSEC_TUNNEL_PSKS` |
| **Environment** | `<account>-plan`. Not `<account>-wan-apply` |
| **Format** | One JSON object. Key: the tunnel's key in `wan_ipsec_tunnels`. Value: its PSK |
| **Who sets it** | Somebody with admin rights on the repository |

```
TF_VAR_WAN_IPSEC_TUNNEL_PSKS = {"london_primary":"<psk>","london_secondary":"<psk>"}
```

Use the map key (`london_primary`), not the tunnel `name` (`lon-ipsec-01`).

### What the pipeline does with it

1. The plan step of `_terraform-run.yml` exports it as `TF_VAR_wan_ipsec_tunnel_psks`,
   for the `wan` layer only, and only when the secret is set.
2. The layer looks up each IPsec tunnel's key in it. No entry means no PSK is sent.
3. The variable is marked sensitive, so the value is hidden in the plan output and
   log. No output carries a PSK.
4. The apply runs the saved plan. It never reads the secret again.

### Rules for the key

- At least 32 random characters. The plan refuses fewer than 16.
- One key per tunnel. Never reuse one between tunnels or sites.
- A JSON object needs `"` and `\` escaped. Letters and digits avoid that.
- Every key in the object must be an IPsec tunnel in this account. A key for a GRE
  tunnel, or a typo, fails the plan.

### What it costs to supply one

The PSK ends up in plain text in this layer's state, `<account>/wan.tfstate`, and in
the saved plan file. Marking it sensitive does not encrypt state.

Anyone with a PSK and the two endpoints can stand up the customer end of that
tunnel, and both endpoints are in the same state. If `wan` state leaks, rotate every
PSK in it, at both ends.

The `<account>-plan` environment has no reviewer gate. Anyone who can dispatch a plan
can reach the secret.

### Or let Cloudflare generate it

Leave a tunnel out of the object, or do not set the secret at all. Cloudflare then
generates a PSK and never returns it to Terraform.

That suits a device configured by hand: copy the key from the dashboard. The
dashboard is then the only copy.

### Rotate a key

The tunnel drops between the apply and the device change. Plan both ends for the
same window.

1. Generate the new key.
2. Replace `TF_VAR_WAN_IPSEC_TUNNEL_PSKS` in `<account>-plan` with the full object.
   GitHub secrets cannot be read back, so re-enter every tunnel's key, not just the
   one you are rotating.
3. Run the Terraform Apply workflow from `main`, with your account and layer `wan`.
   No code change is needed.
4. Read the plan. Only the rotated tunnel should change. If another tunnel changes,
   its entry is missing or different in the secret. Stop.
5. Approve, then change the key on the device.
6. Check `psk_last_generated_on` for that tunnel in the `ipsec_tunnels` output. It
   moves when the key changes.

## Optional per tunnel

| Field | Use it when |
|---|---|
| `interface_address6` | The tunnel also carries IPv6. A /127, and an IPv6 route needs it |
| `custom_remote_identity_label` | The device cannot present the generated IKE ID. Give one DNS label; the module builds `<label>.<account id>.custom.ipsec.cloudflare.com` |
| `replay_protection` | Set `false` only for a device that reorders enough to trip it |
| `health_check_type = "request"` with `health_check_target` | You want the check to prove something behind the device answers |
| `bgp_customer_asn` | The site peers over BGP. See [Peer a tunnel over BGP](WAN-Peer-a-Tunnel-over-BGP) |

## A GRE tunnel instead

Use `wan_gre_tunnels` with the same fields. `customer_endpoint` is required and there
is no PSK.

GRE encapsulates but does not encrypt. Use it on a private circuit or a Cloudflare
Network Interconnect, never over the internet.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These prefixes are reachable over exactly one tunnel` | Add the second tunnel and route. For a lab or a first-tunnel bring-up, set `allow_single_tunnel_prefixes = true` in the account's `wan.tfvars` and say why in the pull request |
| `These tunnels have health checks switched off` | Remove `health_check_enabled = false`. Health checks are the whole of the failover |
| `These static routes carry the default route` | List the site's prefixes instead of `0.0.0.0/0` or `::/0` |
| `These static routes name a prefix outside private address space` | Cloudflare WAN routes between your own sites. Public space is Magic Transit, which is not in this repository |
| `These static routes name a next hop that belongs to no tunnel in this layer` | Use `tunnel_key`. A hand-written next hop is nearly always one address out |
| `wan_ipsec_tunnel_psks names keys that are not IPsec tunnels` | A key in the secret matches no IPsec tunnel. Fix the secret or the tunnel key |
| `Each ipsec_tunnels[*].psk, when set, must be at least 16 characters` | Use a longer key |
| `Two tunnels share a name` | Pick another `name`. GRE and IPsec share one name space |
| `Two tunnels are numbered from the same /31` | Give each tunnel its own /31 |
| `tunnel_key does not match any entry` | Use the tunnel's map key, not its `name` |

The full list is on the [Cloudflare WAN layer](Layer-WAN#guardrails) page.

## What is not here

- Enabling Cloudflare WAN. Cloudflare does that when the account buys it. Without it,
  every call in this layer fails on authorisation.
- Magic Transit and Magic Firewall. Both are out of scope.
- The device at the customer end.

## Related

- [Cloudflare WAN layer](Layer-WAN)
- [Add or change a static route](WAN-Add-or-Change-a-Static-Route)
- [Peer a tunnel over BGP](WAN-Peer-a-Tunnel-over-BGP)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Onboard a customer account](Accounts-Onboard-a-Customer-Account)
- [Troubleshooting](Troubleshooting)
