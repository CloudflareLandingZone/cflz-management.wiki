# Layer: certificates

| | |
|---|---|
| **Product** | Cloudflare SSL/TLS certificates: edge certificates and Origin CA |
| **File you edit** | `deployment/accounts/<account>/certificates.tfvars` |
| **Layer folder** | `deployment/layers/certificates` |
| **Tier / order** | Tier 3, after `zones` has applied |
| **Depends on** | The zone exists (`zones` layer). Packs and Total TLS also need Advanced Certificate Manager on the zone |
| **Module** | [`terraform-cloudflare-lz-certificates`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-certificates), version `1.0.0`, one instance per zone |
| **Apply environment** | `<account>-certificates-apply`, reviewers required |
| **Secret** | `TF_VAR_CUSTOM_CERTIFICATES` in `<account>-plan`, only for custom certificates |

This layer decides which certificate a hostname shows. It covers the certificate
visitors see at the edge, and the Origin CA certificate your origin shows to Cloudflare.

A zone with no entry in `certificates.tfvars` is left exactly as Cloudflare has it.
So is any part of an entry you leave out.

## What this layer manages

- **Universal SSL**: switch the free edge certificate on or off.
- **Total TLS**: a certificate for every proxied hostname Universal SSL does not cover.
- **Advanced certificate packs**: certificates you choose the hostnames, CA, validity and validation method for.
- **Custom certificates**: a certificate bought elsewhere and uploaded with its private key.
- **Origin CA certificates**: a certificate for the origin server, trusted by Cloudflare only.

## How this differs from `zones` and `origin_pulls`

Three layers touch TLS. Each answers a different question.

| Question | Layer | File |
|---|---|---|
| Which certificate does a visitor see at the edge? | `certificates` | `certificates.tfvars` |
| Which certificate does the origin show to Cloudflare? | `certificates` (Origin CA) | `certificates.tfvars` |
| How strictly does Cloudflare check the origin? SSL mode `off`, `flexible`, `full` or `strict` | `zones` | `zone_config.tfvars` |
| Minimum TLS version, TLS 1.3, Always Use HTTPS | `zones` | `zone_config.tfvars` |
| Which client certificate does Cloudflare show to the origin (Authenticated Origin Pulls, origin mTLS)? | `origin_pulls` | `origin_pulls.tfvars` |

In short: `certificates` picks certificates. `zones` sets the TLS rules. `origin_pulls`
proves to the origin that the request came from Cloudflare.

`certificates` and `origin_pulls` hold the same Cloudflare permission. They are split
so that what visitors see and what the origin sees get different reviewers.

## What it does not manage

| Not here | Where it lives |
|---|---|
| SSL mode, minimum TLS version, TLS 1.3, Always Use HTTPS | `zones` layer, `zone_config.tfvars`. See [Layer: zones](Layer-Zones) |
| Client certificates Cloudflare presents to the origin | `origin_pulls` layer. See [Layer: origin pulls](Layer-Origin-Pulls) |
| DNS records, including validation records on a partial setup | `dns` layer, or your external DNS provider |
| Buying Advanced Certificate Manager | Outside Terraform, in Cloudflare billing |
| Keyless SSL, Cloudflare for SaaS custom hostnames, per-hostname cipher suites, client certificates presented by visitors | Not managed by this repository |

## Inputs at a glance

All of these sit under `certificates = { <zone key> = { ... } }`. The zone key must
match a key in `zones.tfvars`.

| Input | What it is for |
|---|---|
| `universal_ssl` | `true` or `false` to manage Universal SSL. Omit to leave it alone. |
| `total_tls` | `{ enabled, certificate_authority }`. Turns Total TLS on or off. |
| `certificate_packs` | Advanced certificates, keyed by a name you choose. |
| `custom_certificates` | Uploaded certificates, keyed by name. Each points at material by `certificate_key`. |
| `origin_ca_certificates` | Origin CA certificates issued from a CSR you commit, keyed by name. |

Two more inputs are not set in `certificates.tfvars`:

| Input | Where it comes from |
|---|---|
| `custom_certificates` (the material) | The `TF_VAR_CUSTOM_CERTIFICATES` secret in the `<account>-plan` environment. Never a `.tfvars` file. |
| `default_certificate_authority`, `default_validation_method`, `default_validity_days`, `default_bundle_method`, `default_origin_ca_validity_days` | Platform defaults in `deployment/layers/certificates/defaults.auto.tfvars` |

Current platform defaults:

