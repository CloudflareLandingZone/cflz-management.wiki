# Task: add a Gateway policy

| | |
|---|---|
| **Product** | Cloudflare Gateway (Secure Web Gateway) |
| **File you edit** | `deployment/accounts/<account>/gateway.tfvars` |
| **Layer** | `gateway` (tier 2, account scoped) |
| **Prerequisite** | For an `http` policy, TLS inspection is on. See [Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection). |

Add an entry under `gateway_policies`, then open a pull request.

```hcl
gateway_policies = {
  block_known_bad_domains = {
    name        = "Block known bad domains"
    type        = "dns"
    action      = "block"
    precedence  = 1030
    description = "Domains this account has decided not to resolve"

    # `domains` matches the domain and every subdomain.
    match = {
      domains = ["bad.example.net"]
    }

    settings = {
      block_reason       = "This domain is blocked by your organisation."
      block_page_enabled = true
    }
  }
}
```

## Steps

1. **Pick the type.** It decides what the policy can see.

   | Type | Sees | Use it for |
   |---|---|---|
   | `dns` | The hostname, before any connection | Cheap blocks by domain or category |
   | `network` | Ports, protocols, IPs and the TLS SNI | Blocking ports, or traffic to address ranges |
   | `http` | The decrypted request | URLs, uploads, downloads, DLP, isolation |
   | `resolver` | The DNS query | Sending internal names to private DNS servers. Never filters. |
   | `egress` | Proxied L4 traffic | Choosing the public IP traffic leaves from. Never filters. |

2. **Pick the action.** It must belong to the type.
   - `dns`: `allow`, `block`, `override`, `safesearch`, `ytrestricted`
   - `network`: `allow`, `block`, `l4_override`
   - `http`: `allow`, `block`, `off`, `on`, `scan`, `noscan`, `isolate`, `noisolate`, `quarantine`, `redirect`
   - `resolver`: `resolve`. `egress`: `egress`.

3. **Pick a precedence.** It must be 100 or higher and not used by any other policy
   in the account, of any type. Search the whole file for the number. Keep each
   type in its own band, as `account_a` does: `dns` 1000s, `network` 2000s, `http`
   3000s. Leave gaps, for example steps of 10.

4. **Write the `match`.** Name things, do not number them.
   - Destination terms are OR'd: `domains`, `hosts`, `applications`,
     `content_categories`, `security_categories`, `destination_ip_cidrs` and the
     list keys.
   - Constraints are AND'd on top: `source_ip_cidrs`, `destination_ports`,
     `protocols`, `http_methods`, `upload_file_types`, `download_file_types`, DLP
     profiles, DNS locations.
   - `negate = true` inverts the whole match.

5. **Optionally scope it to people** with `identity`: `user_emails`,
   `user_group_names`, `user_group_emails`, `user_group_ids` or
   `user_email_list_keys`. These are OR'd. A policy can have `identity` and no
   `match`.

6. **Open a pull request** and read the plan. The new policy shows as a
   `cloudflare_zero_trust_gateway_policy` with its compiled `traffic` expression.
   After apply, the `policy_expressions` output shows the same.

7. **Merge, run `Terraform Apply`, and approve it.**

## Block a list of domains instead

Put the entries in a list and point the policy at its key. A list can hold up to
1,000 entries by default (`max_items`).

```hcl
gateway_lists = {
  threat_feed_domains = {
    name = "Threat feed domains"
    type = "DOMAIN"
    items = [
      { value = "bad.example.net", description = "From the threat feed" },
    ]
  }
}

gateway_policies = {
  block_threat_feed_domains = {
    name       = "Block threat feed domains"
    type       = "dns"
    action     = "block"
    precedence = 1070
    match      = { domain_list_keys = ["threat_feed_domains"] }
  }
}
```

The list type must suit the selector:

| List type | Selectors |
|---|---|
| `DOMAIN` | `domain_list_keys`, `host_list_keys`, `sni_domain_list_keys`, `sni_host_list_keys` |
| `IP` | `destination_ip_list_keys`, `source_ip_list_keys` |
| `URL` | `url_list_keys` (HTTP only) |
| `EMAIL` | `identity.user_email_list_keys` |

Terraform owns every entry. One added in the dashboard is removed by the next apply.

Changing a list changes what every policy reading it matches. Those policies do not
appear in the plan, so review a list diff with that in mind.

## Exempt something from a block

