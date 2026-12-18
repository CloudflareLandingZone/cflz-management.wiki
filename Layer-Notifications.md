# Layer: notifications

| | |
|---|---|
| **Product** | Cloudflare Notifications (alert policies and webhook destinations) |
| **File you edit** | `deployment/accounts/<account>/notifications.tfvars` |
| **Layer folder** | `deployment/layers/notifications/` |
| **Tier/order** | Tier 3, after `zones` |
| **Depends on** | `zones`, only for a policy that names a `zone_key` |
| **Var files the layer reads** | `account.tfvars`, `zones.tfvars`, `notifications.tfvars` |
| **Secret** | `TF_VAR_NOTIFICATION_WEBHOOK_SECRETS` in the `<account>-plan` environment, only when needed |
| **Module** | [`terraform-cloudflare-lz-notifications`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-notifications) `1.0.0` |

This layer decides which Cloudflare events are sent where. One policy is one alert
type, sent to a set of destinations.

It is account scoped, as Cloudflare's alerting is. A policy about a zone names the
zone in a filter. It is not attached to it.

## What this layer manages

- Notification policies: the alert type, filters, re-alert interval, and on or off.
- Each policy's destinations: email addresses, webhooks, PagerDuty services.
- Webhook destinations: a name, a URL, and an optional `cf-webhook-auth` secret.

## What it does not manage

- **Zones.** It only looks up a zone's ID when a policy names it in `zone_keys`.
  Zones belong to the `zones` layer. See [Add a zone](Zones-Add-a-Zone).
- **PagerDuty connections.** You connect PagerDuty in the dashboard
  (Notifications > Destinations). This layer only references a service by ID.
- **Webhooks created outside this layer.** A policy can send to one by ID in
  `webhook_ids`, but the layer does not create or change it.
