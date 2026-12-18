# Layer: Gateway

| | |
|---|---|
| **Product** | Cloudflare Gateway (Secure Web Gateway), part of Cloudflare One |
| **File you edit** | `deployment/accounts/<account>/gateway.tfvars` |
| **Layer folder** | `deployment/layers/gateway/` |
| **Tier / order** | Tier 2. Account scoped, so it touches no zone and waits on no other layer. |
| **Depends on** | Nothing at plan time. The `devices` layer decides what traffic reaches Gateway at all. |
| **Modules** | `lz-gateway` 1.1.0, `lz-zerotrust-list` 1.0.0, `lz-dlp-profile` 1.0.0, `lz-dns-location` 1.0.0 |
| **Apply environment** | `<account>-gateway-apply`, with an account token holding `Zero Trust:Edit` |

Gateway filters what your users and sites reach on the internet. You name things in
`gateway.tfvars` (categories, applications, list keys) and the layer turns them into
Cloudflare's IDs and expressions at plan time.

## What this layer manages

- DNS, network, HTTP, resolver and egress policies (`gateway_policies`).
- The platform baseline: eight ready-made policies you opt into by name.
- Account-level Gateway settings, including TLS decryption (`gateway_settings`).
- The root CA Gateway presents when it decrypts (`gateway_inspection_certificate`).
- Zero Trust lists that policies read (`gateway_lists`).
- Custom DLP profiles (`gateway_dlp_profiles`).
- DNS locations: sites filtered without the Cloudflare One client (`gateway_dns_locations`).

## What it does not manage

| Thing | Where it lives |
|---|---|
| Gateway proxy on or off for devices, root CA installation by the client, split tunnels, Local Domain Fallback | [Layer: Devices](Layer-Devices), `devices.tfvars` |
| Device posture checks. A policy names them by ID in `device_posture_check_ids`. | [Layer: Device posture](Layer-Device-Posture). Read the IDs from its `device_posture_rule_ids` output. |
| Access applications, identity providers and Access policies | [Layer: Zero Trust](Layer-Zero-Trust) |
| Cloudflare's predefined DLP profiles | Not created anywhere. Reference one by UUID in `gateway_dlp_profile_ids` or `match.dlp_profile_ids`. |
| Getting the root CA onto devices | Outside Terraform: the client, or your MDM. |

Traffic a split tunnel excludes never reaches any Gateway policy. If a rule looks
right and never fires, check the `devices` layer first.

## Precedence: the one rule to remember

Every policy in the account needs its own precedence number, across all types.

A DNS policy and an HTTP policy cannot both use `100`. The module refuses the plan,
because Cloudflare rejects the second one with a 409.

| Range | Belongs to |
|---|---|
| 1 to 99 | The platform baseline (it uses 10 to 60). Refused for your policies. |
| 100 and up | Your policies in `gateway_policies`. Leave gaps so you can insert later. |

Give each type its own band. The `account_a` sample uses these:

| Type | Band |
|---|---|
| `dns` | 1000 to 1199 |
| `network` | 2000 to 2999 |
| `http` | 3000 to 3399 |

Gateway walks each type in ascending precedence and stops at the first `allow` or
`block` that matches. An `allow` placed above a `block` exempts whatever it matches.

## Policy identity is the name

The module keys each policy by its `name`, lower-cased and trimmed.

- Changing `name` destroys and recreates the policy. For a block, that is a moment with no rule.
- Renaming the `gateway_policies` key changes nothing at Cloudflare. The key is only a handle for the layer's checks and error messages.
- Two names that differ only in case collide.

## Inputs at a glance

Full reference: the `description` blocks in
`deployment/layers/gateway/variables.tf`.

### Set in `gateway.tfvars`

