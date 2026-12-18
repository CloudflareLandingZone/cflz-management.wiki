# Task: use a client certificate of your own

| | |
|---|---|
| **Product** | Cloudflare Authenticated Origin Pulls |
| **File you edit** | `deployment/accounts/<account>/origin_pulls.tfvars` |
| **Secret you set** | `TF_VAR_ORIGIN_PULL_CERTIFICATES` in the `<account>-plan` GitHub environment |
| **Layer** | `origin_pulls` (tier 3) |
| **Prerequisite** | The zone exists in `zones.tfvars` and its `ssl_mode` is `full` or `strict` |
| **Also needs** | Somebody who can set environment secrets, and somebody who runs the origin |

Use this when the origin must know a request came through **this** Cloudflare
account. Cloudflare's default certificate only proves it came through Cloudflare.

The tfvars names the certificate. The certificate and its private key go in a
secret, never in the file.

```hcl
origin_pulls = {
  primary = {
    enabled         = true
    certificate_key = "edge_client"
  }
}
```

`edge_client` is a name you choose. It must match a key in the secret exactly.

## Steps

1. Generate a client certificate and private key.
   Self-signed is normal here: the origin trusts this certificate itself, not a public CA.
2. Check the key file starts with `-----BEGIN PRIVATE KEY-----`, or the RSA or EC variant.
3. Build the secret value with `jq`, and set it on the `<account>-plan` environment:

   ```bash
   jq -n --rawfile cert edge.crt --rawfile key edge.key \
     '{edge_client: {certificate: $cert, private_key: $key}}' \
     | gh secret set TF_VAR_ORIGIN_PULL_CERTIFICATES --repo <owner/repo> --env <account>-plan
   ```

   `--rawfile` keeps the PEM line breaks. A value flattened to one line is rejected by Cloudflare.
4. Add `certificate_key` to the zone's entry in `origin_pulls.tfvars`, and open a pull request.
5. Read the plan. The zone should no longer appear in the default-certificate warning.
6. Merge, run `Terraform Apply`, and approve it.
7. Copy the zone's entry from `origin_trust_bundles` in the `<account>-origin_pulls-apply` job log, under `Outputs:`.
   With a certificate of your own, the bundle holds your certificate and not Cloudflare's CA.
8. Install it at the origin as the trusted client-certificate store. Then switch the origin to require a client certificate.
   See [What the origin must do](Layer-Origin-Pulls#what-the-origin-must-do).
9. Delete the local copy of the private key once you no longer need it.

## The secret holds every certificate for the account

The secret is one JSON object per account. Setting it replaces the whole value.

- Include every `certificate_key` the account's tfvars still names, zone-wide and per hostname.
- Leave out anything nothing names. The plan fails for both a missing key and an unused one.

```bash
jq -n \
  --rawfile ec edge.crt --rawfile ek edge.key \
  --rawfile ac api.crt  --rawfile ak api.key \
  '{edge_client: {certificate: $ec, private_key: $ek}, api_origin: {certificate: $ac, private_key: $ak}}' \
  | gh secret set TF_VAR_ORIGIN_PULL_CERTIFICATES --repo <owner/repo> --env <account>-plan
```

## Where the private key ends up

- In this layer's state, in plain text.
- In the saved plan, in plain text.
- Readable by any workflow run in the `<account>-plan` environment, which has no reviewer gate.

Anyone with any of those can present the certificate and be accepted by the
origin as the Cloudflare edge. If one leaks: upload a replacement, then remove
the old certificate from the origin's trust store.

## Rotating a certificate

Cloudflare does not renew an uploaded certificate. When one expires, every
origin connection it covers fails. Watch `expires_on` in the `certificates` output.

1. Generate the new certificate and key.
2. Add the new certificate to the origin's trust store, next to the old one.
   The origin checks the chain only, so it accepts either while both are installed.
3. Replace the PEM under the same key in the secret, using the `jq` command above with every other key included.
4. Nothing in git changed, so no plan runs by itself. [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually) for this account and the `origin_pulls` layer.
5. Read the plan: it replaces the certificate. The module creates the new one before destroying the old one, so the zone is never left without a certificate.
6. Approve the apply.
7. Remove the old certificate from the origin's trust store.

## Removing a certificate

1. Stop the origin requiring that certificate first.
2. Remove the `certificate_key` from the tfvars, and remove the key from the secret.
   Do both together. Between the two, any plan of this layer for the account fails.
3. If the certificate was ever deployed, revoke it.

Removing `certificate_key` but keeping `enabled = true` puts the zone back on
Cloudflare's default certificate.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These entries name a certificate that was not supplied` | The key is missing from the secret, or misspelt in one of the two places. Re-set the secret, or fix the tfvars. |
| `origin_pull_certificates holds certificates nothing refers to` | A key in the secret that no entry names. Remove it from the secret, or fix a misspelt `certificate_key`. Revoke it if it was ever deployed. |
| `zone_certificate does not look like PEM` | The PEM lost its header, footer or line breaks. Rebuild the secret with `jq -n --rawfile`. |
| `origin_pulls has entries with no matching zone in var.zones` | The zone key is not in `zones.tfvars`. |

## Related

- [Authenticated Origin Pulls layer overview](Layer-Origin-Pulls)
- [Turn on Authenticated Origin Pulls for a zone](Origin-Pulls-Turn-On-for-a-Zone)
- [Give one hostname its own certificate](Origin-Pulls-Give-a-Hostname-Its-Own-Certificate)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
- `VARIABLES_AND_SECRETS.md` in the repository, for every environment secret