- **Policies it does not know about.** A policy made in the dashboard is left
  alone, even if it duplicates one here. See
  [Before the first apply](#before-the-first-apply-adopt-what-already-exists).
- **Delivery.** Nothing here can tell whether a mailbox is read or a chat channel
  still exists.

## Inputs at a glance

In `notifications.tfvars`:

| Input | What it is for |
|---|---|
| `notification_policies` | Map of policies. Each has a `name`, an `alert_type` and at least one destination. |
| `notification_webhooks` | Map of webhook destinations. Each has a `name`, and a `url` only if the URL is not a credential. |
| `allowed_email_domains` | Optional per-account override of the platform list of allowed recipient domains. |
| `notification_webhook_import_ids`, `notification_policy_import_ids` | Optional. Existing IDs to adopt rather than create. See [Before the first apply](#before-the-first-apply-adopt-what-already-exists). |

From the pipeline, never from a file:

| Input | What it is for |
|---|---|
| `notification_webhook_secrets` | Webhook URLs that are their own credential, and `cf-webhook-auth` secrets. Arrives as `TF_VAR_NOTIFICATION_WEBHOOK_SECRETS`. |

Platform baseline in `deployment/layers/notifications/defaults.auto.tfvars`:

| Input | Default | What it does |
|---|---|---|
| `default_policy_enabled` | `true` | A policy that does not set `enabled` is on. |
| `allowed_email_domains` | `[]` | Empty allows any domain. Set it to fail the plan for a recipient outside the list. |
| `required_alert_types` | `[]` | Alert types every account must have an enabled policy for. |
| `allow_insecure_webhook_urls` | `false` | Fails the plan for a plain `http://` webhook. |

Inside a policy you can set `name`, `alert_type`, `description`, `enabled`,
`alert_interval`, `zone_keys`, `filters`, `email_recipients`, `webhook_keys`,
`webhook_ids` and `pagerduty_ids`. For what each one accepts, read the
`description` blocks in `deployment/layers/notifications/variables.tf`.

## Two things that are easy to get wrong

**Keys are state addresses.** Renaming a policy or webhook key destroys it and
creates a new one. A recreated webhook gets a new ID.

**A chat webhook URL is a password.** For Slack, Discord, Google Chat,
Feishu/Lark or Microsoft Teams, anyone with the URL can post into the channel.
Leave `url` out of the file and put it in the pipeline secret. See
[Add a webhook destination](Notifications-Add-a-Webhook-Destination).

## How webhook secrets are handled

1. The secret lives in the `<account>-plan` GitHub Environment as
   `TF_VAR_NOTIFICATION_WEBHOOK_SECRETS`. It is a JSON object keyed like
   `notification_webhooks`.
2. The pipeline passes it to Terraform only for the `notifications` layer, and
   only in the plan step. Apply runs the saved plan and never re-reads it.
3. If the secret is not set, the layer runs with no secret values. That is fine
   when every webhook's URL is in the file.
4. The layer marks the values sensitive. Plan messages name only the webhook key,
   never the URL or secret.
5. Terraform still records what it sent. Every URL and `cf-webhook-auth` secret is
   in this layer's state and in the saved plan in plain text. Treat a leak of
   either as a leak of every one of those credentials.
6. The layer's outputs carry no URL and no secret.

## Before the first apply: adopt what already exists

Check the account for policies and webhooks made in the dashboard first.
Cloudflare allows two policies with the same name and alert type, so applying over
them creates a second copy, and every alert arrives twice.

`deployment/layers/notifications/imports.tf` has the API queries that list them.
To adopt one, declare it in `notifications.tfvars` as usual, then map its key to
the existing ID in the same file:

| Input | What goes in it |
|---|---|
| `notification_webhook_import_ids` | A key from `notification_webhooks` to that webhook's existing ID. Defaults to `{}`. |
| `notification_policy_import_ids` | A key from `notification_policies` to that policy's existing ID. Defaults to `{}`. |

```hcl
notification_webhook_import_ids = {
  noc_slack = "0123456789abcdef0123456789abcdef"
}

notification_policy_import_ids = {
  cloudflare_incidents = "fedcba9876543210fedcba9876543210"
}
```

`imports.tf` builds both import IDs as `<account_id>/<id>`. The IDs go in the
account's file, never in `imports.tf`: every account runs the same layer code, so
an ID written there would be imported in every account.

- Read the first plan after adopting with care. Look for `to import`. A recipient
  added in the dashboard shows as a removal.
- An adopted webhook always shows its secret as a change, because Cloudflare never
  returns one.
- The webhook query also returns each URL. Do not paste its full response into a
  ticket or pull request.
- A policy whose `zone_keys` do not resolve is held back and reported by the plan,
  so its import is skipped until you fix the key.
- An entry is a no-op once the policy or webhook is in state. You can remove it
  after the apply that adopts it.

Losing this layer's state has the same effect as skipping this step: every policy
and webhook is created again alongside the old ones.

## Guardrails

Messages are shortened to their first words. Messages from the module say
`policies` and `webhooks`; in your file those are `notification_policies` and
`notification_webhooks`.

| Message starts with | Fix |
|---|---|
| `notification_webhooks keys must be lowercase alphanumeric with underscores` | Use `a-z`, `0-9` and `_` only in the key. |
| `notification_policies keys must be lowercase alphanumeric with underscores` | Same, for the policy key. |
| `notification_webhooks[*].url must be an http:// or https:// URL` | Fix the URL in the file. |
| `notification_policies[*].filters must not set` `zones` | Name zones with `zone_keys` instead. |
| `Each allowed_email_domains entry must be a bare domain` | Write `example.com`, with no `@`, scheme or path. |
| `zone_keys names a zone that is not in var.zones` | Use a key that exists in `zones.tfvars`. |
| `Every notification_webhook_import_ids key must match an entry in notification_webhooks` | Declare the webhook first, or fix the key. |
| `notification_webhook_import_ids values must be existing webhook IDs` | Fill in the ID from the webhooks query in `imports.tf`. |
| `Every notification_policy_import_ids key must match an entry in notification_policies` | Declare the policy first, or fix the key. |
| `notification_policy_import_ids values must be existing policy IDs` | Fill in the ID from the policies query in `imports.tf`. |
| `These webhooks commit a credential-shaped URL in notifications.tfvars` | Remove `url` from the file, put it in the secret, and revoke the URL at the chat service. It is already in git history. There is no override. |
| `These webhooks have no URL` | Add `url` in the file, or add it to the secret under the same key. |
| `These webhooks have a url in notifications.tfvars and another in notification_webhook_secrets` | Keep the URL in one place only. |
| `notification_webhook_secrets holds entries for keys that are not in var.notification_webhooks` | Fix a misspelled key, or remove the entry from the secret and revoke the URL. |
| `These webhooks dispatch over plain http://` | Use `https://`. Checked for secret URLs too. |
| `These policies email an address outside allowed_email_domains` | Fix the address, or add its domain to `allowed_email_domains`. |
| `This account has no enabled policy for these required alert types` | Add an enabled policy for each listed type. |
| `policies[*].alert_type is not an alert type provider 5.23 accepts` | Check the spelling against the list in the module's `variables.tf`. |
| `policies[*].filters has a filter name provider 5.23 does not accept` | Use a filter name from the module's list. |
| `policies[*].filters entries must list at least one value` | Give the filter a value, or leave the filter out. |
| `policies[*].alert_interval must be a duration` | Use a form such as `"30m"`, `"1h"` or `"1h30m"`. |
| `policies[*].email_recipients must be email addresses` | Fix the address. |
| `webhook_keys names a webhook that is not in var.webhooks` | Declare the webhook, fix the key, or use `webhook_ids` for one managed elsewhere. |
| `These policies have no destination` | Give the policy at least one of `email_recipients`, `webhook_keys`, `webhook_ids` or `pagerduty_ids`. |
| `Two policies share a name` / `Two webhooks share a name` | Make each `name` unique. The check ignores case. |
| `policies[*].name must not be empty` / `webhooks[*].name must not be empty` | Give it a name. |

These pass the plan but can still go wrong:

- **An alert type the account is not entitled to.** Many are plan or product
  gated. Cloudflare refuses them at apply, not at plan.
- **A Slack or Teams URL that Cloudflare saw as `generic`.** Read `type` in the
  `notification_webhooks` output after apply. A chat URL reported as `generic` is
  sent JSON the channel will not render.

## Token scope

The apply environment `<account>-notifications-apply` needs `Notifications:Edit`,
plus `Zone:Read` if any policy names a `zone_key`. That grant can point any alert
anywhere, or switch one off.

## Related

- [Add an alert policy](Notifications-Add-an-Alert-Policy)
- [Add a webhook destination](Notifications-Add-a-Webhook-Destination)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Add a zone](Zones-Add-a-Zone)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