| Input | What it is for |
|---|---|
| `gateway_baseline_policies` | Which baseline policies this account opts into, by name. Empty by default. |
| `gateway_security_categories` | Security category names for the two threat baselines. Platform default: `Command and Control & Botnet`, `Malware`. |
| `gateway_blocked_content_categories` | Content category names for the two content baselines. Acceptable use, so no default. |
| `gateway_bypass_applications` | Application names the baseline Do Not Inspect rule exempts, for example `Microsoft 365`. |
| `gateway_bypass_application_types` | Application type names the baseline type bypass exempts, for example `Do Not Inspect`. |
| `gateway_dlp_profile_keys` | Keys into `gateway_dlp_profiles` for the baseline DLP block. |
| `gateway_dlp_profile_ids` | UUIDs of predefined or dashboard-built DLP profiles for the baseline DLP block. |
| `gateway_quarantine_file_types` | File types the baseline quarantine rule sends to the sandbox. Only `exe`, `pdf`, `doc`, `docm`, `docx`, `rtf`, `ppt`, `pptx`, `xls`, `xlsm`, `xlsx`, `zip`, `rar`. |
| `gateway_policies` | Your own policies, keyed by a lowercase handle. |
| `gateway_lists` | Zero Trust lists (DOMAIN, IP, URL, EMAIL and others) that policies read by key. |
| `gateway_dlp_profiles` | Custom DLP profiles and their regex patterns. |
| `gateway_dns_locations` | Sites whose DNS is filtered without the client. |
| `gateway_settings` | Account-wide switches: `tls_decrypt`, `inspection`, `antivirus`, `sandbox`, `block_page` and more. `null` leaves the dashboard in charge. Setting it adopts the existing object, see [Adopting what already exists](#adopting-what-already-exists). |
| `gateway_inspection_certificate` | Generate and activate the root CA. `null` means not managed here. |
| `gateway_policy_import_ids` | Dashboard policies to adopt instead of copying: policy `name` to its existing rule ID. Empty by default. |

### Platform defaults in `defaults.auto.tfvars`

An account can override any of these in its own `gateway.tfvars`. Do it on a pull
request that says why.

| Input | Default | What it does |
|---|---|---|
| `reserved_precedence_ceiling` | `100` | Precedence below this is baseline only. |
| `restricted_actions` | `[]` | Actions no policy may use, baseline included. `["off"]` also refuses the two baseline bypass policies. |
| `default_block_notification` | On, with a stock message | Client notification on every block that sets none. |
| `default_untrusted_cert_action` | `"error"` | Added to every HTTP `allow` that sets none. |
| `allow_uninspected_http_policies` | `false` | Guard: account or selected baseline HTTP policies while TLS decryption is off or unmanaged. Do Not Inspect (`off`) is not counted. |
| `allow_dlp_payload_logging` | `false` | Guard: storing matched DLP content in logs. |
| `allow_disabling_dnssec_validation` | `false` | Guard: turning DNSSEC validation off on a policy. |
| `allow_untrusted_certificate_pass_through` | `false` | Guard: serving sites with invalid certificates silently. |
| `allow_antivirus_fail_closed` | `false` | Guard: blocking every file that could not be scanned. |

## Outputs worth knowing

Outputs print at the end of the `Terraform apply` step in the
`<account>-gateway-apply` job.

| Output | Use it for |
|---|---|
| `policy_expressions` | The expression each policy compiled into. Check this before trusting a new rule. |
| `policies_by_type` | The real evaluation order per type. |
| `inspection_certificate_binding_status`, `inspection_certificate_pem`, `inspection_certificate_expires_on` | Rolling out TLS inspection. |
| `lists`, `dlp_profile_ids` | IDs another layer or a dashboard rule needs. |
| `dns_locations` | The resolver addresses, DoH URL and DoT hostname to configure on each site. |

## Guardrails

Most failures are the plan refusing something on purpose. Search the message for the
first few words below.

### Names and keys

| Message starts with | Fix |
|---|---|
| `A Gateway category name matches nothing in this account's category catalogue` | Correct the spelling. The error lists every valid name. |
| `A Gateway application name matches nothing in this account's application catalogue` | Use the name the dashboard's Application selector shows. The error lists up to 40 near matches. |
| `A Gateway application type name matches nothing in this account's catalogue` | The error lists the valid types. A single application goes in `applications`, not `application_types`. |
| `A selected baseline policy has nothing to act on` | Fill in the input that baseline reads, or remove it from `gateway_baseline_policies`. |
| `gateway_baseline_policies must name entries from the catalogue` | A misspelt baseline name. The error lists all eight. |
| `gateway_policies keys must be lowercase alphanumeric with underscores` | Rename the key, for example `block_bad_domains`. |
| `Two gateway_policies entries share a name` | Give each policy a unique `name`. Names are compared lower-cased. |
| `A policy names a list key that gateway_lists does not define` | Add the list, or fix the key. Defined keys are in the error. |
| `A policy reads a list through a selector that cannot use its type` | DOMAIN lists for domain, host and SNI selectors; IP for IP selectors; URL for `url_list_keys`; EMAIL for `user_email_list_keys`. |
| `A DLP profile key is not defined in gateway_dlp_profiles` | Add the profile, or name a predefined profile by UUID in `dlp_profile_ids` instead. |
| `A policy names a DNS location key that gateway_dns_locations does not define` | Add the location, or fix the key. |
| `Each gateway_policy_import_ids value must be the existing Gateway rule's UUID` | Copy the rule's `id` from the query in `imports.tf`. |

### Policies

| Message starts with | Fix |
|---|---|
| `These policies claim a precedence reserved for the platform baseline` | Use 100 or higher. |
| `Two policies share a precedence` | Give every policy in the account, of every type, its own number. |
| `These policies use an action their policy type does not have` | DNS: `allow`, `block`, `override`, `safesearch`, `ytrestricted`. Network: `allow`, `block`, `l4_override`. HTTP: `allow`, `block`, `off`, `on`, `scan`, `noscan`, `isolate`, `noisolate`, `quarantine`, `redirect`. |
| `These selectors do not exist for the policy type they were used on` | For example ports on a DNS policy, or `domains` on a network policy (use `sni_domains`). The error explains each. |
| `These policies name no selector at all` | Add a `match` or `identity`, or set `match_all_traffic = true` for a deliberate catch-all. |
| `These policies combine match_all_traffic with an action that removes enforcement` | A catch-all may only block, isolate, scan or redirect. |
| `A Do Not Inspect policy (action = "off") matches on something only visible after TLS decryption` | Match on applications, hosts, domains, categories or IPs instead of URLs, methods, file types or DLP. |
| `These policies match on a DLP profile but use an action that stops the request body being scanned` | Use `block`, `isolate` or `quarantine`. |
| `These policies set both a structured matcher and a raw expression` | Use `match` or `traffic_expression`, not both. |
| `These policies use an action that needs a setting to go with it` | `redirect`, `quarantine`, `override` and `l4_override` each need their `settings` block. |
| `These settings were given to a policy type that does not honour them` | Move or remove the setting. The error lists which type each one belongs to. |
| `A restricted Gateway action was requested` | The action is in `restricted_actions`. Change the action, or change that list on its own pull request. |
| `Each policies[*].match destination_ip_cidrs and source_ip_cidrs entry must be a CIDR range` | A single address needs `/32`. |

### Inspection and settings

| Message starts with | Fix |
|---|---|
| `These HTTP policies are defined while TLS decryption is` | Turn on inspection: see [Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection). Or drop the HTTP rules until it is on, a baseline one from `gateway_baseline_policies`. For a staged rollout, set `allow_uninspected_http_policies = true` for now. |
| `TLS decryption is off but these HTTP policies only match on fields that exist after decryption` | The same problem, caught by the module when `gateway_settings` is managed. Same fix. |
| `settings.body_scanning is configured while settings.tls_decrypt.enabled is false` | Turn on `tls_decrypt`, or drop `body_scanning`. |
| `settings.certificate.id names an inspection CA while settings.tls_decrypt.enabled is false` | Drop `certificate.id` until inspection is on. |
| `inspection_certificate generates and activates a CA while settings.certificate.id names an existing one` | Pick one: `gateway_inspection_certificate` or `certificate.id`. |
| `settings.antivirus.fail_closed = true blocks any file` | Set `fail_closed = false`, or set `allow_antivirus_fail_closed = true` on purpose. |
| `These policies turn on DLP payload logging` | Remove `payload_log_enabled`, or set `allow_dlp_payload_logging = true` for a named investigation and turn it off after. |
| `These policies disable DNSSEC validation` | Fix the signing on the zone instead. |
| `An untrusted certificate is set to pass through` | Use `"error"` or `"block"`. |

### Lists, DLP profiles and DNS locations

| Message starts with | Fix |
|---|---|
| `These entries are not valid for a` | Wrong format for the list type. DOMAIN takes a bare hostname with no wildcard; URL takes no trailing slash. |
| `These IP entries are not in the form Cloudflare stores them` | Put a CIDR on its boundary, for example `192.0.2.0/24`, not `192.0.2.7/24`. |
| `The same entry appears more than once` | Remove the duplicate. |
| `items must contain at least one entry` | An empty list matches nothing. Add an entry or remove the list. |
| `These entry patterns do not compile` | No lookaround or backreferences. |
| `These entry patterns match the empty string` | Anchor the pattern on something that must be present, for example `[0-9]{16}` not `[0-9]*`. |
| `Every entry in this profile is disabled` | Enable at least one entry. |
| `Every endpoint on this location is disabled` | Enable at least one of `ipv4`, `ipv6`, `doh`, `dot`. |
| `endpoints.ipv4 is enabled with no networks` | Add the site's public egress range to `networks`, or set a dedicated address pair in `dns_destination_ips_id`. |
| `These endpoints answer any source` | Restrict `networks` on the endpoint, or set `doh.require_token = true`. |
| `Each networks entry must be an IPv4 CIDR of /24 or smaller` | Split a wider range into /24s. |
| `More than one DNS location sets client_default` | Set it on one location only. |

## Adopting what already exists

`deployment/layers/gateway/imports.tf` adopts existing objects. You never edit that
file: every account runs it, so the IDs go in each account's `gateway.tfvars`.

| Object | What happens |
|---|---|
| Account settings | Adopted automatically whenever `gateway_settings` is set. The import ID is the account ID. No-op once in state. |
| Policies made in the dashboard | Not matched by name. List them in `gateway_policy_import_ids`, or the layer creates a second copy. A shared precedence fails the create with 409. |
| Inspection certificate | Not imported. Name an active CA with `gateway_settings.certificate.id` and leave `gateway_inspection_certificate` null. |
| Lists, DLP profiles, DNS locations | Not imported. Check the dashboard for one of the same name before the first apply. |

To adopt a dashboard policy, map its `name` to its existing rule ID. Names are
compared lower-cased and trimmed.

```hcl
gateway_policy_import_ids = {
  "Block third-party DNS resolvers" = "00000000-0000-0000-0000-000000000000"
}
```

1. List the existing rules with the API query in the comments of `imports.tf`. It needs a read token.
2. Add a policy with the same `name` to `gateway_policies`, or select the matching baseline.
3. Add the entry above, open a pull request, and check the plan shows an import, not a create.
4. A name that matches no defined policy fails the plan.
5. Remove the entry on a later pull request, once the apply has adopted it.

Setting `gateway_settings` back to `null` drops the object from state. Its last
configuration stays at Cloudflare.

## Known gaps in the code

- **`settings.add_headers` is not an input.** The two tenant restriction policies in `account_a` set it, but neither the layer nor the module declares it, so Terraform discards it. Enabled, they would be plain `allow` rules that add no headers. `account_a` ships them disabled with a "DO NOT ENABLE YET" comment.
- **The `policy_precedence` output description** says precedence is per type. It is not: it is unique across the account.
- **A `schedule` on an `http` or `network` policy is not refused by the plan.** Cloudflare accepts `schedule` only on `dns` and `resolver` policies (module comment). The plan only refuses it on `egress`. That is why `account_a`'s streaming rule is a DNS policy.

## Related

- [Turn on the baseline policies](Gateway-Turn-On-the-Baseline-Policies)
- [Add a Gateway policy](Gateway-Add-a-Gateway-Policy)
- [Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
- `deployment/README.md`, section "Gateway (Secure Web Gateway)", for resolver and egress policies
