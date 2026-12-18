# Task: add a zone

| | |
|---|---|
| **Product** | Cloudflare zones |
| **File you edit** | `deployment/accounts/<account>/zones.tfvars`. Optionally `dns.tfvars`, `zone_config.tfvars` and `tags.tfvars` |
| **Layer** | `zones` (tier 2). Records go to the `dns` layer (tier 3) |
| **After the apply** | Set the name servers at your registrar, see below |

Add one entry to `zones.tfvars`. That is all a zone needs: it gets the platform
baseline, strict TLS included, and no records.

```hcl
zones = {
  primary = { domain_name = "example.com", zone_tier = "business" }
  shop    = { domain_name = "example.net" }
}
```

Everything else about the zone hangs off the same key, `shop` here, in other files.

| You also want | File | Input |
|---|---|---|
| DNS records | `dns.tfvars` | `dns_config.shop` |
| Different TLS or zone settings | `zone_config.tfvars` | `zone_config.shop` |
| Paid plan features gated correctly | `zones.tfvars` | `zone_tier` on the zone |
| Its own tags | `tags.tfvars` | `resource_tags.zones.resources.shop` |

For example, records in `dns.tfvars`:

```hcl
dns_config = {
  shop = {
    dns_records = [
      { name = "@", type = "A", content = "203.0.113.20", ttl = 1, proxied = true },
    ]
  }
}
```

If your account's `dns.tfvars` still assigns `zone_config` rather than `dns_config`,
follow [Layer: DNS](Layer-DNS#which-layer-reads-dnstfvars) instead.

## Choose the key carefully

- **Lowercase letters, digits and underscores only.** It becomes a Terraform address.
- **It is permanent.** Renaming it later destroys the zone and recreates it, taking every DNS record with it.
- **It is scoped to the account.** `account_a`'s `primary` and `account_b`'s `primary` are unrelated.

`domain_name` is the bare apex in lower case, such as `example.com`. Write an
internationalised domain in its Unicode form, never as `xn--` punycode.

## Steps

1. Add the zone to `zones.tfvars`. Set `zone_tier` to the plan the zone is really on.
2. Optional: add its records to `dns.tfvars` and its overrides to `zone_config.tfvars`, under the same key.
3. Open a pull request. CI plans the `zones` layer offline and runs its checks. The `dns` layer is not planned on a pull request.
4. Merge.
5. Run `Terraform Apply` by hand for the account. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
6. Approve the `zones` apply in tier 2. Tier 3 (`dns`, `waf` and the rest) is planned after it, so it finds the new zone.
7. Copy the name servers from the `name_servers` output at the end of the `zones` apply log.
8. Set them at the registrar. See below.

## One pull request is enough

You can add the zone and its records, WAF policy or other zone config together.

The apply workflow plans tier 3 only after tier 2 has applied. By then the zone
exists, so the lookup succeeds.

Only a manual `Terraform Plan` of a tier 3 layer fails early, because the zone is not
there to find yet. Preview the `zones` layer only, or wait until it has applied.

## Then delegate at your registrar

A new zone stays `pending` until the domain's registrar points at Cloudflare's name
servers. Nothing serves traffic until you do this. It is the usual reason an apply
succeeds but the site does not work.

1. Get the name servers from the `name_servers` output in the apply log. The zone's Overview page in the Cloudflare dashboard shows them too.
2. Set them at the registrar.
3. Wait. The zone goes `active` within minutes to hours.

Until it is active, layers that look the zone up, such as `waf` and
`load_balancing`, can fail to resolve it.

If you turned on DNSSEC, the registrar also needs the DS record. See
[Turn on DNSSEC](Zones-Turn-On-DNSSEC).

## Removing a zone

Removing a zone from `zones.tfvars` plans a destroy of the zone and every record in
it. The plan job raises a `Destroy planned` warning. Treat it with suspicion.

Remove the zone's key from `dns.tfvars`, `zone_config.tfvars` and `tags.tfvars` in
the same change. Each of those fails the plan if it names a zone that is gone.

## What the plan will refuse

| Message | Fix |
|---|---|
| `zones keys must be lowercase alphanumeric with underscores` | Use only `a-z`, `0-9` and `_` in the key. |
| `Each zones entry must have a distinct domain_name` | One zone per domain per account. |
| `domain_name must be a valid apex domain (e.g. example.com), lowercase, no scheme or path.` | Write the bare apex in lower case. |
| `domain_name must use the Unicode form of an IDN` | Replace the `xn--` form with the Unicode name. |
| `zones[*].zone_tier must be one of:` ... | Use a plan ID from the list. See [Set a zone's tier](Zones-Set-a-Zone-Tier). |
| `zone_config has entries with no matching zone in var.zones` | A key in `zone_config` that is not in `zones.tfvars`. Fix the typo. |
| `dns_config has entries with no matching zone in var.zones` | A key in `dns.tfvars` that is not in `zones.tfvars`. Fix the typo. |
| `resource_tags in accounts/<account>/tags.tfvars:` ... `names no zone in var.zones` | A key under `resource_tags.zones.resources` that is not in `zones.tfvars`. |
| A plan error on `data.cloudflare_zone` in a tier 3 layer | The zone does not exist yet. Expected on a manual plan before the `zones` apply. In an apply run, check the `zones` apply succeeded and `domain_name` is right. |

## Related

- [Layer: Zones](Layer-Zones)
- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Change zone settings or TLS](Zones-Change-Zone-Settings-and-TLS)
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Troubleshooting](Troubleshooting#the-plan-wants-to-destroy-something)
