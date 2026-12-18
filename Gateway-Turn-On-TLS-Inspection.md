# Task: turn on TLS inspection

| | |
|---|---|
| **Product** | Cloudflare Gateway (Secure Web Gateway) |
| **File you edit** | `deployment/accounts/<account>/gateway.tfvars` |
| **Layer** | `gateway` (tier 2, account scoped) |
| **Prerequisite** | Devices on the Cloudflare One client with the Gateway proxy on (`devices` layer) |
| **Takes** | Two pull requests, with the root CA rolled out to devices in between |

Without TLS inspection, HTTP policies only see plain HTTP. On an HTTPS estate they
enforce nothing, while the dashboard lists them as active.

Do this in two pull requests. If you turn on decryption before devices trust the
root CA, every HTTPS site shows a certificate error.

```hcl
# Pull request 1: generate and activate the root CA.
gateway_inspection_certificate = {
  validity_period_days = 1826 # the default, five years
}
```

```hcl
# Pull request 2: once devices trust the root, turn on decryption.
gateway_inspection_certificate = {
  validity_period_days = 1826
}

gateway_settings = {
  tls_decrypt = { enabled = true }
}
```

## Before you start

1. **Check the Gateway proxy is on.** In `devices.tfvars`,
   `device_settings.gateway_proxy_enabled` should be `true`.
   Why: with it off, no network or HTTP policy sees device traffic at all.
2. **Decide how the root reaches devices.** Either let the client install it
   (`root_certificate_installation_enabled = true` in `devices.tfvars`), or push it
   with your MDM. BYOD and unmanaged devices need a plan of their own.
3. **Ask a platform maintainer to adopt the settings object.** The account already
   has one. This layer has no `imports.tf`, although its comments say it does.
   Without an import, the first apply writes the object from your file alone, and
   dashboard-only values are at risk. The import address is
   `module.gateway.cloudflare_zero_trust_gateway_settings.this["<account_id>"]`.

## Steps

1. **Pull request 1: set `gateway_inspection_certificate`.** Leave
   `gateway_settings` alone for now. The plan shows one new
   `cloudflare_zero_trust_gateway_certificate`.
2. **Merge, run `Terraform Apply`, and approve it.** Nothing changes for users yet: a CA is only
   presented once decryption is on.
3. **Read the outputs** at the end of the `Terraform apply` step in the
   `<account>-gateway-apply` job:
   - `inspection_certificate_binding_status`: `available` means Gateway can use
     it. Activation is asynchronous, so the run can end at `pending_deployment`.
     If it does, confirm it has reached `available` before pull request 2.
   - `inspection_certificate_pem`: the public root to hand to your MDM.
   - `inspection_certificate_expires_on`: put this date in a calendar.
4. **Roll the root out to devices.** Start with a pilot group, then the estate.
5. **Pull request 2: add `gateway_settings` with `tls_decrypt = { enabled = true }`.**
   Do not set `gateway_settings.certificate.id`. The module fills it in from the
   certificate it manages.
6. **Read the plan carefully.** It is the first one that shows what Terraform
   believes the account's settings look like. Fields you leave out are left as
   they are in the dashboard.
7. **Merge, run `Terraform Apply`, and approve it.** Test from a pilot device: an HTTP block should
   now show on an HTTPS site.

## Landing HTTP policies before inspection

The plan refuses `http` policies in `gateway_policies` while decryption is off or
`gateway_settings` is `null`. To land the policies first, set this for now:

```hcl
allow_uninspected_http_policies = true
```

Put it back to `false` in pull request 2. Do Not Inspect (`action = "off"`)
policies are not counted, because they work on the handshake.

## Using a CA you already have

If the account's CA was made in the dashboard, or is your own root, leave
`gateway_inspection_certificate` out. Name the certificate instead:

```hcl
gateway_settings = {
  tls_decrypt = { enabled = true }
  certificate = { id = "00000000-0000-0000-0000-000000000000" }
}
```

## Renewing or replacing the root

Nothing renews the root. Before `inspection_certificate_expires_on`, change
`validity_period_days`. That replaces the certificate: the new one is created and
activated before the old one is removed.

The new root must reach every device before it is presented. Treat it like pull
request 1 again.

## Other settings in the same object

All optional. See `gateway_settings` in `deployment/layers/gateway/variables.tf`.

| Field | What it does |
|---|---|
| `inspection` | `"static"` or `"dynamic"`. Dynamic also catches HTTPS on unusual ports. |
| `protocol_detection` | Identify protocols from the first bytes, not the port. |
| `body_scanning` | `"deep"` or `"shallow"` DLP body inspection. Needs decryption on. |
| `antivirus` | Upload and download scanning. `fail_closed` is guarded. |
| `sandbox` | Detonate files before delivery. |
| `block_page` | The account-wide block page. |
| `activity_log` | Write Gateway activity logs. |

## What the plan will refuse

| Message | Fix |
|---|---|
| `These HTTP policies are defined while TLS decryption is` | Turn on `tls_decrypt`, or set `allow_uninspected_http_policies = true` for a staged rollout. |
| `TLS decryption is off but these HTTP policies only match on fields that exist after decryption` | The same check, from the module, when `gateway_settings` is managed. It covers baseline HTTP policies too. |
| `inspection_certificate generates and activates a CA while settings.certificate.id names an existing one` | Use one or the other. |
| `settings.certificate.id names an inspection CA while settings.tls_decrypt.enabled is false` | Drop `certificate.id` until decryption is on. |
| `settings.certificate.id must be the UUID of a certificate` | Copy the UUID from the dashboard. |
| `settings.body_scanning is configured while settings.tls_decrypt.enabled is false` | Turn on decryption, or remove `body_scanning`. |
| `settings.antivirus.fail_closed = true blocks any file` | Set `fail_closed = false`, or `allow_antivirus_fail_closed = true` on purpose. |
| `inspection_certificate.validity_period_days must be between 1 and 10950 days` | Pick a value in range. |

Cloudflare itself rejects `tls_decrypt.enabled = true` on an account with no active
CA, with error 400 code 2211. That is why the certificate comes first.

## Related

- [Layer: Gateway](Layer-Gateway)
- [Turn on the baseline policies](Gateway-Turn-On-the-Baseline-Policies)
- [Add a Gateway policy](Gateway-Add-a-Gateway-Policy)
- [Layer: Devices](Layer-Devices): the Gateway proxy and root CA installation
- [Troubleshooting](Troubleshooting)
