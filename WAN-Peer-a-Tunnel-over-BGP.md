# Task: peer a tunnel over BGP

| | |
|---|---|
| **Product** | Cloudflare WAN BGP peering |
| **File you edit** | `deployment/accounts/<account>/wan.tfvars` |
| **Layer** | `wan` (tier 2, account scoped). See [Cloudflare WAN layer](Layer-WAN) |
| **Secrets** | Optional BGP MD5 keys, from the `<account>-plan` environment |
| **Prerequisite** | The tunnels exist or are added in the same change. See [Connect a site](WAN-Connect-a-Site) |

Set `bgp_customer_asn` on a tunnel and it runs a BGP session instead of relying on
static routes. Use it for a site whose internal addressing changes often enough that
a pull request per prefix is friction.

```hcl
wan_gre_tunnels = {
  manchester_primary = {
    name                = "man-gre-01"
    cloudflare_endpoint = "192.0.2.10"
    customer_endpoint   = "203.0.113.20"
    interface_address   = "10.252.1.0/31"

    bgp_customer_asn   = 65010
    bgp_extra_prefixes = ["10.30.0.0/16"]
  }

  manchester_secondary = {
    name                = "man-gre-02"
    cloudflare_endpoint = "192.0.2.10"
    customer_endpoint   = "203.0.113.21"
    interface_address   = "10.252.1.2/31"

    bgp_customer_asn = 65010
  }
}
```

The same two fields work on `wan_ipsec_tunnels`.

## The fields

| Field | What it does |
|---|---|
| `bgp_customer_asn` | The ASN on the site device. 1 to 4294967295. Setting it turns BGP on for that tunnel |
| `bgp_extra_prefixes` | Optional. Prefixes Cloudflare advertises to the device, on top of the Magic routing table |

This layer sets only these two, plus an optional session key. Everything else about
the session is configured on the device.

## Steps

1. Add `bgp_customer_asn` to each tunnel that should peer. Peer on both tunnels of a
   site.
2. Add `bgp_extra_prefixes` only if the device needs prefixes the routing table does
   not already give it.
3. If the device wants an MD5 session key, have a repository admin set
   `TF_VAR_WAN_BGP_MD5_KEYS` in the `<account>-plan` environment. See
   [The session key](#the-session-key).
4. Open a pull request. CI's offline plan of `wan` must pass.
5. Merge. Run the Terraform Apply workflow from `main` with your account and layer
   `wan`. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
6. Read the plan. Each tunnel you added BGP to should show as changing. If the plan
   says a tunnel will be replaced, stop: replacing a tunnel drops its traffic.
7. Approve the `<account>-wan-apply` environment.
8. Configure the device. The `gre_tunnels` or `ipsec_tunnels` output gives both ends
   of each /31: `customer_interface_address` and `cloudflare_interface_address`.
9. Read the `bgp_status` output in the apply job log. Expect `BGP_UP` once the device
   is configured.

The output is the state when the apply finished, so a session still coming up can
show as not up yet. `BGP_ESTABLISHING` for more than a minute or two after an apply
means the device has not accepted the session. That is the device, not this layer.

## Redundancy is on you

The plan checks that every static route prefix has two tunnels. It does not check
prefixes learned over BGP.

So peer on at least two tunnels per site. Keep their health checks on: a failed
health check is still what takes a tunnel out of the routing table.

## Static routes and BGP together

They can coexist. A tunnel that peers can also be the `tunnel_key` of a static route,
and every static route still needs its second tunnel.

When you move a site from static routes to BGP, bring the sessions up first. Remove
the static routes in a second pull request once `bgp_status` shows `BGP_UP`.

## The session key

Optional. A session with no MD5 key still peers.

| | |
|---|---|
| **Secret name** | `TF_VAR_WAN_BGP_MD5_KEYS` |
| **Environment** | `<account>-plan`. Not `<account>-wan-apply` |
| **Format** | One JSON object. Key: the tunnel's map key. Value: the MD5 key |
| **Allowed characters** | Printable ASCII. No `"`, no `?`, no whitespace control characters |

```
TF_VAR_WAN_BGP_MD5_KEYS = {"manchester_primary":"<md5 key>","manchester_secondary":"<md5 key>"}
```

Keep it out of `wan.tfvars` because it is credential-shaped. It is not a security
control: Cloudflare's documentation says MD5 is not a valid security mechanism and
the key is not treated as a secret. It stops two devices peering by accident.

Like the PSK, it reaches this layer's state in plain text. GitHub secrets cannot be
read back, so when you change one, re-enter the whole object.

## What the plan will refuse

| Message | Fix |
|---|---|
| `wan_bgp_md5_keys names keys that run no BGP session` | The secret has a key for a tunnel without `bgp_customer_asn`. Set the ASN on that tunnel, or drop the key from the secret |
| `bgp.customer_asn must be a valid 32-bit ASN` | Use a number from 1 to 4294967295, without an `AS` prefix |
| `bgp.md5_key, when set, must be non-empty printable ASCII` | Remove `"`, `?` and whitespace control characters from the key |
| `These keys name both a GRE and an IPsec tunnel` | The secret is keyed by map key, so a key must name one tunnel only. Rename one |
| `These tunnels have health checks switched off` | Keep health checks on for peering tunnels too |

The two MD5 checks need the secret, so only a live plan runs them. The offline plan
on a pull request does not.

## Related

- [Cloudflare WAN layer](Layer-WAN)
- [Connect a site over Cloudflare WAN](WAN-Connect-a-Site)
- [Add or change a static route](WAN-Add-or-Change-a-Static-Route)
- [Troubleshooting](Troubleshooting)