Put an `allow` at a lower precedence than the `block`. Gateway stops at the first
`allow` or `block` that matches.

```hcl
gateway_policies = {
  allow_sanctioned_smtp_relay = {
    name       = "Allow the sanctioned SMTP relay"
    type       = "network"
    action     = "allow"
    precedence = 2000
    match = {
      destination_ip_cidrs = ["203.0.113.25/32"]
      destination_ports    = [587]
      protocols            = ["tcp"]
    }
  }

  block_direct_smtp = {
    name       = "Block direct outbound SMTP"
    type       = "network"
    action     = "block"
    precedence = 2010
    match = {
      destination_ports = [25, 465, 587]
      protocols         = ["tcp"]
    }
  }
}
```

An `allow` exempts what it matches from every policy of that type below it, not just
the next one.

## The policy already exists in the dashboard

The layer does not match dashboard policies by name. Add the same policy here and it
creates a second copy, or fails with 409 if the precedence is taken.

Adopt it instead. Map its `name` to its existing rule ID in the same
`gateway.tfvars`:

```hcl
gateway_policy_import_ids = {
  "Block known bad domains" = "00000000-0000-0000-0000-000000000000"
}
```

1. Find the rule ID with the API query in the comments of
   `deployment/layers/gateway/imports.tf`. It needs a read token.
2. Write the policy in `gateway_policies` with the same `name`. Copy the
   dashboard's settings, so the first plan changes nothing you did not mean.
3. Open a pull request. The plan should show the policy imported, not created.
4. After the apply, remove the entry on a follow-up pull request.

## Things that catch people out

- **Changing `name` destroys and recreates the policy.** The module keys policies by
  lower-cased name. For a block, that is a moment with no rule. Renaming the key
  changes nothing at Cloudflare.
- **A single IP needs `/32`.** `203.0.113.25` on its own fails.
- **Do Not Inspect (`off`) only sees the handshake.** It can match applications,
  hosts, domains, categories and IPs, never URLs, methods, file types or DLP.
- **A catch-all needs `match_all_traffic = true`**, and it may only block, isolate,
  scan or redirect.
- **Block pages differ by type.** `block_page_enabled` turns on Cloudflare's block
  page for a DNS block. `block_page` sends an HTTP block to your own page. Every
  block also gets the platform client notification unless it sets its own
  `notification`.
- **Group names** in `user_group_names` are the names the identity provider sends.
  For Entra ID that needs `support_groups` on the provider in `zerotrust.tfvars`.
- **`schedule` and `expiration`** limit when a policy applies. A day left out of
  `schedule` means the policy does not apply that day. Cloudflare accepts
  `schedule` only on `dns` and `resolver` policies, and `expiration` only on `dns`.
  The plan only catches this on `egress`, so check the type yourself.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These policies claim a precedence reserved for the platform baseline` | Use 100 or higher. |
| `Two policies share a precedence` | Unique across the whole account, all types together. |
| `These policies use an action their policy type does not have` | See step 2. |
| `These selectors do not exist for the policy type they were used on` | For example use `sni_domains` on a `network` policy, not `domains`. |
| `These policies name no selector at all` | Add a `match` or `identity`, or set `match_all_traffic = true`. |
| `These HTTP policies are defined while TLS decryption is` | See [Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection). Baseline HTTP policies count too. |
| `A Gateway category name matches nothing` | The error lists every valid name. |
| `A Gateway application name matches nothing` | The error suggests up to 40 near matches. |
| `A policy names a list key that gateway_lists does not define` | Add the list, or fix the key. |
| `A policy reads a list through a selector that cannot use its type` | See the list type table above. |
| `These policies use an action that needs a setting to go with it` | `redirect`, `quarantine`, `override` and `l4_override` need their `settings` block. |
| `Two gateway_policies entries share a name` | Names must be unique, compared lower-cased. |
| `These entries are not valid for a` | A list entry in the wrong format, for example a wildcard in a DOMAIN list. |
| `Each gateway_policy_import_ids value must be the existing Gateway rule's UUID` | Copy the rule's `id` from the `imports.tf` query. |

The full list is on [Layer: Gateway](Layer-Gateway#guardrails).

## Related

- [Layer: Gateway](Layer-Gateway)
- [Turn on the baseline policies](Gateway-Turn-On-the-Baseline-Policies)
- [Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection)
- `deployment/README.md`, section "Gateway (Secure Web Gateway)", for resolver and
  egress policy examples
- [Troubleshooting](Troubleshooting)
