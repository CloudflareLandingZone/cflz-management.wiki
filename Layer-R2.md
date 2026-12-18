# Layer: R2

| | |
|---|---|
| **Product** | Cloudflare R2 object storage |
| **File you edit** | `deployment/accounts/<account>/r2.tfvars` |
| **Layer folder** | `deployment/layers/r2/` |
| **Tier/order** | Tier 3 of 3. Plans after `zones` has applied, because a custom domain looks its zone up |
| **Depends on** | `zones`, but only for buckets with `custom_domains`. The zone must already exist in Cloudflare |
| **Module(s)** | [`terraform-cloudflare-lz-r2-bucket`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-r2-bucket), pinned to `1.0.0` |
| **Apply environment** | `<account>-r2-apply`, token `terraform-r2-apply`: R2 Storage edit on the account, plus Zone Read and DNS Edit on zones for custom domains |

One entry in `r2_buckets` is one bucket. Its CORS, lifecycle, retention and public
hostnames sit on the same entry.

The layer has its own state. An apply here can never propose destroying a zone.

## What this layer manages

- R2 buckets: name, location hint, jurisdiction and default storage class.
- CORS rules, for browsers reading the bucket.
- Lifecycle rules: expire objects, move them to Infrequent Access, abort stale uploads.
- Object lock (retention) rules.
- The `pub-<hash>.r2.dev` public URL, which is declared off for every bucket.
- Custom domains: hostnames in your own zones that serve a bucket.

Each rule list is owned whole. A rule added in the dashboard is removed on the next
apply, and a rule you delete from `r2.tfvars` is deleted from Cloudflare.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The zone a custom domain sits in | `zones` layer. See [Add a zone](Zones-Add-a-Zone). |
| The DNS record behind a custom domain | Cloudflare creates it when the domain attaches. Do not add it to `dns.tfvars`. See [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record). |
| R2 access keys (S3 credentials) | Made outside this repository. A key is a credential, and credentials never enter Terraform state. |
| Objects inside a bucket | The application. |
| The Terraform state bucket | Created once, by hand. Never list it in `r2_buckets`. See [Platform administration](Platform-Administration). |
| Bucket tags | `tags.tfvars`, under `resource_tags.r2_buckets`. A pipeline job applies them after the apply. |

## Inputs at a glance

Files the layer reads: `account.tfvars`, `zones.tfvars`, `r2.tfvars` and `tags.tfvars`.

| Input | File | What it is for |
|---|---|---|
| `cloudflare_account_id` | `account.tfvars` | The account the buckets live in. |
| `zones` | `zones.tfvars` | Zone inventory. Only zones a custom domain names are looked up. |
| `r2_buckets` | `r2.tfvars` | The buckets. Keyed by a logical key. |
| `resource_tags` | `tags.tfvars` | Tags. This layer reads `defaults`, `allowed_values` and `r2_buckets`. |

Each `r2_buckets` entry takes:

| Field | What it is for |
|---|---|
| `name` | Bucket name in Cloudflare. 3 to 63 lowercase letters, digits and hyphens. Permanent. |
| `location` | Placement hint: `apac`, `eeur`, `enam`, `weur`, `wnam` or `oc`. Only used when the bucket is first created. |
| `jurisdiction` | Residency guarantee: `default`, `eu`, `fedramp` or `us`. Fixed at creation. |
| `storage_class` | Class new objects land in: `Standard` or `InfrequentAccess`. |
| `cors_rules` | Which websites may read the bucket from a browser. Default: none. |
| `lifecycle_rules` | Expiry, Infrequent Access transitions and multipart upload cleanup. Leave it out to get the platform baseline. |
| `lock_rules` | Retention. Locked objects cannot be deleted or overwritten until retention ends. |
| `public_r2_dev_domain` | Turns on the `r2.dev` URL. Blocked by default. |
| `custom_domains` | Hostnames (`zone_key`, `hostname`) that serve the bucket publicly. |

