# Layer: Logpush

| | |
|---|---|
| **Product** | Cloudflare Logpush |
| **File you edit** | `deployment/accounts/<account>/logpush.tfvars` |
| **Layer folder** | `deployment/layers/logpush/` |
| **Tier/order** | Tier 3 of 3. Plans after `zones` has applied |
| **Depends on** | `zones`, for zone-scoped jobs only. Also reads `account.tfvars` and `zones.tfvars` |
| **Module(s)** | [`terraform-cloudflare-lz-logpush-job`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-logpush-job), pinned to `1.0.0`, one instance per job |
| **Apply environment** | `<account>-logpush-apply` |
| **Secrets** | `TF_VAR_LOGPUSH_DESTINATION_SECRETS` and `TF_VAR_LOGPUSH_OWNERSHIP_CHALLENGES`, both in `<account>-plan` |

Logpush sends Cloudflare's logs out of Cloudflare, in batches, as they happen. Each
job pushes one dataset, from the account or from one zone, to one destination.

**Enterprise only.** On an account without Logpush, leave `logpush_jobs = {}`.

## What this layer manages

- Logpush jobs, one per entry in `logpush_jobs`.
- Account-scoped jobs: `audit_logs`, Gateway, Access, DEX and the other account datasets.
- Zone-scoped jobs: `http_requests`, `firewall_events`, `dns_logs` and the other zone datasets.
- Each job's filter, batch limits and record format.
- Each job's destination and ownership challenge token.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The zone itself and its `zone_tier` | `zones.tfvars`, the `zones` layer. See [Set a zone's tier](Zones-Set-a-Zone-Tier). |
| An R2 bucket to push into | `r2.tfvars`, the `r2` layer. See [Layer: R2](Layer-R2). |
| The R2 access key, Splunk HEC token or other destination credential | Made by hand at the destination, then stored as a secret. See [Manage a destination credential](Logpush-Manage-a-Destination-Credential). |
| A Worker's own `logpush` switch | `workers.tfvars`, the `workers` layer, see [Layer: Workers](Layer-Workers). It ships nothing unless a `workers_trace_events` job exists here. |
| The Logpush job for the AI Gateway dataset | The dashboard. The provider has no dataset value for it. See [Layer: AI Gateway](Layer-AI-Gateway). |

## Inputs at a glance

You set one input, `logpush_jobs`. It is a map of jobs keyed by a logical key.

**The key is identity.** Renaming it destroys the job and creates a new one. Nothing
is backfilled for the events in between.

| Attribute | What it is for |
|---|---|
| `dataset` | Required. The log category, such as `audit_logs` or `http_requests`. Changing it replaces the job. |
| `zone_key` | A key from `zones.tfvars`, for a zone-scoped job. Leave it out for an account-scoped one. |
| `name` | Label in the dashboard. Not unique, not identity. |
| `destination_conf` | Where the logs go, for a destination with no credential in its URI. Leave it out for one that has a credential. |
| `enabled` | Falls back to `true`. |
| `filter` | Cloudflare's filter JSON, choosing which events to push. Unset pushes every event. |
| `kind` | `""` (default), or `"edge"` for Edge Log Delivery, `http_requests` only. |
| `max_upload_bytes` | Batch size limit: 5 MB to 1 GB, or `0` for Cloudflare's default. |
| `max_upload_interval_seconds` | Batch time limit: 30 to 300 seconds, or `0` for Cloudflare's default. |
| `max_upload_records` | Batch record limit: 1,000 to 1,000,000, or `0` for Cloudflare's default. |
| `output_options` | Required. Record shape. `field_names` must list at least one field. |

The full reference is in `deployment/layers/logpush/variables.tf` and, field by
field, in the module's `variables.tf`.

### The two secrets

Neither is ever set from a file. The pipeline reads them from the `<account>-plan`
environment, for the `logpush` layer only, and only when set.

| Secret | Holds |
|---|---|
| `TF_VAR_LOGPUSH_DESTINATION_SECRETS` | The whole destination URI, credential included, keyed by job key. |
| `TF_VAR_LOGPUSH_OWNERSHIP_CHALLENGES` | The ownership challenge token, keyed by job key, for destinations Cloudflare asks to prove. |

Each job takes its destination from exactly one place: `destination_conf` in the
file, or its entry in the secret. How to add, rotate and remove them is on
[Manage a destination credential](Logpush-Manage-a-Destination-Credential).

### Which scope a dataset needs

The catalogue is `logpush_zone_datasets` and `logpush_account_datasets` in
`variables.tf`. It is a fact about Cloudflare, so it lives in the layer, not in an
account file.

| Scope | Needs `zone_key`? | Datasets |
|---|---|---|
| Zone | Yes | `dns_logs`, `http_requests`, `nel_reports`, `page_shield_events`, `spectrum_events`, `zaraz_events` |
| Account | No | `access_requests`, `audit_logs`, `audit_logs_v2`, `gateway_dns`, `gateway_http`, `gateway_network` and the rest of `logpush_account_datasets` |
| Either | Optional | `firewall_events`, `websocket_analytics` |

### Platform defaults

Set in `deployment/layers/logpush/defaults.auto.tfvars`. They apply to every account.
You do not change these in an account file.

