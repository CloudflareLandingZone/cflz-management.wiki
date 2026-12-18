# Layer: DNS

| | |
|---|---|
| **Product** | Cloudflare DNS records |
| **File you edit** | `deployment/accounts/<account>/dns.tfvars`, top-level input `dns_config` |
| **Layer folder** | `deployment/layers/dns/` |
| **Tier/order** | Tier 3 of 3. Planned only after tier 2 (`zones`) has applied |
| **Depends on** | The `zones` layer: the zone must already exist at Cloudflare. Reads `zones.tfvars` and `account.tfvars` |
| **Module(s)** | [`terraform-cloudflare-lz-dns-records`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-dns-records), pinned to `1.0.0` |
| **Apply environment** | `<account>-dns-apply`, token scope `DNS:Edit` and `Zone:Read` |
| **State** | `<account>/dns.tfstate`, its own state, separate from `zones` |

This layer holds DNS records and nothing else. A record change refreshes records only.

It never creates or destroys a zone. It looks each zone up by name through the
Cloudflare API, so it does not read the `zones` layer's state.

## What this layer manages

- DNS records in zones that already exist, one list per zone key.
- Every record type the module accepts: A, AAAA, CNAME, MX, NS, TXT, CAA, SRV, PTR,
  HTTPS, SVCB, TLSA, URI, LOC, CERT, DNSKEY, DS, NAPTR, SMIMEA, SSHFP and OPENPGPKEY.
