# Task: issue an Origin CA certificate

| | |
|---|---|
| **Product** | Cloudflare Origin CA |
| **File you edit** | `deployment/accounts/<account>/certificates.tfvars` |
| **Layer** | `certificates` (tier 3) |
| **Prerequisite** | The zone exists, its hostnames are proxied, and its SSL mode is `full` or `strict` |
| **You also need** | Shell access to the origin server, to make the key and CSR |

An Origin CA certificate is for your origin server, not for visitors. Only the
Cloudflare edge trusts it.

You commit a CSR. The private key stays on the origin and never passes through
Terraform, its state or the pipeline.

```hcl
certificates = {
  primary = {
    origin_ca_certificates = {
      origin = {
        hostnames    = ["@", "*"]
        request_type = "origin-ecc"
        csr          = <<-EOT
          -----BEGIN CERTIFICATE REQUEST-----
          <contents of origin.csr>
          -----END CERTIFICATE REQUEST-----
        EOT
      }
    }
  }
}
```

## Steps

1. Check the zone's SSL mode is `full` or `strict`. That is `ssl_mode` in `zone_config.tfvars`, owned by the `zones` layer.
2. Check the hostnames are proxied. A visitor who reaches the origin directly, or through a DNS-only record, gets an untrusted certificate error.
3. On the origin server, make the key and CSR:

   ```bash
   openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
     -keyout origin.key -out origin.csr -subj "/CN=example.com"
   ```

4. Leave `origin.key` on the origin. Copy only `origin.csr`.
5. Add an entry under `origin_ca_certificates` in `certificates.tfvars`. Paste the whole CSR block into `csr`.
6. Set `request_type` to match the key: `origin-ecc` for the command above, `origin-rsa` for an RSA key.
7. List the `hostnames`: relative labels, `*`, `@`, or full names in the zone. The apex is not added for you. Maximum 200.
8. Open a pull request. The plan should show one `cloudflare_origin_ca_certificate` to create.
9. Merge, run `Terraform Apply`, and approve it.
10. Copy the certificate from the `origin_ca_certificates` output at the end of the apply step's log. It is public material.
11. Install the certificate on the origin, next to `origin.key`.
12. Note the `expires_on` date somewhere your team will see it. Cloudflare sends no expiry notice.

## Validity

The platform default is 365 days. Cloudflare's own default is 15 years.

One year limits how long a leaked origin key stays useful. To ask for something else,
set `requested_validity` to `7`, `30`, `90`, `365`, `730`, `1095` or `5475`. It is
fixed once issued.

## Rotate an Origin CA certificate

An issued certificate cannot be changed. Deleting one revokes it, even while the
origin is still serving it.

1. Make a new key and CSR on the origin.
2. Add a second entry under a new key, for example `origin_2027`. Leave the old entry alone.
3. Open a pull request, merge and apply.
4. Install the new certificate and key on the origin. Check the site works.
5. In a new pull request, remove the old entry and apply. This revokes the old certificate.

Do not edit `csr`, `hostnames` or `request_type` on an existing entry. The plan fails
rather than revoke the certificate the origin is using. A change to
`requested_validity` alone is ignored.

## If you pasted a private key

The plan refuses a `csr` containing `PRIVATE KEY`. By then the key is already in your
working copy, and maybe in git history.

1. Remove it from the file.
2. Treat that key as compromised.
3. Make a new key and CSR on the origin and start again.

## What the plan will refuse

| Message | Fix |
|---|---|
| `An origin_ca_certificates csr in this account tree contains a PRIVATE KEY block` | Remove it, treat the key as compromised, make a new key and CSR. |
| `origin_ca_certificates[*].csr must be a PEM certificate signing request` | Paste the whole block, from `-----BEGIN CERTIFICATE REQUEST-----` to the end line. |
| `origin_ca_certificates[*].request_type must be origin-rsa or origin-ecc` | Match the key type in the CSR. |
| `origin_ca_certificates[*].requested_validity must be one of` | Use one of the values listed above. |
| `These Origin CA hostnames do not belong to` | Issue that hostname from its own zone's entry. |
| `These Origin CA certificates have no hostnames, or more than the 200` | Give 1 to 200 hostnames. |
| `origin_ca_certificates.<key> on <zone> has changed its csr, hostnames or request_type` | Restore the previous values, or rotate under a new key as above. |

## Related

- [Layer: certificates](Layer-Certificates)
- [Layer: zones](Layer-Zones), for the SSL mode
- [Layer: origin pulls](Layer-Origin-Pulls), for the client certificate Cloudflare shows the origin
- [Order an advanced certificate](Certificates-Order-an-Advanced-Certificate)
- [Troubleshooting](Troubleshooting)
