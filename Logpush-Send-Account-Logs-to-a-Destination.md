# Task: send account logs to a SIEM or bucket

| | |
|---|---|
| **Product** | Cloudflare Logpush |
| **File you edit** | `deployment/accounts/<account>/logpush.tfvars` |
| **Layer** | `logpush` (tier 3) |
| **Prerequisite** | An Enterprise account with Logpush, and a destination that accepts writes |
| **Secrets** | Maybe. Depends on the destination, see step 3 |

Add an account-scoped job to `deployment/accounts/<account>/logpush.tfvars`, then open
a pull request. An account-scoped job has no `zone_key`.

This one sends the account audit trail to a Google Cloud Storage bucket:

```hcl
logpush_jobs = {
  audit_archive = {
    name             = "example-audit-archive"
    dataset          = "audit_logs"
    destination_conf = "gs://example-audit-logs/audit/{DATE}"

    output_options = {
      field_names = [
        "When", "ID", "ActionType", "ActionResult",
        "ActorType", "ActorID", "ActorEmail", "ActorIP", "Interface",
        "OwnerID", "ResourceType", "ResourceID",
        "OldValue", "NewValue", "Metadata",
      ]
    }
  }
}
```

`{DATE}` is expanded by Cloudflare into a daily prefix.

## Steps

1. **Pick the dataset.** It must be in `logpush_account_datasets` in
   `deployment/layers/logpush/variables.tf`. Common ones: `audit_logs`, `audit_logs_v2`,
   `access_requests`, `gateway_dns`, `gateway_http`, `gateway_network`.
2. **Pick the fields.** `output_options.field_names` is required. Cloudflare has no
   "all fields" option; each dataset's page in the Logpush docs lists its fields.
3. **Decide where the destination goes.** Does the URI carry a credential?
   - No (`s3://`, `gs://`): put it in `destination_conf`, as above.
   - Yes (`r2://`, `splunk://`, `datadog://`, Azure SAS, an HTTP endpoint with a
     `header_` parameter): leave `destination_conf` out. The whole URI goes in a secret.
     See [Manage a destination credential](Logpush-Manage-a-Destination-Credential).
4. **Add the job** under a new key. Lowercase letters, digits and underscores only.
   Choose it carefully: renaming it later destroys and recreates the job.
5. **Open a pull request.** The plan runs.
6. **Set any secret the job needs** in the `<account>-plan` environment, then re-run
   the plan. See [When a secret is involved](#when-a-secret-is-involved).
7. **Read the plan.** It should create one `module.logpush_jobs["<key>"]` job. The
   destination shows as `(sensitive value)`, so check it in the diff instead.
8. **Merge, run `Terraform Apply`, and approve it.**

The job is created with `enabled = true`, `ndjson` records, `rfc3339` timestamps and
Log4Shell redaction on, unless the job says otherwise.

## A destination with a credential

An R2 URI carries its access key, so the job has no `destination_conf`:

```hcl
logpush_jobs = {
  audit_archive = {
    name    = "example-audit-archive"
    dataset = "audit_logs"

    # Destination comes from TF_VAR_LOGPUSH_DESTINATION_SECRETS:
    #   r2://<bucket>/audit/{DATE}?account-id=<account id>&access-key-id=<key id>&secret-access-key=<secret>

    output_options = {
      field_names = ["When", "ID", "ActionType", "ActorEmail", "ActorIP", "ResourceType"]
    }
  }
}
```

Never put the URI in the file, not even in a comment. Write placeholders, as above.

## Getting to a SIEM sooner

Set `max_upload_interval_seconds = 30`, the shortest Cloudflare allows. Events
arrive sooner, in more and smaller files.

```hcl
gateway_http_siem = {
  name                        = "example-gateway-http"
  dataset                     = "gateway_http"
  max_upload_interval_seconds = 30

  output_options = {
    field_names = ["Datetime", "RequestID", "Action", "PolicyName", "Email", "URL"]
  }
}
```

`gateway_http` is one of the datasets that needs `Zero Trust: PII Read` on the
`logpush` token. So do `access_requests`, `gateway_dns`, `gateway_network`,
`dex_application_tests` and `dex_device_state_events`.

## When a secret is involved

Two kinds, both in the `<account>-plan` environment:

| Destination | Secret | When |
|---|---|---|
| Carries a credential (R2, Splunk, Datadog, Azure, HTTP with an auth header) | `TF_VAR_LOGPUSH_DESTINATION_SECRETS` | Always. The plan fails without it. |
| Object store Cloudflare asks to prove, such as S3 or GCS | `TF_VAR_LOGPUSH_OWNERSHIP_CHALLENGES` | When Cloudflare asks. The plan does not check, Cloudflare refuses the job at apply. |

Set them after the pull request exists, not before. A secret entry for a job that is
not yet on the main branch fails every other `logpush` plan for that account.

Full steps: [Manage a destination credential](Logpush-Manage-a-Destination-Credential).

## Making it mandatory

`required_logpush_account_datasets` in `deployment/layers/logpush/defaults.auto.tfvars`
makes a dataset compulsory. It applies to every account, so only set it where every
account is Enterprise.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These jobs push an account dataset but name a zone_key` | Remove the `zone_key`. |
| `These jobs name a dataset in neither var.logpush_zone_datasets nor var.logpush_account_datasets` | Check the spelling against `variables.tf`. |
| `These jobs commit a credential in destination_conf` | Move the URI to the secret and rotate the credential. |
| `These jobs have no destination` | Add `destination_conf`, or set the secret entry for this key. |
| `These jobs push over plain http:// or with insecure-skip-verify=true` | Use `https://` with a valid certificate. |
| `These jobs sample their output` | Remove `sample_rate`. |
| `Each logpush_jobs[*].output_options.field_names must list at least one field` | List the fields you need. |
| `max_upload_interval_seconds must be a whole number` | `0`, or 30 to 300. |

## Related

- [Layer: Logpush](Layer-Logpush)
- [Manage a destination credential](Logpush-Manage-a-Destination-Credential)
- [Push a zone's HTTP request logs](Logpush-Push-Zone-HTTP-Logs)
- [Add an R2 bucket](R2-Add-a-Bucket), for an R2 destination
- [Troubleshooting](Troubleshooting)
