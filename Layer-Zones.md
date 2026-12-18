# Layer: Zones

| | |
|---|---|
| **Product** | Cloudflare zones, zone settings, TLS, DNSSEC, rate plans, zone-level bot management |
| **Files you edit** | `deployment/accounts/<account>/zones.tfvars`, `zone_config.tfvars` and the `zones` section of `tags.tfvars` |
| **Layer folder** | `deployment/layers/zones/` |
| **Tier/order** | Tier 2 of 3. Applies after `account_governance` (tier 1) and before every layer that looks a zone up (tier 3) |
| **Depends on** | Nothing. Reads `account.tfvars` for the account ID |
| **Module(s)** | [`terraform-cloudflare-lz-zone-base`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-zone-base) and [`terraform-cloudflare-lz-zone-rules`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-zone-rules), both pinned to `1.0.0` |
| **Apply environment** | `<account>-zones-apply`. Token scope `Zone:Edit`, `DNS:Edit`, `Zone Settings:Edit`, plus `Bot Management:Edit` where bot management is set |
| **State** | `<account>/zones.tfstate` |

This layer creates zones. It is the only layer that can create or destroy one.

Every other zone layer finds its zone by name through the Cloudflare API. That is why
this layer applies first.

## What this layer manages

- The zone itself: its domain, its type (`full`, `partial`, `secondary` or `internal`) and whether it is paused.
- TLS posture: SSL mode, minimum TLS version, TLS 1.3 and Always Use HTTPS.
- Any other string-valued zone setting, as `setting_id = value`.
- DNSSEC signing.
- The zone's tier, and, only if you opt in, its rate plan subscription.
- Zone-level bot management: Bot Fight Mode, Super Bot Fight Mode and the AI crawler controls.
- Cloudflare resource tags on each zone. A separate job writes them after the apply.

## What it does not manage

| Thing | Where it lives |
|---|---|
| DNS records | `dns` layer, `dns.tfvars`. See [Layer: DNS](Layer-DNS). |
| Per-category bot rules (`search`, `agent`, `training`) | `waf` layer, `bot_traffic`. See [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic). |
| Edge and origin certificates | `certificates` layer. See [Layer: Certificates](Layer-Certificates). |
| Authenticated Origin Pulls | `origin_pulls` layer. See [Layer: Origin Pulls](Layer-Origin-Pulls). |
| SSL mode for one hostname only | A Configuration Rule in the `rules` layer. See [Layer: Rules](Layer-Rules). |

### Records left in `zone_config`

`zone_config.<key>.dns_records` still exists, from before DNS had its own layer.
Records there are created by this layer, in its state.

