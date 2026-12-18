# Task: order an advanced certificate

| | |
|---|---|
| **Product** | Advanced Certificate Manager (certificate packs, Total TLS) |
| **File you edit** | `deployment/accounts/<account>/certificates.tfvars` |
| **Layer** | `certificates` (tier 3) |
| **Prerequisite** | The zone exists in `zones.tfvars`, and Advanced Certificate Manager is bought on it |

Add a certificate pack under the zone key, then open a pull request.

```hcl
certificates = {
  primary = {
    certificate_packs = {
      edge = {
        hosts = ["www", "*"]
      }
    }
  }
}
```

That orders one certificate for `example.com`, `www.example.com` and `*.example.com`.
It uses the platform defaults: Google Trust Services, 90 days, TXT validation.

## Steps

1. Check the zone has Advanced Certificate Manager. It is a paid add-on bought outside Terraform. Without it the apply fails.
2. Open `deployment/accounts/<account>/certificates.tfvars`. Create it if the account has none.
3. Add an entry under the zone's key from `zones.tfvars`, for example `primary`.
4. Add a pack under `certificate_packs`. The pack name is yours: lowercase letters, digits and underscores.
5. List the `hosts`. Use a relative label (`www`), `*` for the first-level wildcard, `@` for the apex, or a full name in the zone. The apex is always added for you. Maximum 50 names, apex included.
6. Leave `certificate_authority`, `validation_method` and `validity_days` out unless you need something else. See the options below.
7. Open a pull request. The plan should show one `cloudflare_certificate_pack` to create.
8. Merge, run `Terraform Apply`, and approve it.
9. Wait for the pack to validate. Check the zone's edge certificates in the Cloudflare dashboard until it shows active.

Cloudflare renews packs itself. There is nothing to rotate.

## Options on a pack

| Attribute | Values | Default |
|---|---|---|
| `certificate_authority` | `google`, `lets_encrypt`, `ssl_com` | `google` |
| `validation_method` | `txt`, `http`, `email`. A wildcard needs `txt` | `txt` |
| `validity_days` | `14`, `30`, `90`, `365`, as the CA allows | `90` |
| `cloudflare_branding` | `true` for any hostname over 64 characters | `false` |

Which validity each CA issues:

| CA | Days |
|---|---|
| Let's Encrypt | 90 only |
| Google Trust Services | 14, 30 or 90 |
| SSL.com | 14, 30 or 90, and 365 on Enterprise |

## Validation on a partial (CNAME) setup

On a full DNS setup, Cloudflare publishes the TXT validation records itself.

On a partial setup it cannot. Publish the records from the `certificate_packs`
output (`validation_records`) at your authoritative DNS provider. Until then the pack
stays in `pending_validation`.

## Changing a pack

Cloudflare cannot change a pack once ordered. Any edit replaces it.

The new pack is ordered before the old one is deleted. Expect the plan to show a
replace (create, then destroy) on that pack.

## Cover every proxied hostname with Total TLS

Total TLS orders a certificate for every proxied hostname that Universal SSL does not
cover, for example `api.eu.example.com`.

```hcl
certificates = {
  primary = {
    total_tls = {
      enabled = true
    }
  }
}
```

- Needs Advanced Certificate Manager and a full DNS setup.
- `certificate_authority` is optional. Leave it out and Cloudflare chooses.
- Cloudflare does not issue Total TLS certificates for hostnames used by Load Balancing, Tunnel or Spectrum.
- To turn it off, set `enabled = false`. Removing the block leaves it as last applied.

## Turn off Universal SSL

Only do this once something else covers every hostname. Any hostname without another
valid certificate stops serving TLS.

1. Order a pack that covers every hostname, in its own pull request.
2. Apply it and wait until it shows active.
3. In a second pull request, add `universal_ssl = false` to the same zone entry.

```hcl
certificates = {
  primary = {
    universal_ssl = false

    certificate_packs = {
      edge = {
        hosts = ["www", "*"]
      }
    }
  }
}
```

The plan refuses `false` on a zone with no pack or custom certificate in this layer.
It cannot tell whether those cover every hostname, so that check is yours.

To turn Universal SSL back on, set `universal_ssl = true`. Removing the line leaves it off.

## What the plan will refuse

| Message | Fix |
|---|---|
| `certificates has entries with no matching zone in var.zones` | The zone key is not in `zones.tfvars`. Fix the typo or add the zone first. |
| `These certificate pack hosts do not belong to` | A host from another zone. Use a relative label, `*`, `@`, or a name ending in this zone's domain. |
| `These certificate packs list more than 50 names` | Split the hosts across several packs. |
| `These certificate packs ask for a validity period their CA does not issue` | Pick a validity from the table above. |
| `These certificate packs cover a wildcard but do not validate by TXT record` | Set `validation_method = "txt"`. |
| `These names are longer than the 64 characters` | Set `cloudflare_branding = true` on the pack. |
| `Total TLS is enabled on zones without a full DNS setup` | Use a certificate pack for the proxied hostnames instead. |
| `universal_ssl_enabled = false on <zone>, but this zone orders no certificate pack` | Apply a pack first, then turn Universal SSL off. |

## Related

- [Layer: certificates](Layer-Certificates)
- [Upload a custom certificate](Certificates-Upload-a-Custom-Certificate)
- [Issue an Origin CA certificate](Certificates-Issue-an-Origin-CA-Certificate)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
