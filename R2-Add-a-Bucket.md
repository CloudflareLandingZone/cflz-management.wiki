# Task: add an R2 bucket

| | |
|---|---|
| **Product** | Cloudflare R2 |
| **File you edit** | `deployment/accounts/<account>/r2.tfvars` |
| **Layer** | `r2` (tier 3, after `zones`) |
| **Prerequisite** | For a custom domain, the zone already exists in Cloudflare |

Add an entry to `r2_buckets` in `deployment/accounts/<account>/r2.tfvars`, then open
a pull request.

```hcl
r2_buckets = {
  app_uploads = {
    name = "account-a-app-uploads"
  }
}
```

That is a complete private bucket, read server-side over the S3 API. It gets the
platform baseline lifecycle rule, which aborts incomplete multipart uploads after
seven days.

## Steps

1. Pick the key and the `name`. Both are permanent.
   - The key (`app_uploads`) is lowercase letters, digits and underscores.
   - The `name` is 3 to 63 lowercase letters, digits and hyphens.
   - Changing either later destroys the bucket and every object in it. R2 has no versioning.
2. Add the entry to `r2.tfvars`. Add placement or a public hostname only if you need them (see below).
3. Open a pull request. For a live preview, run `Terraform Plan` on your branch and read its job summary. For a plain bucket, expect four creates under `module.r2_buckets["app_uploads"]`:
   - `cloudflare_r2_bucket.this`
   - `cloudflare_r2_bucket_lifecycle.this`
   - `cloudflare_r2_bucket_lock.this` (empty unless you add `lock_rules`)
   - `cloudflare_r2_managed_domain.this` (the `r2.dev` URL, declared off)
4. A change to `terraform_data.preflight` is expected too. It holds the guardrail checks and nothing else.
5. Merge, run `Terraform Apply`, and approve it. See [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare).
6. Give the application its access key. That key is made outside this repository.

## Choose where the data lives

Set these only if you have a reason. Each falls back to the platform default.

| Field | Values | When to set it |
|---|---|---|
| `location` | `apac`, `eeur`, `enam`, `weur`, `wnam`, `oc` | You want the bucket in a region. It is a hint, used only when the bucket is first created. |
| `jurisdiction` | `default`, `eu`, `fedramp`, `us` | Residency is a regulatory requirement. Fixed at creation: moving means a new bucket. |
| `storage_class` | `Standard`, `InfrequentAccess` | Leave it on `Standard` unless objects are written once and rarely read. |

```hcl
eu_records = {
  name         = "account-a-eu-records"
  location     = "weur"
  jurisdiction = "eu"
}
```

Infrequent Access is cheaper to store, dearer to read, and has a minimum billable
storage duration. To move ageing objects across, use a lifecycle rule instead. See
[Set lifecycle and retention rules](R2-Set-Lifecycle-and-Retention-Rules).

## Serving a bucket publicly

Put it on a hostname in a zone you own:

```hcl
public_assets = {
  name = "account-a-public-assets"

  custom_domains = [
    { zone_key = "primary", hostname = "assets.example.com" },
  ]
}
```