| Default | Value |
|---|---|
| Certificate pack CA | `google` |
| Certificate pack validation | `txt` |
| Certificate pack validity | `90` days |
| Custom certificate chain | `ubiquitous` |
| Origin CA validity | `365` days (Cloudflare's own default is 5475) |

The full reference, with every nested attribute, is the `description` of each input
in `deployment/layers/certificates/variables.tf` and in the module's `variables.tf`.

## Two settings Terraform cannot delete

`universal_ssl` and `total_tls` stay as last applied if you remove them from the file.

- To turn Universal SSL back on, set `universal_ssl = true`.
- To turn Total TLS off, set `total_tls = { enabled = false }`.

## Outputs

| Output | What it shows |
|---|---|
| `certificate_packs` | Status, hosts, CA, expiry and the validation records the CA is waiting on |
| `custom_certificates` | Status, hosts, issuer and `expires_on`. Cloudflare does not renew these |
| `origin_ca_certificates` | The issued certificate as PEM, hostnames and `expires_on`. No private key |
| `universal_ssl_enabled`, `total_tls` | Current setting, or null where unmanaged |

Terraform prints these at the end of the apply step's log.

## State holds private keys

Every custom certificate's private key is in this layer's state and in its saved
plan, in plain text. Anyone with either can serve the zone's hostnames as the zone.

If either leaks, revoke each custom certificate at its CA and upload a replacement.
Origin CA private keys never reach this state: only their CSRs do.

## Guardrails

Layer checks, in `preflight.tf` and `variables.tf`:

| Message starts with | Fix |
|---|---|
| `certificates has entries with no matching zone in var.zones` | A key in `certificates.tfvars` that is not in `zones.tfvars`. Fix the typo or add the zone first. |
| `These custom certificates name material that was not supplied` | The `certificate_key` is not in the `TF_VAR_CUSTOM_CERTIFICATES` secret. Add it, or fix the spelling. |
| `custom_certificates holds material nothing refers to` | The secret holds a key no entry uses. Remove it from the secret. Revoke it at its CA if it was ever deployed. |
| `These zones list more custom certificates than their plan allows` | The quota is 0 on Free and Pro, 5 (plus 1 legacy) on Business and Enterprise. Use a certificate pack, or remove entries. |
| `Total TLS is enabled on zones without a full DNS setup` | Total TLS needs Cloudflare to host the zone's DNS. Order a certificate pack instead. |
| `An origin_ca_certificates csr in this account tree contains a PRIVATE KEY block` | Remove it. Treat the key as compromised and make a new key and CSR on the origin. |

Module checks:

| Message starts with | Fix |
|---|---|
| `universal_ssl_enabled = false on <zone>, but this zone orders no certificate pack` | Add a pack, apply it, wait for `active`, then turn Universal SSL off in a later pull request. |
| `These certificate pack hosts do not belong to` | Use a relative label, `*`, `@`, or a name ending in the zone's domain. |
| `These certificate packs list more than 50 names` | Split into several packs. The apex counts. |
| `These certificate packs ask for a validity period their CA does not issue` | Let's Encrypt: 90. Google: 14, 30 or 90. SSL.com: 14, 30 or 90, or 365 on Enterprise. |
| `These certificate packs cover a wildcard but do not validate by TXT record` | Set `validation_method = "txt"`. |
| `These names are longer than the 64 characters` | Set `cloudflare_branding = true` on the pack. |
| `These custom certificates do not look like PEM` | The secret lost its PEM headers or line breaks. Rebuild it with `jq -n --rawfile`. |
| `These Origin CA hostnames do not belong to` | Issue that hostname from its own zone's entry. |
| `These Origin CA certificates have no hostnames, or more than the 200` | Give 1 to 200 hostnames. |
| `origin_ca_certificates.<key> on <zone> has changed its csr, hostnames or request_type` | Issued certificates cannot change. Restore the old values, or rotate under a new key. |
| `origin_ca_certificates[*].csr must be a PEM certificate signing request` | Paste the whole `BEGIN CERTIFICATE REQUEST` block. |
| `origin_ca_certificates[*].request_type must be origin-rsa or origin-ecc` | Match the key type in the CSR. |

## Related

- [Order an advanced certificate](Certificates-Order-an-Advanced-Certificate)
- [Issue an Origin CA certificate](Certificates-Issue-an-Origin-CA-Certificate)
- [Upload a custom certificate](Certificates-Upload-a-Custom-Certificate)
- [Layer: zones](Layer-Zones)
- [Layer: origin pulls](Layer-Origin-Pulls)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
