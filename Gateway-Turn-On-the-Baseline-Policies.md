# Task: turn on the Gateway baseline policies

| | |
|---|---|
| **Product** | Cloudflare Gateway (Secure Web Gateway) |
| **File you edit** | `deployment/accounts/<account>/gateway.tfvars` |
| **Layer** | `gateway` (tier 2, account scoped) |
| **Prerequisite** | The account has Zero Trust set up |

The baseline is eight ready-made policies. You opt in by name and fill in what each
one reads. They sit at precedence 10 to 60, so nothing you add can get in front of
them.

```hcl
# Add "block_security_threats_http" once TLS inspection is on.
gateway_baseline_policies = [
  "block_security_threats",
]

# Optional. Leave it out to use the platform default:
# "Command and Control & Botnet" and "Malware".
gateway_security_categories = [
  "Command and Control & Botnet",
  "Malware",
  "Phishing",
]
```

## The catalogue

| Name | Type | Action | Precedence | Reads |
|---|---|---|---|---|
| `block_security_threats` | dns | block | 10 | `gateway_security_categories` |
| `bypass_trusted_application_types` | http | off (Do Not Inspect) | 15 | `gateway_bypass_application_types` |
| `bypass_trusted_applications` | http | off (Do Not Inspect) | 20 | `gateway_bypass_applications` |
| `block_security_threats_http` | http | block | 30 | `gateway_security_categories` |
| `block_disallowed_content` | dns | block | 40 | `gateway_blocked_content_categories` |
| `block_disallowed_content_http` | http | block | 45 | `gateway_blocked_content_categories` |
| `block_dlp_matches` | http | block | 50 | `gateway_dlp_profile_keys` and `gateway_dlp_profile_ids` |
| `quarantine_risky_downloads` | http | quarantine | 60 | `gateway_quarantine_file_types` |

The source is `deployment/layers/gateway/locals.gateway.tf`.

## Steps

1. Add the names you want to `gateway_baseline_policies`.
2. Fill in the input each one reads. An empty input fails the plan.
3. Once TLS inspection is on, pick DNS and HTTP in pairs, for example
   `block_security_threats` with `block_security_threats_http`.
   Why: a browser using DNS-over-HTTPS to another resolver never asks the DNS
   policy. The HTTP policy still sees the connection. Without inspection, the
   plan refuses the HTTP one (see below).
4. Open a pull request and read the plan. Each baseline shows as a new
   `cloudflare_zero_trust_gateway_policy` named `Baseline - ...`.
5. Merge, run `Terraform Apply`, and approve it.

## Choosing the inputs

**Categories.** Use the names the dashboard shows. A security category put in
`gateway_blocked_content_categories`, or the other way round, resolves but never
matches. Follow the dashboard's own grouping.

**Content categories** are an acceptable-use decision, so there is no platform
default. For example `"Gambling"` or `"Adult Themes"`.

**Bypass.** `gateway_bypass_applications = ["Microsoft 365"]` stops Gateway
decrypting that application. Nothing inside it is inspected or matched by DLP after
that. Keep the list short.

`gateway_bypass_application_types = ["Do Not Inspect"]` bypasses a whole type that
Cloudflare maintains. It can hold well over a hundred applications, so read its
members in the dashboard first.

**DLP.** Name a profile from `gateway_dlp_profiles` by key in
`gateway_dlp_profile_keys`. Name a predefined profile by its UUID from the dashboard
in `gateway_dlp_profile_ids`. The two are combined.

```hcl
gateway_baseline_policies = ["block_dlp_matches"]
gateway_dlp_profile_keys  = ["internal_identifiers"]

gateway_dlp_profiles = {
  internal_identifiers = {
    name                = "Internal identifiers"
    allowed_match_count = 5
    entries = [
      { name = "Project code", regex = "PRJ-[0-9]{6}" },
    ]
  }
}
```

Start with `allowed_match_count` above zero, read the Gateway logs, then tighten.
A loose pattern blocks legitimate uploads across the whole estate.

**Quarantine.** Keep `gateway_quarantine_file_types` short, for example
`["exe", "zip", "rar"]`. The user waits while the file is scanned.

## HTTP baselines need TLS inspection

The HTTP block, DLP and quarantine baselines only see HTTPS once TLS decryption is
on. Without it they apply to plain HTTP alone, while the dashboard shows them as
active. The two bypass baselines are read from the TLS handshake, so they do not
need it.

So the plan refuses these four while `gateway_settings` is `null` or
`tls_decrypt.enabled` is `false`, unless `allow_uninspected_http_policies = true`:

- `block_security_threats_http`
- `block_disallowed_content_http`
- `block_dlp_matches`
- `quarantine_risky_downloads`

The `account_b` sample shows the pattern: it selects `block_security_threats` alone
and leaves the HTTP pair for the change that turns inspection on. See
[Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection).

## A baseline already exists in the dashboard

`gateway_policy_import_ids` adopts a baseline too. Key it by the baseline's full
`name`, for example `"Baseline - block security threats (DNS)"`. See
[Layer: Gateway](Layer-Gateway#adopting-what-already-exists).

## What the plan will refuse

| Message | Fix |
|---|---|
| `A selected baseline policy has nothing to act on` | Fill in the input named in the error, or remove that baseline. |
| `gateway_baseline_policies must name entries from the catalogue` | A misspelt name. The error lists all eight. |
| `gateway_baseline_policies names the same baseline twice` | Remove the duplicate. |
| `A Gateway category name matches nothing in this account's category catalogue` | Fix the spelling. The error lists every valid name. |
| `A Gateway application name matches nothing in this account's application catalogue` | Use the dashboard's Application selector name. The error suggests near matches. |
| `A Gateway application type name matches nothing in this account's catalogue` | The error lists the valid types. |
| `A DLP profile key is not defined in gateway_dlp_profiles` | Add the profile, or fix the key. |
| `Each gateway_dlp_profile_ids entry must be a UUID` | Copy the UUID from the profile in the Zero Trust dashboard. |
| `Each gateway_quarantine_file_types entry must be one Cloudflare's file sandbox accepts` | Only `exe`, `pdf`, `doc`, `docm`, `docx`, `rtf`, `ppt`, `pptx`, `xls`, `xlsm`, `xlsx`, `zip`, `rar`. |
| `These HTTP policies are defined while TLS decryption is` | Remove the HTTP baseline from `gateway_baseline_policies` until inspection is on, or turn it on. See [Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection). |
| `A restricted Gateway action was requested` | `restricted_actions` also covers the baseline. With `["off"]` set, both bypass baselines are refused. |

## Related

- [Layer: Gateway](Layer-Gateway)
- [Add a Gateway policy](Gateway-Add-a-Gateway-Policy)
- [Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection)
- [Troubleshooting](Troubleshooting)
