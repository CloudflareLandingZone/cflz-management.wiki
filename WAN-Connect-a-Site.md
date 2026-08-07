# Task: connect a site over Cloudflare WAN

| | |
|---|---|
| **Product** | Cloudflare WAN (formerly Magic WAN) |
| **File you edit** | `deployment/accounts/<account>/wan.tfvars` |
| **Layer** | `wan` |
| **Secrets** | Pre-shared keys come from the pipeline, never the file |
| **Prerequisite** | The account has the Cloudflare WAN entitlement |

Edit `deployment/accounts/<account>/wan.tfvars`. Cloudflare WAN was called Magic
WAN until recently, and the Terraform resources still carry the old name.

A site needs two things: tunnels, and routes pointing down them.

```hcl
wan_ipsec_tunnels = {
  london_primary = {
    name                = "lon-ipsec-01"
    cloudflare_endpoint = "192.0.2.10"      # the anycast IP Cloudflare gave you
    customer_endpoint   = "203.0.113.10"    # the firewall's public IP
    interface_address   = "10.252.0.0/31"   # Cloudflare's side of the /31
  }

  london_secondary = {
    name                = "lon-ipsec-02"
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

Two tunnels, not one, and a route for the prefix down each. The plan refuses a
prefix with only one route: one tunnel is a single point of failure with a health
check attached, and there is nowhere for the traffic to go when it fails. Same
priority on both load-shares across the pair; different priorities makes the
lower one primary.

**Do not write the next hop yourself.** `tunnel_key` exists because a tunnel is
numbered from a /31 - two hosts - and the address in `interface_address` is
*Cloudflare's* end. The customer device gets the other one, and that is what a
route has to point at. Get it the wrong way round and Cloudflare accepts the
route, the dashboard shows it as configured, and the traffic disappears. The
layer does the arithmetic.

Name a tunnel in 15 characters or fewer, letters, numbers, hyphens and
underscores. Cloudflare rejects anything longer or fancier, and the name is the
tunnel's identity - renaming one destroys and recreates it, which drops the
traffic on it.

Use `wan_gre_tunnels` with the same fields for a GRE tunnel. GRE encapsulates but
does not encrypt, so it belongs on a private circuit; over the internet, use
IPsec.

## The pre-shared key does not go in the file

It reaches the pipeline as an environment secret on the account's `wan` apply
environment, keyed the same way as the tunnels:

```
TF_VAR_WAN_IPSEC_TUNNEL_PSKS = {"london_primary":"<psk>","london_secondary":"<psk>"}
```

One key per tunnel, 32 or more random characters, never reused between tunnels or
sites. Anyone holding a PSK and the two endpoint addresses can stand up the
customer end of that tunnel, and both endpoints are already in this layer's
state - so treat the key that way. Rotating one means updating the secret and
re-applying, with the far end changed at the same time, because the tunnel drops
in between.

Leave a tunnel out of that object and Cloudflare generates a key it never gives
back. That is a fine choice where the far end is configured by hand: the
dashboard becomes the only copy.

## What the plan will refuse

- **A prefix with only one route.** Add the second tunnel, or set
  `allow_single_tunnel_prefixes` in
  `deployment/layers/wan/defaults.auto.tfvars`.
- **`health_check_enabled = false`.** Health checks are the whole of the
  failover: Cloudflare withdraws an unhealthy tunnel from the routing table, and
  with them off it never does.
- **`0.0.0.0/0` or `::/0`.** A default route sends everything Cloudflare has no
  more specific route for towards the customer network.
- **A public prefix.** Cloudflare WAN routes between your own sites. Advertising
  public address space through Cloudflare is Magic Transit, which is a different
  product and is not in this repository.
- **A `nexthop` that is not one of your tunnels' customer-side addresses**, which
  is nearly always an address one out.
- **Two tunnels sharing a name, or sharing a /31.**
- **A `tunnel_key` matching nothing.**

## What is not here

Enabling Cloudflare WAN, which Cloudflare does when you buy it - there is no
resource for it, and an account without the entitlement fails every call in this
layer. Magic Transit and Magic Firewall, both deliberately out of scope. And the
configuration of the device at the customer end: a tunnel is half a tunnel until
somebody sets up the far side, and the health check is what tells you which half
you have.

## Related

- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
  — private destinations reached over WARP
- [Onboard a customer account](Accounts-Onboard-a-Customer-Account)
- [Troubleshooting](Troubleshooting)
