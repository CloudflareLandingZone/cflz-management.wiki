# Task: add an R2 bucket

| | |
|---|---|
| **Product** | Cloudflare R2 |
| **File you edit** | `deployment/accounts/<account>/r2.tfvars` |
| **Layer** | `r2` (tier 2) |
| **Prerequisite** | For a custom domain, the zone already exists |

Edit `deployment/accounts/<account>/r2.tfvars`. The key is the Terraform address,
`name` is the bucket in Cloudflare, and both are permanent - changing either
destroys and recreates the bucket, which takes every object with it. R2 has no
versioning, so nothing comes back.

```hcl
r2_buckets = {
  app_uploads = {
    name = "account-a-app-uploads"

    lifecycle_rules = [
      { id = "expire-raw", prefix = "raw/", delete_objects_after_days = 30 },
    ]
  }
}
```

That is the whole thing for a private bucket read server-side. Leave
`lifecycle_rules` out entirely and the bucket inherits the platform baseline,
which aborts incomplete multipart uploads after seven days - worth having,
because those parts bill like stored objects and never show up in a listing.

Ages are in whole days. The two `*_on_date` fields are the exception and want a
full timestamp, `2027-01-01T00:00:00Z`, because R2 rejects a bare date.

## Serving a bucket publicly

Put it on a hostname in a zone you own:

```hcl
public_assets = {
  name = "account-a-public-assets"

  custom_domains = [
    { zone_key = "primary", hostname = "assets.example.com" },
  ]

  cors_rules = [
    {
      allowed_origins = ["https://app.example.com"]
      allowed_methods = ["GET", "HEAD"]
    },
  ]
}
```

The hostname must sit inside that zone's domain, and the zone has to exist
already - see
[the two-pull-request note](Zones-Add-a-Zone#use-two-pull-requests-if-the-zone-also-needs-waf-a-load-balancer-or-an-r2-custom-domain).

**Do not also add the hostname to `dns.tfvars`.** Cloudflare creates the DNS
record for you when the custom domain is attached, and that record is owned by
R2 rather than by you. The `zones` layer will not delete it - it only manages
records it created itself - but if you declare the same hostname there as well,
its apply tries to create a record that already exists and fails. One hostname,
one place: `r2.tfvars`.

Everything in a bucket served this way is public. R2 has no per-object
permissions, so anyone who knows or guesses a key can read it. Put a Worker or
Cloudflare Access in front of anything that is not genuinely meant for the world.

The plan will refuse `public_r2_dev_domain = true`, which is the `pub-<hash>.r2.dev`
URL. It serves the same content with no cache, no branding and no zone controls,
and Cloudflare means it for development. A custom domain is the answer for
anything real. It will also refuse `allowed_origins = ["*"]` - list the origins
that need access.

## Retention

`lock_rules` stops objects being deleted or overwritten until retention expires.
Nobody can override it: not the application, not an operator with full R2
credentials, and not this pipeline.

```hcl
lock_rules = [
  { id = "retain-audit-logs", prefix = "audit/", retain_for_days = 365 },
]
```

Add one only where somebody has asked for it in writing. `retain_indefinitely`
means those objects, and the bucket holding them, can never be removed.

Keep lock prefixes clear of any lifecycle rule that deletes. R2 accepts the
combination and then refuses each deletion silently, so the storage is paid for
indefinitely; the plan fails rather than letting that happen.

## What is not here

R2 access keys, and objects. A key is a credential and credentials never enter
Terraform state. Uploading objects is the application's job - if you genuinely
need Terraform to place a file in a bucket, that is the AWS provider's
`aws_s3_object` against the R2 S3 endpoint, and it needs a credential this
repository deliberately does not hold.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These buckets ask for anonymous public access on their r2.dev URL` | Use a `custom_domains` entry, or unlock `allow_public_r2_dev_domains` on its own pull request. |
| `These CORS rules allow every origin on the internet` | `allowed_origins = ["*"]`. List the origins that actually need access. |
| `These lifecycle rules delete objects with an empty prefix` | That is the whole bucket on a schedule, and R2 has no versioning. Scope it with a `prefix`. |
| `A lifecycle rule would delete objects that an object lock rule retains` | R2 accepts both and then refuses the deletion silently. Narrow one of the two prefixes. |
| `A custom domain hostname is not inside the zone it references` | The hostname must sit under that zone's domain. |
| `Each lifecycle_rules[*] date must be a full RFC3339 timestamp` | `2027-01-01` is rejected by R2; write `2027-01-01T00:00:00Z`. |

## Related

- [Add a zone](Zones-Add-a-Zone)
- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record)
- [Troubleshooting](Troubleshooting)
