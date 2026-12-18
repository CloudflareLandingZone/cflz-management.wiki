# Task: upload a custom certificate

| | |
|---|---|
| **Product** | Cloudflare custom certificates |
| **File you edit** | `deployment/accounts/<account>/certificates.tfvars` |
| **Layer** | `certificates` (tier 3) |
| **Prerequisite** | A Business or Enterprise zone with a free custom certificate slot |
| **Also needs** | Somebody with repository admin rights, to set the `TF_VAR_CUSTOM_CERTIFICATES` secret |

Use this for a certificate bought from another CA. If you only need Cloudflare to
cover more hostnames, [order an advanced certificate](Certificates-Order-an-Advanced-Certificate)
instead: Cloudflare renews those, and nobody handles a private key.

The certificate and its key never go in a `.tfvars` file. The file names them by key only.

```hcl
certificates = {
  primary = {
    custom_certificates = {
      www = {
        certificate_key = "www_2027"
      }
    }
  }
}
```

## Steps

1. Check the zone's plan. The quota is 0 on Free and Pro, and 5 (plus 1 legacy) on Business and Enterprise unless more were bought.
2. Get the certificate as PEM: the leaf first, then its intermediates, in one file such as `www.crt`. Keep the key in `www.key`.
3. Pick a `certificate_key` that says what and when, for example `www_2027`.
4. Ask a repository admin to set the secret on the `<account>-plan` environment:

   ```bash
   jq -n --rawfile cert www.crt --rawfile key www.key \
     '{www_2027: {certificate: $cert, private_key: $key}}' \
     | gh secret set TF_VAR_CUSTOM_CERTIFICATES --repo <owner/repo> --env <account>-plan
   ```

5. Add the entry to `certificates.tfvars` with the same `certificate_key`.
6. Open a pull request. The plan should show one `cloudflare_custom_ssl` to create.
7. Merge, run `Terraform Apply`, and approve it.
8. Note `expires_on` from the `custom_certificates` output at the end of the apply step's log. Cloudflare does not renew an uploaded certificate.

## Why the secret lives in the plan environment

The apply runs the saved plan and does not read secrets again. So the material has to
be there when the plan runs.

It is one secret per account. It holds every custom certificate for that account, so
setting it replaces the whole value. Include every key still in use.

## Keep the secret and the file in step

Every `certificate_key` in the file needs material in the secret. Every key in the
secret needs an entry in the file. Either mismatch fails the plan.

Change both together. If a plan ran before the secret was updated, re-run it.

## Options on an entry

| Attribute | Values | Default |
|---|---|---|
| `bundle_method` | `ubiquitous`, `optimal`, `force` | `ubiquitous` |
| `type` | `sni_custom`, or `legacy_custom` to also serve clients that send no SNI | `sni_custom` |
| `geo_restriction` | `us`, `eu`, `highest_security`. Enterprise only | not set |

## Rotate a custom certificate

New material replaces the certificate. The new one is uploaded before the old one is
deleted, so the zone needs one free slot during the apply.

1. Get the new certificate and key.
2. Pick a new key, for example `www_2028`.
3. Ask a repository admin to set the secret with `www_2028` in place of `www_2027`.
4. In the same pull request, change `certificate_key` on the entry to `www_2028`.
5. Merge and apply. Revoke the old certificate at its CA if it is no longer needed.

A zone has one `legacy_custom` slot. A legacy certificate cannot be rotated this way:
the upload fails and the old certificate stays.

## Remove a custom certificate

1. Remove the entry from `certificates.tfvars`.
2. Ask a repository admin to remove its key from the secret at the same time.
3. Merge and apply. The plan should show one `cloudflare_custom_ssl` to destroy.

Leaving the material in the secret fails the plan. A key nobody uses is a key nobody
rotates.

## Who can see the private key

The private key lands in this layer's state and in the saved plan artifact, in plain
text. Anyone who holds either can serve the zone's hostnames as the zone.

If either leaks, revoke the certificate at its CA and upload a replacement.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These custom certificates name material that was not supplied` | The `certificate_key` is not in the secret. Add it, or fix the spelling. |
| `custom_certificates holds material nothing refers to` | Remove that key from the secret. Revoke it at its CA if it was ever deployed. |
| `These zones list more custom certificates than their plan allows` | Not enough slots. Use a certificate pack, or remove entries. |
| `These custom certificates do not look like PEM` | Headers or line breaks were lost. Rebuild the secret with `jq -n --rawfile`, not by pasting. |
| `custom_certificates[*].bundle_method must be one of` | Use `ubiquitous`, `optimal` or `force`. |
| `custom_certificates[*].type must be sni_custom or legacy_custom` | Fix the value. |
| `custom_certificates[*].geo_restriction must be us, eu, highest_security or null` | Fix the value, or leave it out. |

## Related

- [Layer: certificates](Layer-Certificates)
- [Order an advanced certificate](Certificates-Order-an-Advanced-Certificate)
- [Onboard a customer account](Accounts-Onboard-a-Customer-Account), for environments and secrets
- [Troubleshooting](Troubleshooting)
