# Task: publish an internal app on a public hostname

| | |
|---|---|
| **Product** | Cloudflare Tunnel |
| **File you edit** | `deployment/accounts/<account>/tunnels.tfvars` |
| **Layer** | `tunnels` (tier 3) |
| **Prerequisite** | The zone already exists in `zones.tfvars` and has been applied |
| **Pair it with** | An Access application in `zerotrust.tfvars` |
| **After the apply** | Somebody installs the connector on a host. Terraform does not |

Add an ingress rule to a tunnel in `deployment/accounts/<account>/tunnels.tfvars`, then open a pull request.
The layer creates the tunnel, its configuration and the DNS record in one apply.

```hcl
cloudflare_tunnels = {
  london_dc = {
    name = "lon-dc-01"

    ingress = [
      {
        hostname = "grafana.example.com"
        zone_key = "primary"
        service  = "http://grafana.internal:3000"
      },
    ]
  }
}
```

## Steps

1. **Pick or add a tunnel.** Add a rule to an existing tunnel's `ingress` list, or add a new tunnel entry with a unique `name`.
2. **Write the rule.** `hostname` is the public name, `zone_key` is a key from `zones.tfvars`, `service` is where `cloudflared` sends the request.
3. **Do not add the hostname to `dns.tfvars`.** This layer creates the proxied CNAME to `<tunnel-id>.cfargotunnel.com` itself.
4. **Protect it.** Add an Access application for the same hostname in `zerotrust.tfvars`. See [Put an application behind Access](Zero-Trust-Protect-an-Application-with-Access).
5. **Open the pull request** and read the plan. Expect a tunnel (if new), its config, and one `cloudflare_dns_record` per new hostname.
6. **Approve the apply.**
7. **Install the connector**, if this is a new tunnel. Until then the hostname has nowhere to go. See [Install the connector for a tunnel](Tunnels-Install-the-Connector-for-a-Tunnel).

A hostname is reachable by anybody on the internet unless an Access application covers it.
This layer cannot see the `zerotrust` layer, so it cannot check that for you.

## Rule order matters

Rules are evaluated top to bottom and the first match wins.
Put a path-specific rule above the bare hostname it narrows.

```hcl
ingress = [
  {
    hostname = "grafana.example.com"
    zone_key = "primary"
    path     = "^/api/"
    service  = "http://grafana-api.internal:3000"
  },
  {
    hostname = "grafana.example.com"
    zone_key = "primary"
    service  = "http://grafana.internal:3000"
  },
]
```

- `path` is a regular expression.
- Do not write a catch-all rule. The layer appends one that answers `http_status:404`, or the tunnel's own `catch_all_service`.
- A leading `*.` in `hostname` publishes every subdomain.

## Useful origin settings

Put these in `origin_request` on a rule, or on the tunnel to apply to every rule.

| Setting | Use it when |
|---|---|
| `ca_pool` | The origin certificate is privately signed. A path on the connector host to the CA bundle. |
| `origin_server_name` | The certificate name differs from the host in `service`. |
| `access` | You want `cloudflared` to check the Access token too, so a request that skipped Access is refused. |
| `http_host_header` | The origin expects a different `Host` header. |

A privately signed origin:

```hcl
{
  hostname = "metrics.example.com"
  zone_key = "primary"
  service  = "https://prometheus.internal:9090"

  origin_request = {
    ca_pool            = "/etc/cloudflared/internal-ca.pem"
    origin_server_name = "prometheus.internal"
  }
}
```

Checking the Access token at the origin:

```hcl
origin_request = {
  access = {
    team_name = "account-a"
    aud_tags  = ["<Grafana application AUD tag>"]
  }
}
```

The AUD tag comes from the `zerotrust` layer's `access_applications` output. `required` defaults to `true`.

## A locally managed tunnel

`config_src = "local"` means the connector reads `config.yml` on its own host.
Such a tunnel must have no `ingress` rules here, and this layer creates no remote configuration, no catch-all and no DNS records for it.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `These ingress rules name no zone_key` | Add the `zone_key`. Without it no DNS record points at the tunnel. |
| `zone_key does not match any entry in var.zones` | Use a key from `zones.tfvars`. |
| `A tunnel hostname is not inside the zone it references` | `grafana.example.com` needs the zone for `example.com`. |
| `These origin settings switch off certificate verification` | Use `ca_pool` or `origin_server_name` instead of `no_tls_verify`. |
| `The same ingress hostname appears in more than one tunnel` | One hostname, one tunnel. Add connectors for redundancy. |
| `A tunnels[*].ingress list repeats a hostname and path pair` | The second rule could never match. Remove it. |
| `Each tunnels[*].ingress[*].hostname must be a fully-qualified hostname` | No `https://`, port or path in `hostname`. |
| `Each tunnels[*].ingress[*].service must be a URL using http, https, tcp, ssh, rdp, smb, unix or unix+tls` | Add the scheme, for example `http://`. |
| `These tunnels are locally managed but declare ingress rules` | Remove the rules, or set `config_src = "cloudflare"`. |

If the apply fails with a DNS record that already exists, the hostname is probably also in `dns.tfvars` or was created by hand. Remove the other record.

## Related

- [Layer: tunnels](Layer-Tunnels)
- [Install the connector for a tunnel](Tunnels-Install-the-Connector-for-a-Tunnel)
- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
- [Add a zone](Zones-Add-a-Zone): when the zone does not exist yet
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record): for every other record in the zone
- [Troubleshooting](Troubleshooting)
