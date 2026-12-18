# Task: set up email records

| | |
|---|---|
| **Product** | Cloudflare DNS |
| **File you edit** | `deployment/accounts/<account>/dns.tfvars` |
| **Layer** | `dns` (tier 3) |
| **Prerequisite** | The zone key exists in `zones.tfvars`, and the zone exists at Cloudflare |
| **Outside this repository** | The MX hosts, SPF include and DKIM keys, from your mail provider |

Add MX and TXT records for the zone under `dns_config`, then open a pull request.

```hcl
dns_config = {
  mail = {
    dns_records = [
      { name = "@", type = "MX", content = "mx1.example.net", ttl = 3600, priority = 10 },
      { name = "@", type = "MX", content = "mx2.example.net", ttl = 3600, priority = 20 },
      { name = "@", type = "TXT", content = "v=spf1 include:example.net -all", ttl = 3600 },
      { name = "_dmarc", type = "TXT", content = "v=DMARC1; p=reject; rua=mailto:dmarc@example.net", ttl = 3600 },
    ]
  }
}
```

The values are placeholders. Use the ones your mail provider gives you.

## Steps

1. Get the records from your mail provider: MX hosts and priorities, the SPF text,
   and any DKIM selector names and keys.
2. Find the zone key in `zones.tfvars`.
3. Add one MX line per mail host, each with its own `priority`.
4. Add the SPF TXT record at `@`.
5. Add the DMARC TXT record at `_dmarc`.
6. Add each DKIM key as a TXT record at the name your provider gives, such as
   `selector1._domainkey`.
7. Open a pull request, merge, and run `Terraform Apply` with `layer` = `dns`.
8. Check the plan creates one record per line you added, then approve.

## Rules for mail records

- **MX needs `priority`.** Use the numbers your provider gives, from 0 to 65535.
- **Leave `proxied` out.** Only A, AAAA and CNAME can be proxied, and it defaults to
  `false`.
- **TTL is `1` (automatic) or 30 to 86400 seconds.** The example uses `3600`.
- **Several MX records at `@` are fine.** They differ by `content`, so each is its own
  record.
- **MX content is sent lower case,** so either case works. Pick one spelling and keep
  it: changing the case later re-keys the record.
- **TXT content is sent as written.** Its case is kept.

## Changing a mail host later

Changing an MX `content` is a destroy and a create, because content is part of the
record's key. Changing only `priority` or `ttl` is an in-place update.

## What the plan will refuse

| Message | Fix |
|---|---|
| `records of type MX, SRV or URI must set` ... `priority` | Add `priority` to every MX line. |
| `records[*].priority must be between 0 and 65535` | Use a value in range. |
| `Only A, AAAA and CNAME records can be proxied` | Remove `proxied = true` from the MX or TXT line. |
| `records[*].ttl must be 1 (automatic) or between 30 and 86400 seconds` | Use `1`, or a value in range. |
| `records contains duplicate type/name/content combinations` | The same MX or TXT twice. Delete one. |
| `dns_config has entries with no matching zone in var.zones` | The zone key is not in `zones.tfvars`. |

## Related

- [Layer: DNS](Layer-DNS)
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