- Proxy status, TTL, priority, comment and tags on each record.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The zone itself, its tier, TLS posture, settings and DNSSEC | `zones` layer, `zones.tfvars` and `zone_config.tfvars`. See [Add a zone](Zones-Add-a-Zone). |
| Bot management (`bot_management`) | `zones` layer, inside `zone_config`. See [Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic). |
| CNAMEs for tunnel public hostnames | `tunnels` layer |
| CNAMEs for Pages custom domains | `pages` layer |
| Records behind R2 and Worker custom domains | Cloudflare writes these itself. See [Add an R2 bucket](R2-Add-a-Bucket#serving-a-bucket-publicly). |
| Records made in the dashboard | Nothing. The module only manages records you declare, and leaves the rest alone. |

Do not declare a record another layer or Cloudflare already writes. The apply then
tries to create a record that exists.

## Which layer reads `dns.tfvars`

The pipeline routes a file by the top-level input it assigns, not by its file name.
`.github/scripts/tf-varfiles.sh` does this.

| `dns.tfvars` assigns | Read by | Notes |
|---|---|---|
| `dns_config` | `dns` layer | The current layout. Both example accounts, `account_a` and `account_b`, use it. |
| `zone_config` | `zones` layer | The older layout, from before DNS had its own layer. No example account uses it now, but the `zones` layer still reads it. Its `dns_records` are created by the `zones` layer, in the `zones` state. |

Zone settings and `bot_management` now go in `zone_config.tfvars`, which the
`zones` layer reads.

One file cannot assign both `dns_config` and `zone_config`. The pipeline stops with
`assigns variables from more than one layer`.

Two files cannot assign the same input either. An older `dns.tfvars` that assigns
`zone_config` next to a `zone_config.tfvars` fails with `zone_config is assigned in both`.
Settings for those zones stay in `dns.tfvars` until the records have moved.

### Older account files

If an account's `dns.tfvars` still assigns `zone_config`, keep adding records there
for now. Each zone's records belong in exactly one layer.

Do not cut and paste them into `dns_config`. The `zones` layer would plan to destroy
them, and the `dns` layer has no import block to adopt them. Moving them is a state
handover: ask a platform admin. The `state-forget.yml` workflow exists for this.

The example `account_b` now uses `dns_config` plus its own `zone_config.tfvars`.
Do not copy that change onto an account whose records are already applied.

## Inputs at a glance

You set one input, `dns_config`. The other two come from shared files.

| Input | From | What it is for |
|---|---|---|
| `dns_config` | `dns.tfvars` | Zone key to `{ dns_records = [...] }`. Defaults to `{}`. |
| `zones` | `zones.tfvars` | Zone key to domain name. This layer reads `domain_name` only. |
| `cloudflare_account_id` | `account.tfvars` | Limits the zone lookup to this account. |

Each record in `dns_records`:

| Attribute | Required | What it is for |
|---|---|---|
| `name` | Yes | `@` for the apex, a relative label like `www`, or a full name. All three are qualified to the full name. |
| `type` | Yes | Record type. Case does not matter. |
| `content` | Yes | The target. For CNAME, MX, NS and PTR, `@` means the apex and the value is sent lower case. |
| `ttl` | No | `1` (automatic, the default) or 30 to 86400 seconds. Must be `1` when proxied. |
| `proxied` | No | Route through Cloudflare. Defaults to `false`. A, AAAA and CNAME only. |
| `priority` | MX, SRV, URI | 0 to 65535. |
| `comment` | No | Free text stored on the record. |
| `tags` | No | A set of strings. |

The full reference is in `deployment/layers/dns/variables.tf` and the module's
`variables.tf`.

## How a record is identified

Each record is keyed on `TYPE/full name/content as written`, for example
`CNAME/docs.example.com/example.com`.

- Reordering the list changes nothing.
- Changing `ttl`, `proxied`, `priority`, `comment` or `tags` is an in-place update.
- Changing `name`, `type` or `content` is a destroy and a create.
- Rewriting `content` in another case, or `@` as the domain, also re-keys the record.
  Leave existing spellings alone.

## Guardrails

| Message | Fix |
|---|---|
| `dns_config has entries with no matching zone in var.zones` | A key in `dns.tfvars` that is not in `zones.tfvars`. Fix the typo, or [add the zone](Zones-Add-a-Zone) first. |
| `records with proxied = true must use ttl = 1 (automatic)` | Remove `ttl`, or set `proxied = false`. |
| `Only A, AAAA and CNAME records can be proxied` | Set `proxied = false` on that record. |
| `records of type MX, SRV or URI must set` ... `priority` | Add `priority`. |
| `Each records entry must set a non-empty` ... | Fill in `name` (`@` for the apex) and `content`. |
| `Each records[*].type must be a valid Cloudflare DNS record type` | Check the spelling against the list above. |
| `records[*].ttl must be 1 (automatic) or between 30 and 86400 seconds` | Use `1`, or a value in range. |
| `records[*].priority must be between 0 and 65535` | Use a value in range. |
| `records contains duplicate type/name/content combinations` | Two entries resolve to the same record. `www` and `www.example.com` collide. Delete one. |
| `domain_name must be a valid apex domain (e.g. example.com), lowercase` | Fix the zone's `domain_name` in `zones.tfvars`. |
| `domain_name must use the Unicode form of an IDN` | Write the domain in Unicode in `zones.tfvars`, not `xn--` punycode. |
| `assigns variables from more than one layer` | A file assigns inputs for two layers. Split it: `dns_config` in `dns.tfvars`, `zone_config` in `zone_config.tfvars`. |
| `zone_config is assigned in both` ... `Terraform keeps only the last one. Assign each variable in one file.` | Two account files assign `zone_config`, usually an older `dns.tfvars` and a new `zone_config.tfvars`. On an older account, move the settings into `dns.tfvars` and delete `zone_config.tfvars`. CI's `config guards` job reports it too. |
| A plan error on `data.cloudflare_zone.this` | The zone was not found in this account. Check the `zones` layer has applied it, and that `domain_name` is right. |

## Outputs

Printed at the end of the apply job log.

| Output | What it shows |
|---|---|
| `record_counts` | Zone key to number of managed records. The quickest check your file reached the layer. |
| `dns_record_ids` | Zone key to record key to Cloudflare record ID. |
| `zone_ids` | Zone key to resolved zone ID. |

## Plan before you merge

CI does not plan this layer on a pull request. It reads the Cloudflare API, so it
cannot run offline.

To see the plan early, run `Terraform Plan` by hand on your branch, with `layer` set
to `dns`. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).

## Related

- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Set up email records](DNS-Set-Up-Email-Records)
- [Delegate a subdomain](DNS-Delegate-a-Subdomain)
- [Add a zone](Zones-Add-a-Zone)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
