# Task: push a zone's HTTP request logs

| | |
|---|---|
| **Product** | Cloudflare Logpush |
| **File you edit** | `deployment/accounts/<account>/logpush.tfvars`, and maybe `zones.tfvars` |
| **Layer** | `logpush` (tier 3) |
| **Prerequisite** | The zone exists, and its `zone_tier` in `zones.tfvars` is `enterprise` |
| **Secrets** | An ownership challenge for S3 or GCS. A destination secret if the URI carries a credential |

Add a zone-scoped job to `deployment/accounts/<account>/logpush.tfvars`, then open a
pull request. A zone-scoped job names a `zone_key` from `zones.tfvars`.

```hcl
logpush_jobs = {
  primary_http_requests = {
    name             = "example-com-http-requests"
    dataset          = "http_requests"
    zone_key         = "primary"
    destination_conf = "s3://example-com-logs/http_requests/{DATE}?region=eu-west-2&sse=AES256"

    # Health checks are most of the volume and none of the interest.
    filter = <<-JSON
      {"where":{"and":[{"key":"ClientRequestPath","operator":"!eq","value":"/healthz"}]}}
    JSON

    output_options = {
      field_names = [
        "EdgeStartTimestamp", "RayID", "ClientIP", "ClientCountry",
        "ClientRequestHost", "ClientRequestMethod", "ClientRequestURI",
        "EdgeResponseStatus", "OriginResponseStatus", "SecurityAction",
      ]
    }
  }
}
```

An `s3://` destination carries no credential, so it is committed. The bucket policy
lets Cloudflare's Logpush user write to it.

## Steps

1. **Check the zone's tier.** Open `zones.tfvars`. The zone needs
   `zone_tier = "enterprise"` (or a partner Enterprise tier).
   A zone with no `zone_tier` counts as `free`, and the plan fails.
2. **Fix the tier if it is wrong.** Set the zone's real plan in `zones.tfvars`. See
   [Set a zone's tier](Zones-Set-a-Zone-Tier). This describes the plan, it does not buy it.
3. **Pick the dataset.** Zone datasets: `http_requests`, `firewall_events`, `dns_logs`,
   `nel_reports`, `page_shield_events`, `spectrum_events`, `websocket_analytics`,
   `zaraz_events`.
4. **Pick the fields.** `output_options.field_names` is required. The dataset's page in
   the Logpush docs lists them.
5. **Add the job** with `zone_key` set to the zone's key.
6. **Open a pull request.** The plan runs and looks the zone up through the Cloudflare
   API.
7. **Get the ownership challenge.** For S3 and GCS, Cloudflare writes a challenge file
   into the bucket, from the dashboard or `POST .../logpush/ownership` with the
   `destination_conf`. The file's contents are the token.
8. **Set the token** in `TF_VAR_LOGPUSH_OWNERSHIP_CHALLENGES` in the `<account>-plan`
   environment, under the job's key. See
   [Manage a destination credential](Logpush-Manage-a-Destination-Credential#ownership-challenges).
9. **Re-run the plan, read it, merge and approve the apply.**

The plan does not check for a missing challenge. Without one, Cloudflare refuses the
job at apply.

## New zone in the same change?

One pull request is fine. `logpush` is tier 3 and finds the zone through the API, so run
`Terraform Apply` with `layer = all`: the zone is applied in tier 2 before this layer is planned. See
[Add a zone](Zones-Add-a-Zone#one-pull-request-is-enough).

## Filters

`filter` is Cloudflare's filter JSON, with a top-level `where`. A heredoc keeps it
readable. Leave it out to push every event.

The module re-serialises it compactly before sending. Indentation or key order in
the file never shows up as drift.

## Options only `http_requests` has

| Option | What it does |
|---|---|
| `kind = "edge"` | Edge Log Delivery. Zone-scoped `http_requests` only. |
| `output_options.merge_subrequests = true` | Folds subrequests into their parent request. `http_requests` only. |

## Things to know

- `firewall_events` and `websocket_analytics` can be zone or account scoped. Add a
  `zone_key` for one zone's events.
- Changing `dataset` or `zone_key` replaces the job.
- The `logpush` token needs `Logs:Edit` at zone scope and `Zone:Read` to push from a
  zone.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These zone-scoped jobs target a zone below logpush_min_zone_tier` | Set the zone's real `zone_tier` in `zones.tfvars`, or drop the job. |
| `These jobs push a zone dataset but name no zone_key` | Add the `zone_key`. |
| `zone_key does not match any entry in var.zones` | Use a key from the same account's `zones.tfvars`. |
| `filter must be a JSON object with a top-level "where" key` | Wrap the condition in `{"where": ...}`. |
| `kind = "edge" is Edge Log Delivery` | Only for zone-scoped `http_requests`. Remove `kind`. |
| `output_options.merge_subrequests folds subrequests into their parent request` | Only `http_requests` has subrequests. Remove it. |
| `These jobs commit a credential in destination_conf` | Move the URI to the secret and rotate the credential. |

Only lower `logpush_min_zone_tier` if your contract really entitles a lower plan. It
lives in `deployment/layers/logpush/defaults.auto.tfvars` and applies to every
account.

## Related

- [Layer: Logpush](Layer-Logpush)
- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Manage a destination credential](Logpush-Manage-a-Destination-Credential)
- [Send account logs to a SIEM or bucket](Logpush-Send-Account-Logs-to-a-Destination)
- [Troubleshooting](Troubleshooting)