| Setting | Default | Effect |
|---|---|---|
| `logpush_min_zone_tier` | `"enterprise"` | A zone-scoped job on a lower `zone_tier` fails the plan. |
| `default_zone_tier` | `"free"` | Tier assumed for a zone with no `zone_tier`. Must match the `zones` layer. |
| `default_logpush_job_enabled` | `true` | A declared job pushes. The provider's own default is off. |
| `default_logpush_output_type` | `"ndjson"` | Record format for a job that names none. |
| `default_logpush_timestamp_format` | `"rfc3339"` | Timestamp format for a job that names none. The API's own default is `unixnano`. |
| `default_cve_2021_44228_redaction` | `true` | Rewrites every `${` in the output to `x{`, so Log4Shell strings arrive defanged. |
| `required_logpush_account_datasets` | `[]` | Account datasets every account must push, such as `["audit_logs"]`. |
| `allow_logpush_sampling` | `false` | A `sample_rate` below 1 fails the plan. |
| `allow_insecure_logpush_destinations` | `false` | A plain `http://` destination, or `insecure-skip-verify`, fails the plan. |

## Things that catch people out

**`output_options` is sent whole every time.** Cloudflare replaces it on each update.
An option changed in the dashboard and not in the file goes back to its default.

**The plan hides every destination.** `destination_conf` is sensitive in the module
and the provider, so the plan shows `(sensitive value)`, even for a committed one.
Review a committed destination in the pull request diff.

**State holds the credentials.** A destination from the secret, and every ownership
challenge, is in `logpush` state and the saved plan in plain text. Anyone who can
read them can write into every destination they name.

**Some datasets need one more token grant.** Jobs on `access_requests`,
`gateway_dns`, `gateway_http`, `gateway_network`, `dex_application_tests` or
`dex_device_state_events` need `Zero Trust: PII Read`. The bootstrap script grants it
to the `logpush` token by default.

**The `logpush` token decides where logs go.** `Logs:Edit` can point any dataset at
any destination, or switch off a job a SOC depends on. Give the apply environment the
same reviewers as `gateway` and `zerotrust`.

## Guardrails

### Layer checks

| Message | Fix |
|---|---|
| `zone_key does not match any entry in var.zones` | Use a key that exists in the same account's `zones.tfvars`. |
| `These jobs name a dataset in neither var.logpush_zone_datasets nor var.logpush_account_datasets` | Check the spelling. If Cloudflare added the dataset and the provider accepts it, add it to the catalogue in `deployment/layers/logpush/variables.tf`. |
| `These jobs push a zone dataset but name no zone_key` | Add the `zone_key`. |
| `These jobs push an account dataset but name a zone_key` | Remove the `zone_key`. |
| `These zone-scoped jobs target a zone below logpush_min_zone_tier` | Set the zone's real `zone_tier` in `zones.tfvars`, or drop the job. |
| `These jobs commit a credential in destination_conf` | Move the whole URI to the secret and rotate the credential. It is in git history now. |
| `These jobs have no destination` | Give `destination_conf`, or set the secret entry under the job's key. |
| `These jobs have a destination_conf in logpush.tfvars and an entry in logpush_destination_secrets` | Keep one. Credential in the secret only, no credential in the file only. |
| `logpush_destination_secrets holds entries for keys that are not in var.logpush_jobs` | Remove the entry from the secret, or fix the key. Revoke the credential if the job is gone. |
| `logpush_ownership_challenges holds entries for keys that are not in var.logpush_jobs` | Remove the entry from the secret, or fix the key. |
| `These jobs push over plain http:// or with insecure-skip-verify=true` | Use `https://` with a valid certificate. The opt out is platform wide, in `defaults.auto.tfvars`. |
| `These jobs sample their output` | Remove `sample_rate`. The opt out is platform wide, in `defaults.auto.tfvars`. |
| `This account pushes no enabled account-scoped job for these required datasets` | Add an enabled account-scoped job for each dataset named. |
| `logpush_jobs keys must be lowercase alphanumeric with underscores` | Use a key like `audit_archive`. |
| `Each logpush_jobs[*].output_options.field_names must list at least one field` | List the fields. Cloudflare has no "all fields" option. |
| `cloudflare_account_id must be a 32-character hexadecimal Cloudflare account identifier` | Fix the ID in `account.tfvars`. |

Secret checks only ever name the job key. The value is never printed.

### Module checks

| Message | Fix |
|---|---|
| `destination_conf must be a destination URI with a scheme` | Start it with a scheme such as `s3://`. The value is not shown, because it may carry a credential. |
| `name, when set, must not be empty` | Remove `name` rather than leaving it blank. |
| `dataset must be a Cloudflare dataset identifier in snake_case` | Use the identifier, like `http_requests`. |
| `filter must be a JSON object with a top-level "where" key` | Wrap the condition in `{"where": ...}`. |
| `kind must be "" (standard Logpush) or "edge" (Edge Log Delivery)` | Use one of those two values. |
| `kind = "edge" is Edge Log Delivery` | Edge only works for zone-scoped `http_requests`. Remove `kind`. |
| `output_options.merge_subrequests folds subrequests into their parent request` | Only `http_requests` has subrequests. Remove it. |
| `max_upload_bytes must be a whole number` | `0`, or 5000000 to 1000000000. |
| `max_upload_interval_seconds must be a whole number` | `0`, or 30 to 300. |
| `max_upload_records must be a whole number` | `0`, or 1000 to 1000000. |
| `output_options.field_names must not contain an empty or repeated field name` | Remove the blank or duplicate field. |
| `output_options.output_type must be "ndjson" or "csv"` | Use one of those two. |
| `output_options.timestamp_format must be one of` | `unixnano`, `unix`, `rfc3339`, `rfc3339ms` or `rfc3339ns`. |
| `output_options.sample_rate must be above 0 and at most 1` | `1` pushes every event. `0` is refused. |

## Related

- [Send account logs to a SIEM or bucket](Logpush-Send-Account-Logs-to-a-Destination)
- [Push a zone's HTTP request logs](Logpush-Push-Zone-HTTP-Logs)
- [Manage a destination credential](Logpush-Manage-a-Destination-Credential)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
