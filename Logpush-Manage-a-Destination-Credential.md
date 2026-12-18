# Task: add, rotate or remove a destination credential

| | |
|---|---|
| **Product** | Cloudflare Logpush |
| **Where** | GitHub Environment `<account>-plan`, secret `TF_VAR_LOGPUSH_DESTINATION_SECRETS` |
| **Also** | `TF_VAR_LOGPUSH_OWNERSHIP_CHALLENGES`, in the same environment |
| **Layer** | `logpush` (tier 3) |
| **Who** | Someone who can set secrets on the `<account>-plan` environment |

A destination whose URI carries a credential never goes in `logpush.tfvars`. The job
leaves `destination_conf` out, and the whole URI goes in the secret under the job's key:

```json
{"audit_archive":"r2://<bucket>/audit/{DATE}?account-id=<account id>&access-key-id=<key id>&secret-access-key=<secret>"}
```

One secret per account holds every credentialed job, as one JSON object.

## Does my destination need this?

The plan treats a `destination_conf` as a credential if it has any of these:

| Pattern | Typical destination |
|---|---|
| `access-key-id=`, `secret-access-key=` | R2 |
| `sig=` | Azure SAS |
| `header_<anything>=` | Splunk HEC token, Datadog API key, HTTP endpoint auth |
| `api-key=`, `apikey=`, `token=`, `password=`, `secret=` | New Relic and others |
| A `sumo://` URI | Sumo Logic, whose path is the credential |
| `user:password@` | Any URI |

Anything else, such as `s3://` or `gs://`, stays in `destination_conf` in the file.

## How the pipeline uses it

- The plan step exports it as `TF_VAR_logpush_destination_secrets`, for the `logpush`
  layer only, and only when it is set.
- It lives in `<account>-plan`, not the apply environment. Apply runs the saved plan
  and never re-reads `TF_VAR_`.
- The plan shows every destination as `(sensitive value)`. No output returns it.
- Guardrail messages name the job key only, never the value.

## Who can see it

- **State and the saved plan.** Both hold the URI in plain text, because Terraform
  records what it sent. Treat both as credential material.
- **Anyone who can dispatch a plan.** The `<account>-plan` environment has no reviewer
  gate.

So scope each credential to the one bucket or index it writes to. An R2 token on the
log bucket alone, a Splunk HEC token bound to one index.

## Setting the secret

GitHub will not show you the current value, and setting it replaces the whole object.
Always set the complete JSON, with every existing entry.

1. Write the full JSON object to a file.
2. Pipe it in:

   ```bash
   gh secret set TF_VAR_LOGPUSH_DESTINATION_SECRETS --repo <owner/repo> --env <account>-plan < logpush.json
   ```

3. Delete the file.

Never pass the value as a command-line argument. It ends up in shell history.

## Add a credential for a new job

1. Create the credential at the destination, scoped to one bucket or index.
2. Add the job to `logpush.tfvars` with no `destination_conf`, and open a pull request.
   Its plan fails with `These jobs have no destination`. That is expected.
3. Add the job's entry to the secret, keeping every other entry.
4. Re-run the failed plan on the pull request. It should now create the job.
5. Merge, run `Terraform Apply`, and approve it.

Do steps 2 and 3 in that order. An entry for a job that is not on the main branch yet
fails every other `logpush` plan for the account, with
`logpush_destination_secrets holds entries for keys that are not in var.logpush_jobs`.
Merge soon after step 3.

## Rotate a credential

A secret change is not a file change, so no pull request plans it.

1. Create the new credential at the destination.
2. Set the secret with the new URI under the same key, keeping every other entry.
3. Run the apply workflow by hand: your `account`, and `layer` = `logpush`. See
   [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
4. Read the plan. It should change only that job. The destination shows as
   `(sensitive value)`.
5. Approve the apply.
6. Once logs arrive with the new credential, revoke the old one.

## Remove a job that has a credential

1. Delete the job from `logpush.tfvars` and open a pull request. Its plan fails with
   the "holds entries for keys that are not in var.logpush_jobs" message. That is
   expected.
2. Remove the job's entry from the secret. If it was the last one, set `{}`.
3. Re-run the plan. It should destroy only that job.
4. Merge, run `Terraform Apply`, and approve it.
5. Revoke the credential at the destination.

Between steps 2 and 4, plans for the account on the main branch fail with
`These jobs have no destination`. Keep that window short.

Renaming a job key works the same way: move its entry to the new key. Renaming
destroys and recreates the job, and nothing is backfilled for the gap.

## A credential was committed

The plan fails with `These jobs commit a credential in destination_conf`, naming the
job but not the value.

1. Remove `destination_conf` from `logpush.tfvars`.
2. Put the whole URI in the secret under the same key.
3. Rotate the credential. It is in git history now, not just in this commit.

## Ownership challenges

S3, Google Cloud Storage and similar object stores make Cloudflare prove control
before it pushes. Cloudflare writes a challenge file into the destination, from the
dashboard or `POST .../logpush/ownership` with the `destination_conf`. The token is
that file's contents.

It goes in `TF_VAR_LOGPUSH_OWNERSHIP_CHALLENGES`, keyed by job, set the same way:

```json
{"primary_http_requests":"<contents of the challenge file>"}
```

- R2, and other destinations that carry their own credential, need none.
- Cloudflare checks it when a job is created or its destination changes. The plan
  does not check that it is there.
- **Leave the entry in place afterwards.** Removing it plans an in-place update that
  clears it.
- Remove it when you remove the job. An entry with no job fails the plan with
  `logpush_ownership_challenges holds entries for keys that are not in var.logpush_jobs`.
- It is in `logpush` state and the saved plan in plain text too.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These jobs commit a credential in destination_conf` | Move the URI to the secret and rotate the credential. |
| `These jobs have no destination` | Set the secret entry under the job's key, or give a credential-free `destination_conf`. |
| `These jobs have a destination_conf in logpush.tfvars and an entry in logpush_destination_secrets` | Keep one. Credential in the secret only, no credential in the file only. |
| `logpush_destination_secrets holds entries for keys that are not in var.logpush_jobs` | Remove the entry or fix the key. If the job is gone, revoke the credential. |
| `logpush_ownership_challenges holds entries for keys that are not in var.logpush_jobs` | Remove the entry or fix the key. |
| `These jobs push over plain http:// or with insecure-skip-verify=true` | Checked against secret destinations too. Use `https://` with a valid certificate. |
| `destination_conf must be a destination URI with a scheme` | The secret value is not a URI. Check the JSON. The value is not shown. |

## Related

- [Layer: Logpush](Layer-Logpush)
- [Send account logs to a SIEM or bucket](Logpush-Send-Account-Logs-to-a-Destination)
- [Push a zone's HTTP request logs](Logpush-Push-Zone-HTTP-Logs)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Platform administration](Platform-Administration)
- [Troubleshooting](Troubleshooting)
