# Task: add or change a DNS record

| | |
|---|---|
| **Product** | Cloudflare DNS |
| **File you edit** | `deployment/accounts/<account>/dns.tfvars` |
| **Layer** | `dns` (tier 3), when the file assigns `dns_config` |
| **Prerequisite** | The zone key exists in `zones.tfvars`, and the `zones` layer has created the zone |
| **Apply environment** | `<account>-dns-apply` |

Add the record under the right zone key in `dns_config`, then open a pull request.

```hcl
dns_config = {
  primary = {
    dns_records = [
      { name = "@", type = "A", content = "203.0.113.10", ttl = 1, proxied = true },
      { name = "docs", type = "CNAME", content = "example.com", ttl = 1, proxied = true },
      { name = "api", type = "AAAA", content = "2001:db8::10", ttl = 300 },
    ]
  }
}
```

The key, `primary` here, must match a key in `zones.tfvars`.

## Check your file first

Open `dns.tfvars` and look at its top-level input.

| You see | What to do |
|---|---|
| `dns_config = {` | Follow this page. The `dns` layer reads it. |
| `zone_config = {` | An older layout. The `zones` layer reads it. Add the record to `dns_records` under the same zone key, the same way, but expect the plan under the `zones` layer. Do not move records to `dns_config` yourself: see [Older account files](Layer-DNS#older-account-files). |

## Steps

1. Find the zone key in `zones.tfvars`, for example `primary` for `example.com`.
2. In `dns.tfvars`, find that key under `dns_config`. If it is not there, add it with
   an empty `dns_records = []` list.
3. Add, edit or delete the record line.
4. Open a pull request. CI checks formatting and the configuration guards. It does
   not plan this layer.
5. Optional: run `Terraform Plan` by hand on your branch, `layer` = `dns`, to see the
   plan before merging. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
6. Merge, then run `Terraform Apply` with your account and `layer` = `dns`.
7. Read the plan summary. Check the counts and that `destroy` is what you expected.
8. Approve the `<account>-dns-apply` environment.

## Rules that catch most mistakes

- **Proxied means `ttl = 1`.** That is automatic TTL. Cloudflare rejects a real TTL on
  a proxied record. Leave `ttl` out and you get `1`.
- **Only A, AAAA and CNAME can be proxied.** `proxied` defaults to `false`, so other
  types need nothing.
- **Names are qualified for you.** `docs`, `docs.example.com` and `DOCS.Example.Com.`
  are the same record. Declaring two of them fails the plan.
- **MX, SRV and URI need a `priority`.**
- **TTL is `1` or 30 to 86400 seconds.**

## What a change does

| You change | The plan shows |
|---|---|
| `ttl`, `proxied`, `priority`, `comment` or `tags` | An in-place update |
| `name`, `type` or `content` | A destroy of the old record and a create of the new one |
| The order of the list | Nothing |
| A line deleted | A destroy |

A record is keyed on its type, full name and content as written. Rewriting `content`
in a different case, or `@` as the domain, re-keys it too. Leave existing spellings
alone.

## What the plan will refuse

| Message | Fix |
|---|---|
| `records with proxied = true must use ttl = 1 (automatic)` | Remove `ttl`, or set `proxied = false`. |
| `Only A, AAAA and CNAME records can be proxied` | Set `proxied = false` on that record. |
| `records of type MX, SRV or URI must set` ... `priority` | Add `priority`. |
| `records[*].ttl must be 1 (automatic) or between 30 and 86400 seconds` | Use `1`, or a value in range. |
| `Each records[*].type must be a valid Cloudflare DNS record type` | Fix the type. The list is on [Layer: DNS](Layer-DNS#what-this-layer-manages). |
| `records contains duplicate type/name/content combinations` | Two entries resolve to the same record. `www` and `www.example.com` collide. Delete one. |
| `dns_config has entries with no matching zone in var.zones` | A key in `dns.tfvars` that is not in `zones.tfvars`. Fix the typo, or [add the zone](Zones-Add-a-Zone) first. |

An older `zone_config` file gives the same record messages with `dns_records` in
place of `records`. Its unknown-key message starts `zone_config has entries`.

## Do not declare these here

Other layers, or Cloudflare itself, already write these records. Declaring them as
well makes the apply fail on a record that already exists.

- R2 bucket custom domains. See [Add an R2 bucket](R2-Add-a-Bucket#serving-a-bucket-publicly).
- Worker custom domains.
- Tunnel public hostnames, written by the `tunnels` layer.
- Pages custom domains, written by the `pages` layer.

## Related

- [Layer: DNS](Layer-DNS)
- [Set up email records](DNS-Set-Up-Email-Records)
- [Delegate a subdomain](DNS-Delegate-a-Subdomain)
- [Your first change, start to finish](Your-First-Change)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
