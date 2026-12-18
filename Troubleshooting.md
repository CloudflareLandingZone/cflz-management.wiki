# When it goes wrong

Most failures are a guardrail that fired before anything reached Cloudflare.
The fix is usually in the message itself.

Start with the list below. If your message is not there, jump to
[your layer](#guardrails-by-layer).

## First, check these

| You see | Why | Do this |
|---|---|---|
| `403`, `request is not authorized`, or a `Token did not verify` warning | The run's Cloudflare token lacks a permission. A plan uses the read-only `<account>-plan` token. An apply uses that layer's `<account>-<layer>-apply` token. | Ask a repository admin to add the permission to that environment's token. See [Token and secret problems](#token-and-secret-problems). |
| `Error acquiring the state lock` or `PreconditionFailed` | A run died holding the lock on that account and layer. | Check nothing is still running, then run the Terraform State Unlock workflow. See [The state is locked](#the-state-is-locked). |
| `missing secret ...`, or `Missing expression` on `<value for var....>` | A secret is not set. Every `TF_VAR_*` layer secret lives in the `<account>-plan` environment, not in an apply environment. | Ask a repository admin to set it. See [Token and secret problems](#token-and-secret-problems). |
| A tier 3 layer fails on `data.cloudflare_zone.this` | The zone is in `zones.tfvars` but has not been applied yet. | Run Terraform Apply with `layer = all`, or apply `zones` first. See [A tier 3 layer cannot find the zone](#a-tier-3-layer-cannot-find-the-zone). |
| `assigns variables from more than one layer` | One `.tfvars` file sets inputs that belong to two layers. | Split it so each file feeds one layer. See [A file feeds more than one layer](#a-file-feeds-more-than-one-layer). |
| `is assigned in both ... both passed to <layer>` | Two `.tfvars` files in one account set the same input. | Keep the input in one file. See [A file feeds more than one layer](#a-file-feeds-more-than-one-layer). |
| You merged, but nothing changed at Cloudflare | Merging does not start an apply. | Run the Terraform Apply workflow by hand. See [Nothing ran after the merge](#nothing-ran-after-the-merge). |

## Pipeline problems

### CI failed

CI runs on every pull request. It plans offline, with no secrets, and skips layers
that read Cloudflare at plan time. A green CI does not prove the live plan will pass.

| Check or message | What happened |
|---|---|
| `terraform fmt` | Formatting only. The log prints the exact diff, so apply it by hand. The official Terraform extension for VS Code formats on save. |
| `Every account var file is claimed by at least one layer` (`no layer declares the variables in ...`) | A file in an account folder assigns a variable no layer declares. Fix the name, or delete the file. |
| `Each layer gets each variable from one var file` | Two files in one account assign the same variable, or one file mixes two layers' variables. The error names the account, the layer and the files. See [A file feeds more than one layer](#a-file-feeds-more-than-one-layer). |
| `Nothing secret is tracked in git` | A state file, a saved plan, a `terraform.tfvars` or a `*.local.tfvars` is tracked, or a `.gitignore` edit broke the rules. Remove the file from git. |
| `... is not one of the opt-in variables its ci-offline-plan marker lists` | A layer code change, not an account change. An import in an `imports.tf` with a `# ci-offline-plan: opt-in-imports` line (today `ai_gateway` and `turnstile`) loops over a variable that line does not name. Add the variable to the line, or loop over a listed one. |

### Token and secret problems

Each account has one `<account>-plan` environment and one `<account>-<layer>-apply`
environment per layer. Each holds its own `CLOUDFLARE_API_TOKEN`.

| Message | Fix |
|---|---|
| `missing secret CLOUDFLARE_API_TOKEN (environment '<name>')` | That environment does not exist yet, or has no token. Administration, not configuration. See [Platform administration](Platform-Administration). |
| `Malformed API token` | The token has whitespace in it. Re-set the secret by piping the value in. |
| `Wrong credential type` | That is a Global API Key (`cfk_`). Create an API token instead. |
| `Token did not verify` (a warning) | The token is revoked, expired or scoped to another account. The run carries on, and Terraform gives the real error. |
| `403` on a plan | The read-only plan token lacks the `Read` permission for that product. A new layer needs another product's `Read`. |
| `403 request is not authorized` on an apply | The layer's apply token lacks an `Edit` permission. For `rules` it is often one rule type only. See [Layer: rules](Layer-Rules#guardrails). |
| `Missing expression` on `<value for var.identity_provider_secrets>` | Set `TF_VAR_IDENTITY_PROVIDER_SECRETS` in `<account>-plan`. Use `{}` if there are none. |
| `variable MODULES_APP_ID is empty or not set`, or the same for `MODULES_APP_PRIVATE_KEY` | Only on a repository that reads private module forks. A repository admin sets both. See [Platform administration](Platform-Administration#2-repository-variables-and-secrets). |
| A layer's own check names a missing secret | Add it under the same key to the `TF_VAR_*` secret in `<account>-plan`. The plan reads it; the apply reuses the saved plan. |

The full list is in
[VARIABLES_AND_SECRETS.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/VARIABLES_AND_SECRETS.md#when-a-run-says-something-is-missing).

### The state is locked

`Error acquiring the state lock` with `PreconditionFailed` means a lock object was left
behind. Every later run for that account and layer fails until it is cleared.

1. Check the Actions tab for a plan or apply still running for that pair. If there is one, the lock is real. Wait for it, or cancel it.
2. Run the **Terraform State Unlock** workflow with the account, the layer, the lock `ID` from the error, and the layer name again as `confirm`. Leave `dry_run` ticked the first time.
3. Run it again with `dry_run` unticked. Both runs wait for approval in `<account>-<layer>-apply`.
4. Re-run the plan.

If an apply died, read the next plan carefully. The lock does not say how far it got.
Details: [A cancelled run left the state locked](https://github.com/CloudflareLandingZone/cflz-management/blob/main/.github/workflows/README.md#a-cancelled-run-left-the-state-locked).

### A tier 3 layer cannot find the zone

Layers apply in three tiers. Each tier is planned only after the one before it has applied.

| Tier | Layers |
|---|---|
| 1 | `account_governance` |
| 2 | `zones`, `ai_gateway`, `bulk_redirects`, `d1`, `device_posture`, `devices`, `gateway`, `lists`, `turnstile`, `wan` |
| 3 | `certificates`, `dns`, `load_balancing`, `logpush`, `notifications`, `origin_pulls`, `pages`, `r2`, `rules`, `tunnels`, `waf`, `workers`, `zerotrust` |

Tier 3 layers need the zone to exist at Cloudflare already. A new zone plus its records
or WAF policy in one pull request is fine, as long as one Terraform Apply run with
`layer = all` handles both.

| Message | What happened |
|---|---|
| An error on `data.cloudflare_zone.this`, often `failed to make http request` | The zone has not been applied yet. A manual Terraform Plan of a tier 3 layer fails this way. Preview `zones` only, or wait until it has applied. |
| `zone_key does not match any entry in var.zones` | A typo, or a zone you have not declared in `zones.tfvars`. The error lists the valid keys. |
| `These D1 databases are bound by a Worker but do not exist at Cloudflare yet` | The same thing for `workers`: `d1` (tier 2) has not applied the database. |

`failed to make http request` is a general wrapper. Read the line under it: it can
also be a rate limit or a malformed token.

See [One pull request is enough](Zones-Add-a-Zone#one-pull-request-is-enough).

### A file feeds more than one layer

The pipeline routes each `.tfvars` file by the top-level inputs it assigns, not by its
file name. A file that assigns inputs from two layers stops the run with
`assigns variables from more than one layer`.

- `dns.tfvars` with `dns_config` feeds the `dns` layer.
- `zone_config.tfvars` with `zone_config` feeds the `zones` layer.
- `d1.tfvars` must assign `d1_databases` and nothing else. The `d1` and `workers` layers both read it.
- `account.tfvars` feeds every layer.

An older account may still keep records under `zone_config` in `dns.tfvars`. That file
then feeds `zones`, not `dns`. See [Layer: DNS](Layer-DNS#which-layer-reads-dnstfvars).

Each input must also be set in one file only. Two files that both assign it stop the
run:

```
ERROR: zone_config is assigned in both .../dns.tfvars and .../zone_config.tfvars, both passed to zones.
       Terraform keeps only the last one. Assign each variable in one file.
```

Terraform would use one file's value and drop the other without a word. Move
everything for that input into one file. A layer's `defaults.auto.tfvars` does not
count: overriding a platform default from an account file is intended.

CI's `config guards` job runs this check for every account and layer on each pull
request.

### The plan wants to destroy something

The plan job raises a `Destroy planned` warning. Stop and work out why before approving.

Whether a rename destroys depends on the layer:

| Layer | What identifies a resource | Renaming the map key |
|---|---|---|
| `zones` | The map key | Destroys and recreates the zone, and every DNS record in it |
| `dns` | `TYPE/name/content` of each record | Not a key. Changing `name`, `type` or `content` destroys and recreates the record |
| `zerotrust`, `gateway`, `tunnels`, `device_posture`, `wan` | The `name` | Changes nothing at Cloudflare. Changing `name` destroys and recreates |
| `turnstile` | The map key | Recreates the widget with a new sitekey |

For any other layer, check its layer page before renaming. If you meant to rename
rather than replace, that is a state move, not a configuration edit. Ask a platform admin.

A destroy of `cloudflare_zone_setting` is safe. It drops the setting from state and
leaves the value as it is at Cloudflare.

### Nothing ran after the merge

Plan and apply are both manual workflows. Merging starts neither.

1. Open the Actions tab and run **Terraform Apply** from `main`.
2. Set `account` and `layer`, or leave them as `all`. Narrow them where you can.
3. Approve each tier when it asks.

See [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually).

### The apply is stuck waiting

That is the approval gate. Each pair waits in its `<account>-<layer>-apply` environment.
Open the run and approve it. If you are not a listed reviewer, ask one.

### The apply ran but nothing works

- **A new zone:** check it is `active`, not `pending`, in the dashboard. If it is pending, the registrar is not delegating to Cloudflare yet. See [Delegate at your registrar](Zones-Add-a-Zone#then-delegate-at-your-registrar).
- **An Access application:** check the DNS record for its hostname exists and is **proxied**. An unproxied record bypasses Cloudflare, so Access never sees the request.
- **A new account member:** the `member_statuses` output says `pending` until they accept the invitation email.
- **A Cloudflare WAN tunnel:** a tunnel is half a tunnel until the customer device is configured. The health check tells you which half you have.

## Guardrails by layer

Each table has the messages people meet most. Messages are shortened to their first
words. The full list is on each layer's page.

Jump to:
[Account governance](#account-governance),
[AI Gateway](#ai-gateway),
[Bulk Redirects](#bulk-redirects),
[Certificates](#certificates),
[D1](#d1),
[Device posture](#device-posture),
[Devices](#devices),
[DNS](#dns),
[Gateway](#gateway),
[Lists](#lists),
[Load balancing](#load-balancing),
[Logpush](#logpush),
[Notifications](#notifications),
[Origin pulls](#origin-pulls),
[Pages](#pages),
[R2](#r2),
[Rules](#rules),
[Tunnels](#tunnels),
[Turnstile](#turnstile),
[WAF](#waf),
[WAN](#wan),
[Workers](#workers),
[Zero Trust](#zero-trust),
[Zones](#zones).

### Account governance

| Message starts with | Fix |
|---|---|
| `Unknown account role name` | Copy a role from the list the message prints. Case does not matter. |
| `Unknown permission group name` | Check the exact wording in the dashboard, or use `permission_group_ids`. |
| `member_keys does not match any entry in var.account_members` | Fix the typo, add the member, or remove the key from the group. |
| `A restricted role was requested` | Choose another role. Allowing a restricted one is a separate pull request to `defaults.auto.tfvars`. |
| `Member email outside the permitted domains` | Fix the address, or add the domain to `allowed_email_domains`. |
| `Two account_members entries share an email address` | One key per person, with every role they need on that entry. |

All guardrails: [Layer: account governance](Layer-Account-Governance#guardrails).
Task page refusals: [Give somebody dashboard access](Account-Governance-Grant-Dashboard-Access#what-the-plan-will-refuse).

### AI Gateway

| Message starts with | Fix |
|---|---|
| `Two keys declare the same gateway_id` | Give each gateway its own `gateway_id`. |
| `These gateways set authentication = false` | Turn authentication on, or set `allow_unauthenticated_gateways = true` on a pull request that says why. |
| `ai_gateways keys must be lowercase alphanumeric with underscores` | Use a key like `support_assistant`. The hyphenated name goes in `gateway_id`. |
| `Cloudflare only offers dynamic routing, BYOK and Zero Data Retention on an authenticated gateway` | Turn `authentication` on, or drop `routes`, `secrets_store_id` and `zero_data_retention`. |
| `is not a valid routing graph` | The message lists what is wrong. See [Add a dynamic route](AI-Gateway-Add-a-Dynamic-Route). |
| `Every ai_gateway_import_keys entry must be a key in ai_gateways` | Declare the gateway in `ai_gateways` first, with its existing `gateway_id`. Routes in `ai_gateway_route_import_ids` must also be declared under that gateway. |

All guardrails: [Layer: AI Gateway](Layer-AI-Gateway#guardrails).

### Bulk Redirects

| Message starts with | Fix |
|---|---|
| `A rule references a list this layer does not declare` | `list_key` must match a key in `bulk_redirect_lists`. The message lists the valid keys. |
| `These lists have no rule referencing them` | Add a rule for the list, with `enabled = false` if it is staged on purpose. |
| `These hostnames sit in no zone in var.zones` | Fix the hostname, or add its zone to `zones.tfvars`. |
| `A source_url includes a scheme` | Remove `https://` from the source. |
| `A target_url has no scheme` | Write the full URL, starting `https://`. |

All guardrails: [Layer: Bulk Redirects](Layer-Bulk-Redirects#guardrails).

### Certificates

| Message starts with | Fix |
|---|---|
| `certificates has entries with no matching zone in var.zones` | A key in `certificates.tfvars` that is not in `zones.tfvars`. Fix the typo, or add the zone. |
| `These custom certificates name material that was not supplied` | Add the `certificate_key` to `TF_VAR_CUSTOM_CERTIFICATES` in `<account>-plan`, or fix the spelling. |
| `These zones list more custom certificates than their plan allows` | Free and Pro allow none. Use a certificate pack, or remove entries. |
| `universal_ssl_enabled = false on <zone>, but this zone orders no certificate pack` | Add a pack and wait for it to be `active`. Turn Universal SSL off in a later pull request. |
| `These certificate packs cover a wildcard but do not validate by TXT record` | Set `validation_method = "txt"`. |

All guardrails: [Layer: certificates](Layer-Certificates#guardrails).

### D1

| Message starts with | Fix |
|---|---|
| `d1_databases keys must be lowercase alphanumeric with underscores` | Use a key like `orders`. Hyphens go in `name`. |
| `Two d1_databases entries share a name` | Names are unique in an account. Rename one entry's `name`. |
| `These D1 databases are restricted to a jurisdiction and have read replication on` | Set `read_replication_mode = "disabled"`. |
| `These databases already exist under a different jurisdiction` | Set `jurisdiction` in `d1.tfvars` to what exists, or use a different `name`. |
| `assigns variables from more than one layer` (naming `d1.tfvars`) | `d1.tfvars` sets something besides `d1_databases`. Move it to its own file. |

All guardrails: [Layer: D1](Layer-D1#guardrails).

### Device posture

| Message starts with | Fix |
|---|---|
| `integration_key does not match any entry in var.device_posture_integrations` | Use a key from `device_posture_integrations`, or `integration_id` for one managed elsewhere. |
| `These integrations have no credential in var.device_posture_integration_secrets` | Ask a repository admin to add it to `TF_VAR_DEVICE_POSTURE_INTEGRATION_SECRETS` in `<account>-plan`. |
| `These firewall checks set input.enabled = false` | Set `enabled = true`. `false` passes only devices whose firewall is off. |
| `These rules expire their result before it is refreshed twice` | Make `expiration` at least twice the schedule or interval, or leave it unset. |
| `Each os_version rule needs input.operating_system, input.operator and input.version` | Use a full version, `"14.4.0"`, not `"14.4"`. |

All guardrails: [Layer: device posture](Layer-Device-Posture#guardrails).

### Devices

| Message starts with | Fix |
|---|---|
| `These split tunnel exclusions take a broad slice of the internet out of the client` | Exclude the specific ranges or hosts, or use include mode. |
| `These profiles use a client mode outside allowed_device_service_modes` | Use `service_mode = { mode = "warp" }`, or widen the list on its own pull request. |
| `... names no match selector and would apply to every device` | Add a `match` or `match_expression`. Use `device_default_profile` for every device. |
| `split_tunnel is in include mode with no entries` | Add the destinations that should go through Cloudflare, or use exclude mode. |
| `Two custom profiles share a precedence` | Give each profile its own number. |
| `Every device_custom_profile_import_ids key must match an entry in device_custom_profiles` | Declare the profile in `device_custom_profiles` first, then map its key to the existing policy ID. |

All guardrails: [Layer: devices](Layer-Devices#guardrails).

### DNS

| Message starts with | Fix |
|---|---|
| `dns_config has entries with no matching zone in var.zones` | A key in `dns.tfvars` that is not in `zones.tfvars`. Fix the typo, or [add the zone](Zones-Add-a-Zone) first. |
| `records with proxied = true must use ttl = 1` | Remove `ttl`, or set `proxied = false`. |
| `Only A, AAAA and CNAME records can be proxied` | Set `proxied = false` on that record. |
| `records contains duplicate type/name/content combinations` | Two entries resolve to the same record. Names are qualified, so `www` and `www.example.com` collide. |
| `assigns variables from more than one layer` | Split the file: `dns_config` in `dns.tfvars`, `zone_config` in `zone_config.tfvars`. |
| An error on `data.cloudflare_zone.this` | The zone is not in this account yet. See [A tier 3 layer cannot find the zone](#a-tier-3-layer-cannot-find-the-zone). |

In an account that still keeps records under `zone_config`, the same checks come from
the `zones` layer and say `dns_records` instead of `records`.

All guardrails: [Layer: DNS](Layer-DNS#guardrails).
Task page: [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record).

### Gateway

| Message starts with | Fix |
|---|---|
| `A Gateway category name matches nothing` | Correct the spelling. The error lists every valid name. |
| `A policy names a list key that gateway_lists does not define` | Add the list, or fix the key. |
| `These policies claim a precedence reserved for the platform baseline` | Use 100 or higher. |
| `Two policies share a precedence` | Every policy in the account, of every type, needs its own number. Give each type its own band, for example dns 1000s, network 2000s, http 3000s. |
| `These policies name no selector at all` | Add a `match` or `identity`, or set `match_all_traffic = true` for a deliberate catch-all. |
| `These HTTP policies are defined while TLS decryption is` | This covers selected baseline HTTP policies too, such as `block_security_threats_http`. Turn on inspection (see [Turn on TLS inspection](Gateway-Turn-On-TLS-Inspection)), or drop the HTTP rules until it is on. |
| `A restricted Gateway action was requested` | With `restricted_actions = ["off"]`, the baseline bypass policies are refused too. Drop them from `gateway_baseline_policies`, or change the restriction on its own pull request. |
| `Each gateway_policy_import_ids value must be the existing Gateway rule's UUID` | Copy the rule `id` from the API query in `layers/gateway/imports.tf`. Key the map by the policy `name`, not its `gateway_policies` key. |

All guardrails: [Layer: Gateway](Layer-Gateway#guardrails).

### Lists

| Message starts with | Fix |
|---|---|
| `account_lists keys must be lowercase alphanumeric with underscores` | Rename the map key. No hyphens or capitals. |
| `Two account_lists entries share a name` | List names are unique per account. Give one a different `name`. |
| `name must be 1-50 characters of lowercase letters, numbers and underscores only` | Hyphens and capitals are the usual cause. Use underscores. |
| `These lists supply items but leave manage_items false` | Set `manage_items = true`, or remove the rows and load them through the Lists API. |
| `Two rows are the same entry` | Remove the duplicate. |

All guardrails: [Lists layer](Layer-Lists#guardrails).

### Load balancing

| Message starts with | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | A typo, or a zone not in `zones.tfvars`. The error lists the valid keys. |
| `A load balancer hostname is not inside the zone it references` | Put `lb_hostname` on the zone apex or under `.<zone domain>`, or point `zone_key` at the right zone. `app.notexample.com` does not count as inside `example.com`. |
| `pool_minimum_origins ... cannot exceed the number of origins` | Add origins or lower the minimum. Otherwise the pool can never be healthy. |
| `health_check_timeout ... must be shorter than health_check_interval` | Lower `timeout` or raise `interval`. Otherwise probes overlap. |
| `Each origin weight must be between 0.0 and 1.0.` | Use a fraction, such as `0.5`, not a percentage. |

All guardrails: [Layer: load balancing](Layer-Load-Balancing#guardrails).

### Logpush

| Message starts with | Fix |
|---|---|
| `These jobs commit a credential in destination_conf` | Move the whole URI to `TF_VAR_LOGPUSH_DESTINATION_SECRETS` and rotate the credential. It is in git history now. |
| `These jobs have no destination` | Give `destination_conf`, or set the secret entry under the job's key. |
| `These jobs push a zone dataset but name no zone_key` | Add the `zone_key`. |
| `These zone-scoped jobs target a zone below logpush_min_zone_tier` | Set the zone's real `zone_tier` in `zones.tfvars`, or drop the job. |
| `This account pushes no enabled account-scoped job for these required datasets` | Add an enabled account-scoped job for each dataset named. |

All guardrails: [Layer: Logpush](Layer-Logpush#guardrails).

### Notifications

| Message starts with | Fix |
|---|---|
| `These webhooks commit a credential-shaped URL in notifications.tfvars` | Move `url` to the secret and revoke the URL at the chat service. There is no override. |
| `These webhooks have no URL` | Add `url` in the file, or add it to the secret under the same key. |
| `These policies email an address outside allowed_email_domains` | Fix the address, or add its domain to `allowed_email_domains`. |
| `This account has no enabled policy for these required alert types` | Add an enabled policy for each listed type. |
| `These policies have no destination` | Give each policy at least one of `email_recipients`, `webhook_keys`, `webhook_ids` or `pagerduty_ids`. |
| `Every notification_policy_import_ids key must match an entry in notification_policies` | Declare the policy first. `notification_webhook_import_ids` works the same way against `notification_webhooks`. |

All guardrails: [Layer: notifications](Layer-Notifications#guardrails).

### Origin pulls

| Message starts with | Fix |
|---|---|
| `origin_pulls has entries with no matching zone in var.zones` | Use a key from `zones.tfvars`, or add the zone there first. |
| `These entries name a certificate that was not supplied` | Add the key to `TF_VAR_ORIGIN_PULL_CERTIFICATES` in `<account>-plan`, or use `certificate_id`. |
| `origin_pull_certificates holds certificates nothing refers to` | Remove the unused key from the secret, or fix a misspelt `certificate_key`. |
| `allow_shared_cloudflare_certificate is false` | Give each named zone a `certificate_key`. |
| `zone_certificate does not look like PEM` | Rebuild the secret so headers, footers and line breaks survive. |

All guardrails: [Layer: Authenticated Origin Pulls](Layer-Origin-Pulls#guardrails).

### Pages

| Message starts with | Fix |
|---|---|
| `These custom domains name no zone_key` | Add the `zone_key`. |
| `These projects publish preview deployments with access_protection = "none"` | Set `access_protection = "previews"` or `"all"`, or turn previews off. |
| `These secret_names have no value in TF_VAR_pages_project_secrets` | Add the value to `TF_VAR_PAGES_PROJECT_SECRETS` in `<account>-plan`. |
| `These secrets use a prefix that front-end frameworks inline` | Rename it without `VITE_`, `NEXT_PUBLIC_`, `PUBLIC_` and similar. There is no override. |
| `These plain env vars look like credentials` | Move it to `secret_names`. |
| `A custom domain is not inside the zone it references` | The hostname must be the zone apex or end in `.<zone domain>`. Fix it, or the `zone_key`. |
| `Every pages_project_import_keys entry must be a key in pages_projects` | Declare the project in `pages_projects` first. The same applies to `pages_domain_import_hostnames` and `pages_dns_record_import_ids`, whose hostnames must be in that project's `custom_domains`. |
| `pages_dns_record_import_ids values must be DNS record IDs` | Use the 32 character record ID from the DNS records API, not the hostname or the zone ID. |

All guardrails: [Layer: Pages](Layer-Pages#guardrails).

### R2

| Message starts with | Fix |
|---|---|
| `These buckets ask for anonymous public access on their r2.dev URL` | Use a `custom_domains` entry. The switch is `allow_public_r2_dev_domains`, on its own pull request. |
| `These CORS rules allow every origin on the internet` | List the origins that need access instead of `"*"`. |
| `These lifecycle rules delete objects with an empty prefix` | That is the whole bucket on a schedule, and R2 has no versioning. Give the rule a `prefix`. |
| `A lifecycle rule would delete objects that an object lock rule retains` | R2 accepts both, then refuses each deletion until retention ends. Narrow one of the two prefixes. |
| `A custom domain hostname is not inside the zone it references` | The hostname must be the zone apex or end in `.<zone domain>`. `files.notexample.com` does not count as inside `example.com`. |
| `Each lifecycle_rules[*] date must be a full RFC3339 timestamp` | Write `2027-01-01T00:00:00Z`, not `2027-01-01`. |

All guardrails: [Layer: R2](Layer-R2#guardrails).
Task page: [Add an R2 bucket](R2-Add-a-Bucket).

### Rules

| Message starts with | Fix |
|---|---|
| `Two rule_policies entries target the same zone_key` | Merge the two into one policy. |
| `These rule_policies entries configure no rules in any phase` | Add rules to the policy, or remove it. |
| `These cache rules set cache = true without excluding authenticated traffic` | Exclude the session cookie in the expression. See [Add a cache rule](Rules-Add-a-Cache-Rule). |
| `These configuration rules take encryption off the connection to the origin` | Use `ssl = "full"`. See [Override the SSL mode for one hostname](Rules-Override-the-SSL-Mode-for-One-Hostname). |
| `403 request is not authorized` on one rule type only, at apply | The `<account>-rules-apply` token lacks that rule type's `Edit` permission. A repository admin adds it. |
| `20217: ... exceeded maximum number of zone rulesets for phase` | The zone already has a ruleset of that type made outside Terraform. See [Rules made in the dashboard first](Layer-Rules#rules-made-in-the-dashboard-first). |

All guardrails: [Layer: rules](Layer-Rules#guardrails).

### Tunnels

| Message starts with | Fix |
|---|---|
| `A tunnel hostname is not inside the zone it references` | Fix the hostname or the `zone_key`. The hostname must be the zone apex or end in `.<zone domain>`. |
| `These tunnels are locally managed but declare ingress rules` | Remove the rules, or set `config_src = "cloudflare"`. |
| `These origin settings switch off certificate verification` | Use `ca_pool` or `origin_server_name` instead of `no_tls_verify`. |
| `These tunnel routes name a range outside private address space` | Check for a typo. A real public range needs `allow_public_tunnel_route_prefixes = true` on its own pull request. |
| `The same ingress hostname appears in more than one tunnel` | Keep the hostname in one tunnel. For redundancy, run more connectors on it. |

All guardrails: [Layer: tunnels](Layer-Tunnels#guardrails).

### Turnstile

| Message starts with | Fix |
|---|---|
| `turnstile_widgets keys must be lowercase alphanumeric with underscores` | Use a key like `primary`. Get it right before the first apply: a later rename replaces the widget. |
| `These widgets set offlabel = true` | Remove `offlabel`, or allow it in `defaults.auto.tfvars` on a pull request that says why. |
| `These widgets use invisible mode` | Use `managed` or `non-interactive`, or accept Cloudflare's privacy addendum first. |
| `These hostnames are claimed by more than one widget` | One hostname, one widget. Split the hostnames or merge the widgets. |
| `domains must be fully qualified hostnames` | No `https://`, port, path or `*.`. List `example.com`, not `*.example.com`. |
| `Every turnstile_widget_import_ids key must match an entry in turnstile_widgets` | Declare the widget in `turnstile_widgets` first. The value is its existing sitekey, which starts with `0x`. |

All guardrails: [Layer: Turnstile](Layer-Turnstile#guardrails).

### WAF

| Message starts with | Fix |
|---|---|
| `Unknown baseline rule name` | A misspelt catalogue name. The error lists every valid one. |
| `A baseline WAF rule was selected without the input it depends on` | Fill in the input it needs, for example `waf_trusted_ip_ranges` or `waf_blocked_countries`. |
| `Two waf_policies entries target the same zone_key` | Cloudflare allows one ruleset per phase per zone. Merge the two policies. |
| `Managed rulesets are configured on a zone below managed_rules_min_tier` | The platform floor is `pro`. Set the zone's real `zone_tier`, or drop the managed rulesets for that policy. |
| `A baseline custom rule is selected on a zone below the plan that exposes the field it reads` | `block_attack_score` needs `business`, `challenge_undisclosed_bots` needs `enterprise`. Set the real `zone_tier`, or drop the rule. |
| `A WAF rule reads a cf.bot_management.* field where the Bot Management add-on has not been confirmed` | Confirm the zone has the Bot Management add-on, then set `bot_management_enabled = true` on the policy (`account_waf.bot_management_enabled` for account-level rules). Otherwise drop the rule. |
| `bot_traffic is configured on a zone below bot_traffic_min_tier` | The zone's `zone_tier` is below `pro`. Set the real tier, or drop `bot_traffic`. |
| `custom_block_rules[*].action must be one of` | Use `block`, `challenge`, `managed_challenge`, `js_challenge`, `log` or `skip`. |
| `rate_limiting_rules with mitigation_action = "log" must leave mitigation_timeout unset or 0` | A log-only rate limit takes no timeout. Delete the line. |
| `bot_traffic.category_overrides sets an empty category list` | Remove the behaviour from `bot_traffic` instead. |

Zone-wide `bot_management` settings belong to the `zones` layer. Their messages are under [Zones](#zones).

All guardrails: [Layer: WAF](Layer-WAF#guardrails).
Task pages: [Add a WAF rule](WAF-Add-a-WAF-Rule),
[Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic).

### WAN

| Message starts with | Fix |
|---|---|
| `These tunnels have health checks switched off` | Remove `health_check_enabled = false`. |
| `These static routes carry the default route` | List the prefixes the sites own instead of `0.0.0.0/0` or `::/0`. |
| `These static routes name a prefix outside private address space` | Use RFC 1918, RFC 6598 or IPv6 unique-local space. Public space is Magic Transit. |
| `These prefixes are reachable over exactly one tunnel` | Add a second route for the prefix down a second tunnel. |
| `tunnel_key does not match any entry` | Fix the typo. It is the map key, not the tunnel `name`. |
| `Two tunnels are numbered from the same /31` | Give each tunnel its own /31. |

The first four each have an `allow_*` switch. See the layer page.

All guardrails: [Layer: Cloudflare WAN](Layer-WAN#guardrails).
Task page refusals: [Connect a site](WAN-Connect-a-Site#what-the-plan-will-refuse).

### Workers

| Message starts with | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | A route or custom domain names a zone not in `zones.tfvars`. |
| `These D1 databases are bound by a Worker but do not exist at Cloudflare yet` | The `d1` layer has not applied it. Apply `d1` for this account first, or run Apply with `layer = all`. |
| `These Worker source files do not exist in layers/workers/` | Check the `script_file` path and that the file is committed. |
| `These bindings carry a secret as a literal value` | Use a `secrets_store_secret` binding instead of `secret_text`. |
| `These queue consumers have no dead letter queue` | Add `dead_letter_queue_key` pointing at another queue. |
| `A route and a custom domain claim the same hostname` | The custom domain owns the host, so the route never fires. Use one or the other. |
| `A route pattern's hostname is not inside the zone it references` | The host must be the zone apex or end in `.<zone domain>`. A leading `*` is allowed: `*example.com/*` and `*.example.com/*` both pass for `example.com`. |

All guardrails: [Layer: Workers](Layer-Workers#guardrails).

### Zero Trust

| Message starts with | Fix |
|---|---|
| `Account ... has no Zero Trust team name, and none was configured` | Create the team name by hand once. See [the team name](Layer-Zero-Trust#before-the-first-apply-on-a-new-account-the-team-name). |
| `zero_trust_team_name is "..." but account ... already uses "..."` | Correct the typo. For a real rename, see [Renaming the team is refused](Layer-Zero-Trust#renaming-the-team-is-refused). |
| `A restricted policy decision was requested` | Do not use `bypass`. Allowing it is a platform change on its own pull request. |
| `An Access rule admits an email address or domain outside the permitted domains` | Use an address in `allowed_email_domains`. Only `include` is checked. |
| `These identity providers authenticate against an OAuth application but have no entry` | Add the secret to `TF_VAR_IDENTITY_PROVIDER_SECRETS` in `<account>-plan`. |
| `Every policy attached to these applications refuses the request` | Attach a policy whose decision is `allow`, `bypass` or `non_identity`. |

All guardrails: [Layer: zerotrust](Layer-Zero-Trust#guardrails).
Task page refusals: [Put an application behind Access](Zero-Trust-Protect-an-Application-with-Access#what-the-plan-will-refuse).

### Zones

| Message starts with | Fix |
|---|---|
| `zones keys must be lowercase alphanumeric with underscores` | Rename the key before the first apply. After that, a rename destroys the zone. |
| `Each zones entry must have a distinct domain_name` | One zone per domain per account. Remove the duplicate. |
| `zones[*].zone_tier must be one of:` | Use a plan ID from the list. See [Set a zone's tier](Zones-Set-a-Zone-Tier). |
| `zone_config has entries with no matching zone in var.zones` | A key in `zone_config` that is not in `zones.tfvars`. Fix the typo, or add the zone. |
| `bot_management sets fields the zone's tier does not support` | Set the zone's real `zone_tier`, or drop the fields the message names. |
| `bot_management sets fight_mode = true alongside` | Bot Fight Mode and Super Bot Fight Mode are one control. Set one, not both. |
| `BILLING: this run manages the Cloudflare rate plan for N zone(s)` | A warning, not an error. The apply will change rate plans. See [Managing subscriptions changes billing](Zones-Set-a-Zone-Tier#managing-subscriptions-changes-billing). |

All guardrails: [Layer: Zones](Layer-Zones#guardrails).
Task page: [Add a zone](Zones-Add-a-Zone).

## Related

- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
- [Platform administration](Platform-Administration)
