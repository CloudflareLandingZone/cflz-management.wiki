# Task: set lifecycle and retention rules on a bucket

| | |
|---|---|
| **Product** | Cloudflare R2 |
| **File you edit** | `deployment/accounts/<account>/r2.tfvars` |
| **Layer** | `r2` (tier 3, after `zones`) |
| **Prerequisite** | The bucket is already in `r2_buckets`. See [Add an R2 bucket](R2-Add-a-Bucket) |

Add `lifecycle_rules` to expire or archive objects. Add `lock_rules` to stop objects
being deleted. Both sit on the bucket's entry in `r2.tfvars`.

```hcl
r2_buckets = {
  app_uploads = {
    name = "account-a-app-uploads"

    lifecycle_rules = [
      {
        id                                 = "abort-incomplete-multipart-uploads"
        prefix                             = ""
        abort_multipart_uploads_after_days = 7
      },
      {
        id                        = "expire-raw-uploads"
        prefix                    = "raw/"
        delete_objects_after_days = 30
      },
      {
        id                                         = "cool-thumbnails"
        prefix                                     = "thumbnails/"
        transition_to_infrequent_access_after_days = 90
      },
    ]
  }
}
```

Deletion cannot be undone. R2 has no versioning and no recycle bin.

## Steps

1. Find the bucket's entry in `r2.tfvars`.
2. Keep the abort rule. Your own `lifecycle_rules` replace the platform baseline, so copy it in as above.
3. Add one rule per job. Give each a unique `id` and a `prefix`.
4. Open a pull request. The plan shows a change to `cloudflare_r2_bucket_lifecycle.this` (or `cloudflare_r2_bucket_lock.this`) for that bucket.
5. Check nothing says `must be replaced` on `cloudflare_r2_bucket.this`. That would delete the bucket.
6. Merge, run `Terraform Apply`, and approve it.

## Lifecycle rule fields

Ages are whole days. The layer converts them to the seconds R2 wants.

| Field | What it does |
|---|---|
| `id` | Unique label. Letters, digits, `_`, `.` and `-`, up to 63 characters. |
| `prefix` | Only object keys starting with this. Empty (the default) means the whole bucket. |
| `enabled` | `false` leaves the rule in place but inert. |
| `abort_multipart_uploads_after_days` | Cleans up uploads that started and never finished. |
| `delete_objects_after_days` | Deletes objects this many days after they were written. |
| `delete_objects_on_date` | Deletes matching objects at a fixed time. |
| `transition_to_infrequent_access_after_days` | Moves objects to Infrequent Access after this many days. |
| `transition_to_infrequent_access_on_date` | The same, at a fixed time. |

Rules for writing them:

- Every rule needs at least one action. A rule with none does nothing but looks active in the dashboard.
- One delete condition per rule: days or date, not both. Same for the transition.
- Day counts are at least 1.
- Dates are full timestamps: `2027-01-01T00:00:00Z`. R2 rejects `2027-01-01`.

### Why keep the abort rule

Abandoned multipart uploads leave parts behind. They bill like stored objects and
never show in a listing.

The abort rule only removes those parts. It deletes nothing an application finished writing.

### Opting out

Set `lifecycle_rules = []` to say "this bucket has no rules on purpose".

Leaving the field out is different: that gives the bucket the baseline.

## Deleting the whole bucket on a schedule

A deleting rule with an empty `prefix` empties the whole bucket. The plan refuses it.

For a genuine scratch or cache bucket, the switch is
`allow_bucket_wide_object_expiry = true` in `deployment/layers/r2/defaults.auto.tfvars`.

- It changes the platform default for every account. Put it on its own pull request that says why.
- Otherwise, scope the rule with a prefix, as `account_b`'s `render_cache` does with `renders/`.

Aborts and Infrequent Access transitions may use an empty prefix. Only deletion is blocked.

## Retention with lock rules

While a lock rule is in force, nobody can delete or overwrite matching objects until
retention ends. That includes the application, an operator with full R2 credentials,
a lifecycle rule and this pipeline.

```hcl
log_archive = {
  name = "account-a-log-archive"

  lock_rules = [
    {
      id              = "retain-audit-logs-for-a-year"
      prefix          = "audit/"
      retain_for_days = 365
    },
  ]
}
```

Each lock rule sets exactly one of:

| Field | What it does |
|---|---|
| `retain_for_days` | Keeps each object for this many days after it is written. At least 1. |
| `retain_until_date` | Keeps every matching object until a fixed time, such as `2030-01-01T00:00:00Z`. |
| `retain_indefinitely` | Never expires. Those objects, and the bucket holding them, can never be removed. |

Lock rules also take `id`, `prefix` and `enabled`, as lifecycle rules do.

Add a lock rule only where somebody has asked for it in writing. It is easy to add and hard to live with.

## Keep lock and delete prefixes apart

A deleting lifecycle rule must not overlap a lock rule. R2 accepts the pair, then
refuses each deletion silently, so you pay to store objects nothing reports.

The plan fails if one prefix starts with the other. A lock rule with an empty prefix
overlaps every deleting rule. Disabled rules are ignored.

| Lock prefix | Delete prefix | Result |
|---|---|---|
| `audit/` | `working/` | Fine |
| `audit/` | `audit/tmp/` | Refused |
| `""` (whole bucket) | `working/` | Refused |

## Moving objects to Infrequent Access

Use a transition rule on a `Standard` bucket once objects stop being read.

If the bucket's `storage_class` is already `InfrequentAccess`, a transition does
nothing. The plan refuses it.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These lifecycle rules delete objects with an empty prefix` | Add a `prefix` to the deleting rule. For a scratch bucket, see [Deleting the whole bucket on a schedule](#deleting-the-whole-bucket-on-a-schedule). |
| `A lifecycle rule would delete objects that an object lock rule retains` | Narrow one of the two prefixes so neither starts with the other. |
| `storage_class is already InfrequentAccess` | Drop the transition, or set the bucket's `storage_class` to `Standard`. |
| `Each lifecycle_rules entry must declare at least one transition` | Add an action, or delete the rule. |
| `A lifecycle_rules entry sets both delete_objects_after_days and delete_objects_on_date` | Keep one. Split it into two rules if you need both. |
| `A lifecycle_rules entry sets both transition_to_infrequent_access_after_days and transition_to_infrequent_access_on_date` | Keep one. |
| `Every lifecycle_rules[*] day count must be at least 1` | Zero would expire objects as they are written. |
| `Each lifecycle_rules[*] date must be a full RFC3339 timestamp` | Write `2027-01-01T00:00:00Z`, not `2027-01-01`. |
| `lifecycle_rules[*].id must be unique within a bucket` | Rename one. R2 keys rules on the `id`, so a duplicate replaces the earlier rule. |
| `Each lifecycle_rules[*].id must be 1-63 characters` | Use letters, digits, `_`, `.` or `-`, starting with a letter or digit. |
| `Each lock_rules entry must set exactly one of retain_for_days, retain_until_date or retain_indefinitely` | Keep one of the three. |
| `Each lock_rules[*].retain_until_date must be a full RFC3339 timestamp` | Write `2030-01-01T00:00:00Z`. |
| `Each lock_rules[*].retain_for_days, when set, must be at least 1` | Use a day count of 1 or more. |
| `lock_rules[*].id must be unique within a bucket` | Rename one. |

## Related

- [Layer: R2](Layer-R2)
- [Add an R2 bucket](R2-Add-a-Bucket)
- [Troubleshooting](Troubleshooting)