Platform defaults live in `deployment/layers/r2/defaults.auto.tfvars`. They apply to
every account in the repository.

| Default | Shipped value | What it does |
|---|---|---|
| `default_bucket_location` | `null` | Location for a bucket that names none. Null lets Cloudflare choose. |
| `default_jurisdiction` | `null` | Jurisdiction for a bucket that names none. Null means Cloudflare's `default`. |
| `default_storage_class` | `"Standard"` | Storage class for a bucket that names none. |
| `default_custom_domain_min_tls` | `"1.2"` | Minimum TLS for a custom domain that sets no `min_tls`. Cloudflare's own default is 1.0. |
| `default_lifecycle_rules` | Abort incomplete multipart uploads after 7 days | Given to any bucket that leaves `lifecycle_rules` out. |
| `allow_public_r2_dev_domains` | `false` | Guardrail switch for `public_r2_dev_domain`. |
| `allow_wildcard_cors_origins` | `false` | Guardrail switch for `allowed_origins = ["*"]`. |
| `allow_bucket_wide_object_expiry` | `false` | Guardrail switch for a deleting lifecycle rule with an empty prefix. |

For every nested attribute, read `deployment/layers/r2/variables.tf` and the
module's `variables.tf`.

## Guardrails

The plan fails with these messages. Most name the bucket and rule at fault.

| Message starts with | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | Use a key that exists in `zones.tfvars` for this account. |
| `A custom domain hostname is not inside the zone it references` | The hostname must be the zone's domain or end in `.<domain>`. For `example.com`, `app.example.com` passes. A different domain that only ends in the same letters fails. |
| `These buckets ask for anonymous public access on their r2.dev URL` | Use a `custom_domains` entry. The switch is `allow_public_r2_dev_domains`, on its own pull request that says why. |
| `These CORS rules allow every origin on the internet` | List the origins that need access instead of `"*"`. |
| `These lifecycle rules delete objects with an empty prefix` | Give the deleting rule a `prefix`. For a true scratch bucket, the switch is `allow_bucket_wide_object_expiry`. |
| `A lifecycle rule would delete objects that an object lock rule retains` | Narrow one of the two prefixes so they do not overlap. |
| `storage_class is already InfrequentAccess` | Drop the transition rule, or write new objects as `Standard`. |
| `Two r2_buckets entries share a name` | Bucket names are unique per account. Rename one. |
| `Two r2_buckets entries claim the same custom domain hostname` | A hostname serves one bucket. Remove the duplicate. |
| `r2_buckets keys must be lowercase alphanumeric with underscores` | Rename the key, for example `app_uploads`. |
| `name must be 3-63 characters of lowercase letters, numbers and hyphens` | Fix the bucket `name`. Underscores are not allowed there. |
| `Each lifecycle_rules entry must declare at least one transition` | Add an action, or delete the rule. |
| `Each lifecycle_rules[*] date must be a full RFC3339 timestamp` | Write `2027-01-01T00:00:00Z`, not `2027-01-01`. |
| `Every lifecycle_rules[*] day count must be at least 1` | Zero would expire objects as they are written. |
| `Each lock_rules entry must set exactly one of retain_for_days, retain_until_date or retain_indefinitely` | Keep one of the three. |
| `lifecycle_rules[*].id must be unique within a bucket` | Give each rule its own `id`. A duplicate would replace the earlier rule. |
| `Each cors_rules[*].allowed_methods entry must be one of GET, PUT, POST, DELETE, HEAD` | Use only those methods. |
| `resource_tags in accounts/<account>/tags.tfvars` | Fix the tag key or value named in the message. |

## Related

- [Add an R2 bucket](R2-Add-a-Bucket)
- [Set lifecycle and retention rules on a bucket](R2-Set-Lifecycle-and-Retention-Rules)
- [Add a zone](Zones-Add-a-Zone)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