- New records go in `dns.tfvars`, under `dns_config`.
- Keep each zone's records in exactly one layer.
- Do not move existing records across yourself. See [Layer: DNS](Layer-DNS#older-account-files).

## Which file feeds which input

The pipeline routes a file by the input it assigns, not by its name.
`.github/scripts/tf-varfiles.sh` does this.

| File | Input | Read by |
|---|---|---|
| `account.tfvars` | `cloudflare_account_id` | Every layer |
| `zones.tfvars` | `zones` | This layer and every layer that resolves a zone key |
| `zone_config.tfvars` | `zone_config` | This layer only |
| `tags.tfvars` | `resource_tags` | `zones`, `zerotrust`, `r2`, `workers` and `d1` |

An older account may assign `zone_config` in `dns.tfvars` instead. This layer reads
it all the same. Both example accounts now use a separate `zone_config.tfvars`.

Each input must come from one file. If two files passed to this layer assign
`zone_config`, the pipeline stops rather than let the last file win.

## Inputs at a glance

You set these in the account tree.

| Input | File | What it is for |
|---|---|---|
| `zones` | `zones.tfvars` | Zone key to `domain_name` and optional `zone_tier`. The key is permanent. |
| `zone_config` | `zone_config.tfvars` | Per-zone overrides. A zone with no entry gets the platform defaults. Defaults to `{}`. |
| `resource_tags` | `tags.tfvars` | Tags. This layer reads `defaults`, `allowed_values` and `zones`. |
| `cloudflare_account_id` | `account.tfvars` | The account the zones are created in. |

What a `zone_config` entry can set:

| Attribute | What it is for |
|---|---|
| `zone_type` | `full`, `partial`, `secondary` or `internal`. Defaults to `full`. |
| `paused` | `true` stops Cloudflare proxying for the whole zone. |
| `ssl_mode` | `off`, `flexible`, `full` or `strict`. |
| `min_tls_version` | `1.0`, `1.1`, `1.2` or `1.3`. |
| `tls_1_3` | `on`, `off` or `zrt` (adds 0-RTT). |
| `always_use_https` | `on` or `off`. |
| `dnssec` | `true` signs the zone. See [Turn on DNSSEC](Zones-Turn-On-DNSSEC). |
| `zone_settings` | Extra `setting_id = "value"` pairs, strings only. Any setting without its own attribute above, such as `security_level`, goes here. |
| `bot_management` | The zone's whole bot posture. Replaces the platform default, it does not merge. |
| `manage_subscription` | `true` lets Terraform change this zone's rate plan. Changes billing. |
| `dns_records` | Legacy. Use `dns.tfvars`. |

A key placed directly on the zone, outside this list, is not part of the input's
type. Terraform drops it without an error. Write `zone_settings = { security_level = "high" }`,
not `security_level = "high"`.

The full reference is in `deployment/layers/zones/variables.tf`, and the two
modules' `variables.tf`.

### Platform defaults

These live in `deployment/layers/zones/defaults.auto.tfvars`. That file is engine,
not account config: changing it changes every account.

| Default | Value | Used when |
|---|---|---|
| `default_ssl_mode` | `"strict"` | A zone sets no `ssl_mode` |
| `default_min_tls_version` | `"1.2"` | A zone sets no `min_tls_version` |
| `default_tls_1_3` | `"on"` | A zone sets no `tls_1_3` |
| `default_always_use_https` | `"on"` | A zone sets no `always_use_https` |
| `default_dnssec` | `false` | A zone sets no `dnssec` |
| `default_zone_settings` | `{ security_level = "medium" }` | Always, beneath each zone's own `zone_settings` |
| `default_zone_tier` | `"free"` | A zone in `zones.tfvars` has no `zone_tier` |
| `default_bot_management` | not set (`null`) | A zone sets no `bot_management` |
| `manage_zone_subscriptions` | `false` | A zone sets no `manage_subscription` |
| `default_subscription_frequency` | `"monthly"` | A subscription is managed |

## How a zone's settings are worked out

Later wins.

1. The `zone_base` module's own baseline. See its `locals.tf` for the list.
2. `default_zone_settings`.
3. The zone's own `zone_settings`.
4. The dedicated fields: `ssl_mode`, `min_tls_version`, `tls_1_3`, `always_use_https`.

So an `ssl` key in `zone_settings` is always overruled by `ssl_mode`.

`bot_management` works differently. A zone's block replaces `default_bot_management`
whole. If neither is set, the layer creates no bot management resource and leaves the
zone's current bot settings alone.

## Guardrails

| Message | Fix |
|---|---|
| `zones keys must be lowercase alphanumeric with underscores` | Rename the key before first apply. After that, a rename destroys the zone. |
| `zones[*].zone_tier must be one of:` ... | Use a plan ID from the list. See [Set a zone's tier](Zones-Set-a-Zone-Tier). |
| `Each zones entry must have a distinct domain_name` | One zone per domain per account. Remove the duplicate. |
| `domain_name must be a valid apex domain (e.g. example.com), lowercase, no scheme or path.` | Write the bare apex in lower case: `example.com`, not `https://www.example.com/`. |
| `domain_name must use the Unicode form of an IDN` | Replace the `xn--` form with the Unicode name. The key can stay as it is. |
| `zone_config has entries with no matching zone in var.zones` | A key in `zone_config` that is not in `zones.tfvars`. Fix the typo, or add the zone. |
| `zone_type must be one of: full, partial, secondary, internal.` | Use one of those. |
| `ssl_mode must be one of: off, flexible, full, strict.` | Use one of those. |
| `min_tls_version must be one of: 1.0, 1.1, 1.2, 1.3.` | Write it as a string, for example `"1.2"`. |
| `tls_1_3 must be one of: on, off, zrt` | Use one of those. |
| `always_use_https must be one of: on, off.` | Use `"on"` or `"off"`, not `true` or `false`. |
| `zone_settings must not contain empty setting IDs or empty values.` | Remove the empty entry. |
| `zone_settings must not contain "dnssec"` | Use `dnssec = true` on the zone instead. |
| `dnssec = true needs a zone_type of full or secondary` | Partial and internal zones cannot be signed by Cloudflare. Drop `dnssec`. |
| `bot_management sets fields the zone's tier does not support` | Set the zone's real `zone_tier`, or drop the fields the message names. |
| `bot_management sets fight_mode = true alongside` ... | Bot Fight Mode and Super Bot Fight Mode are one control. Set `fight_mode` or the `sbfm_*` fields, not both. |
| `bot_management.<field> must be one of:` ... | Use a value from the message. |
| `resource_tags in accounts/<account>/tags.tfvars:` ... | The message lists each problem: an unknown zone key, a bad tag key, a pipeline key, a value too long or not in `allowed_values`. |
| `zone_config is assigned in both` ... `Terraform keeps only the last one. Assign each variable in one file.` | Two account files assign `zone_config`, usually an older `dns.tfvars` and a new `zone_config.tfvars`. Keep one file. On an older account, that is `dns.tfvars` until its records have moved. |
| `BILLING: this run manages the Cloudflare rate plan for N zone(s)` | A warning, not an error. The apply will change rate plans. See [Set a zone's tier](Zones-Set-a-Zone-Tier#managing-subscriptions-changes-billing). |

If an account still keeps records in `zone_config`, the record checks on
[Layer: DNS](Layer-DNS#guardrails) apply here too. They are worded with
`dns_records` instead of `records`.

## Reading a destroy in the plan

The plan job raises a `Destroy planned` warning for any destroy. Read the resource
address before you approve.

| Address | What it means |
|---|---|
| `module.zones["<key>"].cloudflare_zone.this` | The zone and every DNS record in it. Stop and find out why. |
| `module.zones["<key>"].cloudflare_zone_setting.this["<setting>"]` | A setting dropped from config. Safe: it leaves state only and keeps its value at Cloudflare. |
| `module.zone_rules["<key>"].cloudflare_bot_management.this[0]` | A `bot_management` block removed. Same: the last applied values stay live. |

## Outputs

Printed at the end of the apply job log.

| Output | What it shows |
|---|---|
| `name_servers` | Zone key to the name servers to set at the registrar. |
| `zones` | Zone key to zone ID, name, status and name servers. |
| `dnssec` | Zone key to the DS record, for zones with DNSSEC on. |
| `zone_tiers` | Zone key to the tier used for gating. |
| `zone_rules` | Zone key to tier, what it unlocks, and whether the plan and bot posture are managed here. |
| `dns_record_ids` | Legacy records only, created from `zone_config`. |
| `resource_tags` | The tag manifest the tagging job reads. |

## Plan before you merge

CI plans this layer offline on any pull request that touches its files. The
guardrails above fire there, before you can merge.

The offline plan has no state, so every resource shows as a create. The real diff
appears in the apply run's plan, before the approval gate. To see it earlier, run
`Terraform Plan` by hand on your branch with `layer` set to `zones`. See
[Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).

## Related

- [Add a zone](Zones-Add-a-Zone)
- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Change zone settings or TLS](Zones-Change-Zone-Settings-and-TLS)
- [Turn on DNSSEC](Zones-Turn-On-DNSSEC)
- [Layer: DNS](Layer-DNS)
- [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic)
- [Troubleshooting](Troubleshooting)