- `zone_key` is a key from this account's `zones.tfvars`.
- The hostname must sit inside that zone's domain: the domain itself, or a name ending in `.<domain>`.
- The zone has to exist before `r2` is planned. A `Terraform Apply` run with `layer = all` handles this. See [one pull request is enough](Zones-Add-a-Zone#one-pull-request-is-enough).
- The hostname sits behind the zone's cache, WAF and TLS settings.

Optional fields on a custom domain:

| Field | What it does |
|---|---|
| `enabled` | `false` keeps the domain attached but stops it serving. A safe way to take a bucket offline. |
| `min_tls` | `1.0`, `1.1`, `1.2` or `1.3`. Defaults to `1.2`. |
| `ciphers` | A cipher allowlist. Leave it unset unless a compliance regime names ciphers. A tight list can take the domain off the air. |

### Do not add the hostname to dns.tfvars

Cloudflare creates the DNS record when the custom domain attaches, and R2 owns it.
The `dns` layer only manages records it declares, so it leaves this one alone.

If you also declare the hostname in `dns.tfvars`, the `dns` layer tries to create a
record R2 already manages. One hostname, one place: `r2.tfvars`.

### Everything in a public bucket is public

R2 has no per-object permissions. Anyone who knows or guesses a key can read it.

Put a Worker or Cloudflare Access in front of anything not meant for the world.

### Why not the r2.dev URL

The plan refuses `public_r2_dev_domain = true`. The `pub-<hash>.r2.dev` URL has no
authentication, no cache and no zone controls, and Cloudflare means it for
development.

Use a custom domain for anything real.

## Letting a browser read the bucket (CORS)

Add `cors_rules` when JavaScript on another site reads the bucket. Leave them out
for a bucket only read server-side.

```hcl
public_assets = {
  name = "account-a-public-assets"

  cors_rules = [
    {
      id              = "web-app-read"
      allowed_origins = ["https://app.example.com", "https://www.example.com"]
      allowed_methods = ["GET", "HEAD"]
      max_age_seconds = 3600
    },
  ]

  custom_domains = [
    { zone_key = "primary", hostname = "assets.example.com" },
  ]
}
```

| Field | What it does |
|---|---|
| `allowed_origins` | Sites allowed to read. At least one. `"*"` is refused. |
| `allowed_methods` | One or more of `GET`, `PUT`, `POST`, `DELETE`, `HEAD`. |
| `allowed_headers` | Request headers a caller may send, such as a custom `x-user-id`. |
| `expose_headers` | Response headers the calling JavaScript may read. |
| `max_age_seconds` | How long a browser caches the preflight. 0 to 86400. |
| `id` | Optional label. Must be unique within the bucket when set. |

CORS applies on the S3 API, the `r2.dev` URL and custom domains alike.

## Lifecycle and retention

Leave `lifecycle_rules` out and the bucket gets the platform baseline. Set your own
and the baseline is replaced, not added to.

So when you add your own rules, copy the abort rule in too:

```hcl
lifecycle_rules = [
  {
    id                                 = "abort-incomplete-multipart-uploads"
    prefix                             = ""
    abort_multipart_uploads_after_days = 7
  },
  { id = "expire-raw", prefix = "raw/", delete_objects_after_days = 30 },
]
```

Expiry, Infrequent Access moves and object lock are on
[Set lifecycle and retention rules](R2-Set-Lifecycle-and-Retention-Rules).

## What is not here

- **R2 access keys.** A key is a credential, and credentials never enter Terraform state.
- **Objects.** Uploading is the application's job. This repository holds no credential that can write objects.
- **The Terraform state bucket.** Never list it in `r2_buckets`. A layer that manages its own state bucket can propose destroying it.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These buckets ask for anonymous public access on their r2.dev URL` | Use a `custom_domains` entry, or unlock `allow_public_r2_dev_domains` on its own pull request. |
| `These CORS rules allow every origin on the internet` | Replace `"*"` with the origins that need access. |
| `A custom domain hostname is not inside the zone it references` | The hostname must be the zone's domain or end in `.<domain>`. For `example.com`, `app.example.com` passes. A different domain that only ends in the same letters fails. |
| `zone_key does not match any entry in var.zones` | Use a key from this account's `zones.tfvars`. |
| `Two r2_buckets entries share a name` | Bucket names are unique per account. Rename one. |
| `Two r2_buckets entries claim the same custom domain hostname` | A hostname can serve one bucket only. |
| `r2_buckets keys must be lowercase alphanumeric with underscores` | Rename the key, for example `app_uploads`. |
| `name must be 3-63 characters of lowercase letters, numbers and hyphens` | Fix the bucket `name`. No underscores, no capitals. |
| `Each custom_domains[*].domain must be a fully-qualified, lowercase hostname` | Write `assets.example.com`, with no `https://`, port or path. |
| `Each cors_rules[*].allowed_methods entry must be one of GET, PUT, POST, DELETE, HEAD` | Use only those methods. |

Lifecycle and lock messages are on
[Set lifecycle and retention rules](R2-Set-Lifecycle-and-Retention-Rules#what-the-plan-will-refuse).

## Related

- [Layer: R2](Layer-R2)
- [Set lifecycle and retention rules on a bucket](R2-Set-Lifecycle-and-Retention-Rules)
- [Add a zone](Zones-Add-a-Zone)
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Troubleshooting](Troubleshooting)
