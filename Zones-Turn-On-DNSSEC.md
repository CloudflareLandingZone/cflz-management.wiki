# Task: turn on DNSSEC

| | |
|---|---|
| **Product** | Cloudflare DNSSEC |
| **File you edit** | `deployment/accounts/<account>/zone_config.tfvars` |
| **Layer** | `zones` (tier 2) |
| **After the apply** | Publish the DS record at your registrar |

Set `dnssec = true` on the zone in `zone_config.tfvars`:

```hcl
zone_config = {
  primary = {
    dnssec = true
  }
}
```

Cloudflare signs the zone and holds the keys. It is off by default, because not
every zone can use it.

## Before you start

- **The zone must be `full` or `secondary`.** That is the default, `full`, unless the zone sets `zone_type`. Partial and internal zones fail the plan.
- **Your registrar must be able to publish a DS record.** Without it, signing protects nothing.

## Steps

1. Set `dnssec = true` on the zone in `zone_config.tfvars`.
2. Open a pull request. CI plans the `zones` layer offline and checks the zone type.
3. Merge, then run `Terraform Apply` for the account. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
4. Copy the DS record from the `dnssec` output at the end of the `zones` apply log. It holds the full `ds` string and its parts: key tag, algorithm, digest type and digest.
5. Publish it at the registrar. Cloudflare Registrar does this for you.

## While the DS record is not published

Cloudflare reports the zone as `pending`. Every plan then shows an update from
`pending` to `active` on `cloudflare_zone_dnssec`.

The update is harmless. It stops once the DS record is live. A zone that keeps
showing it is a zone whose DS record is not published yet.

## Turning DNSSEC off is not safe on its own

Setting `dnssec` back to `false` disables DNSSEC at Cloudflare. If the DS record is
still at the registrar, validating resolvers then reject every answer for the zone.
It stops resolving for most users.

Do it in this order:

1. Remove the DS record at the registrar.
2. Wait out the parent zone's DS TTL.
3. Then set `dnssec = false`, or remove the line.

The same applies to changing `default_dnssec` in the layer's defaults while zones
rely on it.

`false` on a zone that was never `true` changes nothing. It means unmanaged: DNSSEC
turned on outside Terraform is left alone.

## Signing a delegated subdomain

If you delegate a subdomain to another DNS provider and it is signed there, the parent
zone needs DNSSEC on and a `DS` record for the child. The `DS` record goes in
`dns.tfvars`. See [Delegate a subdomain](DNS-Delegate-a-Subdomain).

## What the plan will refuse

| Message | Fix |
|---|---|
| `dnssec = true needs a zone_type of full or secondary` | Partial and internal zones cannot be signed by Cloudflare. Remove `dnssec`. |
| `zone_settings must not contain "dnssec"` | DNSSEC is its own field. Move it out of `zone_settings` and set `dnssec = true`. |
| `zone_config has entries with no matching zone in var.zones` | The key is not in `zones.tfvars`. Fix the typo. |

## Related

- [Layer: Zones](Layer-Zones)
- [Add a zone](Zones-Add-a-Zone)
- [Change zone settings or TLS](Zones-Change-Zone-Settings-and-TLS)
- [Layer: DNS](Layer-DNS)
