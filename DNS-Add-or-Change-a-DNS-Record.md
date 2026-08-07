# Task: add or change a DNS record

| | |
|---|---|
| **Product** | Cloudflare DNS |
| **File you edit** | `deployment/accounts/<account>/dns.tfvars` |
| **Layer** | `zones` (tier 1) |
| **Prerequisite** | The zone already exists in `zones.tfvars` |

Edit `deployment/accounts/<account>/dns.tfvars` under the right zone key, then open a
pull request.

```hcl
zone_config = {
  primary = {
    dns_records = [
      { name = "@", type = "A", content = "203.0.113.10", ttl = 1, proxied = true },
      { name = "docs", type = "CNAME", content = "example.com", ttl = 1, proxied = true },
    ]
  }
}
```

## Four rules that catch most mistakes

Proxied records need `ttl = 1`, which means automatic. Cloudflare rejects a real TTL
on a proxied record.

Only A, AAAA and CNAME can be proxied. Everything else needs `proxied = false`.

Names are qualified for you, so `docs`, `docs.example.com` and `DOCS.Example.Com.`
are the same record. Declaring two of them fails the plan rather than quietly
creating one.

MX, SRV and URI records need a `priority`.

## What the plan will refuse

| Message | Fix |
|---|---|
| `dns_records with proxied = true must use ttl = 1` | Remove the explicit TTL, or set `proxied = false`. |
| `Only A, AAAA and CNAME records can be proxied` | Set `proxied = false` on that record. |
| `dns_records contains duplicate type/name/content combinations` | Two records resolving to the same thing. Names are qualified, so `www` and `www.example.com` collide. |
| `zone_config has entries with no matching zone in var.zones` | A key in `dns.tfvars` that is not in `zones.tfvars`. |

## Do not declare these here

Hostnames served by an R2 custom domain. Cloudflare creates that DNS record itself
and R2 owns it, so declaring it in `dns.tfvars` as well makes the `zones` apply fail
trying to create a record that already exists. See
[Add an R2 bucket](R2-Add-a-Bucket#serving-a-bucket-publicly).

## Related

- [Your first change, start to finish](Your-First-Change) — this task, walked end to end
- [Add a zone](Zones-Add-a-Zone)
- [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic) — the
  other thing `dns.tfvars` carries
- [Troubleshooting](Troubleshooting)
