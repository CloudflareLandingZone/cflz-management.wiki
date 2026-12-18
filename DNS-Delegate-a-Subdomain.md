# Task: delegate a subdomain to another DNS provider

| | |
|---|---|
| **Product** | Cloudflare DNS |
| **File you edit** | `deployment/accounts/<account>/dns.tfvars` |
| **Layer** | `dns` (tier 3) |
| **Prerequisite** | The parent zone exists. For a signed child, the parent zone has DNSSEC on |
| **Outside this repository** | The child zone's name servers and, if it is signed, its DS record |

Add NS records for the subdomain under the parent zone's key, then open a pull
request. Add a DS record as well if the child zone is signed.

```hcl
dns_config = {
  primary = {
    dns_records = [
      { name = "dev", type = "NS", content = "ns1.example.net", ttl = 3600 },
      { name = "dev", type = "NS", content = "ns2.example.net", ttl = 3600 },

      # Only if dev.example.com is signed. Placeholder values.
      { name = "dev", type = "DS", content = "12345 13 2 3B9F1A6C0E5D4B2A8F7C6E1D0A9B8C7D6E5F4A3B2C1D0E9F8A7B6C5D4E3F2A1B", ttl = 3600 },
    ]
  }
}
```

This hands `dev.example.com` to the provider behind `ns1.example.net` and
`ns2.example.net`.

## Steps

1. Get the child zone's name servers from the other provider.
2. If the child zone is signed, get its DS record from that provider too.
3. Add one NS line per name server, all with the same `name`.
4. For a signed child, add the DS line. Its `content` is
   `<key tag> <algorithm> <digest type> <digest>`.
5. For a signed child, check the parent zone has `dnssec = true` in its
   `zone_config` entry, in `zone_config.tfvars`. That file belongs to the `zones`
   layer. See [Add a zone](Zones-Add-a-Zone).
6. Open a pull request, merge, and run `Terraform Apply` with `layer` = `dns`.
7. Check the plan creates one record per line, then approve.

## Why DNSSEC on the parent matters

The DS record extends the chain of trust from the parent zone down to the child.
It only does that if the parent zone is signed itself.

Without a DS record, the child zone resolves but is treated as unsigned.

## Rules for delegation records

- **Leave `proxied` out.** NS and DS cannot be proxied, and it defaults to `false`.
- **NS content is sent lower case.** Pick one spelling and keep it: changing the case
  later re-keys the record.
- **One line per name server.** They differ by `content`, so each is its own record.
- **TTL is `1` (automatic) or 30 to 86400 seconds.**

## What the plan will refuse

| Message | Fix |
|---|---|
| `Only A, AAAA and CNAME records can be proxied` | Remove `proxied = true` from the NS or DS line. |
| `records contains duplicate type/name/content combinations` | The same name server listed twice, perhaps once as `dev` and once as `dev.example.com`. Delete one. |
| `Each records entry must set a non-empty` ... | Every line needs a `name` and a `content`. |
| `records[*].ttl must be 1 (automatic) or between 30 and 86400 seconds` | Use `1`, or a value in range. |
| `dns_config has entries with no matching zone in var.zones` | The parent zone key is not in `zones.tfvars`. |

The `dns` layer does not check the DS `content` format, or that the parent zone is
signed. Check both yourself before you approve.

## Related

- [Layer: DNS](Layer-DNS)
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
