# Task: add a webhook destination

| | |
|---|---|
| **Product** | Cloudflare Notifications, webhook destinations |
| **File you edit** | `deployment/accounts/<account>/notifications.tfvars` |
| **Layer** | `notifications` (tier 3) |
| **Secret** | `TF_VAR_NOTIFICATION_WEBHOOK_SECRETS` in the `<account>-plan` environment, when the URL is a credential or you want `cf-webhook-auth` |
| **Who sets the secret** | Someone who can edit that environment's secrets |

A webhook is a destination that policies send to. Declare it once in
`notification_webhooks`, then name its key in any policy's `webhook_keys`.

First decide where the URL goes. Exactly one place, never both.

| The URL is... | Put the URL in |
|---|---|
| A generic receiver with no credential in it, such as `https://alerts.example.com/cloudflare` | `notifications.tfvars` |
| Slack, Discord, Google Chat, Feishu/Lark, Microsoft Teams or Power Automate | The secret |
| Any URL with a token, key, signature, password or `user:password@` in it | The secret |

The plan refuses a credential-shaped URL in the file. There is no override.

## Option A: generic receiver, URL in the file

```hcl
notification_webhooks = {
  ops_receiver = {
    name = "Ops alert receiver"
    url  = "https://alerts.example.com/cloudflare"
  }
}

notification_policies = {
  http_ddos_primary = {
    name         = "HTTP DDoS attack (example.com)"
    alert_type   = "dos_attack_l7"
    zone_keys    = ["primary"]
    webhook_keys = ["ops_receiver"]
  }
}
```

Generic endpoints must be publicly resolvable on port 80 or 443.

Want the receiver to reject requests that did not come from Cloudflare? Add a
`cf-webhook-auth` secret for it (step 2 below) with only `secret`, no `url`.

## Option B: chat webhook, URL in the secret

Leave `url` out of the file:

```hcl
notification_webhooks = {
  noc_slack = {
    name = "NOC Slack"
  }
}
```

The secret, keyed the same way:

```
TF_VAR_NOTIFICATION_WEBHOOK_SECRETS = {"noc_slack":{"url":"https://hooks.slack.com/services/..."},"ops_receiver":{"secret":"<random>"}}
```

## Steps

1. **Pick a key.** Lowercase letters, digits and underscores. The key is the state
   address: renaming it recreates the webhook with a new ID.
2. **Update the secret, if this webhook needs one.** In the `<account>-plan`
   GitHub Environment, set `TF_VAR_NOTIFICATION_WEBHOOK_SECRETS`. Each entry has
   `url`, `secret` or both.
   - It goes in the plan environment, not the apply one. The plan step reads it;
     apply runs the saved plan.
   - GitHub never shows a secret's current value, so you replace the whole JSON
     object each time. Include every existing webhook entry, not just the new one.
3. **Add the webhook** to `notification_webhooks` with a unique `name`. The name
   shows in the dashboard and in the body of every notification.
4. **Name it in a policy's `webhook_keys`.** See
   [Add an alert policy](Notifications-Add-an-Alert-Policy).
5. **Open a pull request and merge it.** CI gives no plan for this layer, so
   run the plan workflow on your branch first if you want one.
6. **Run the apply workflow by hand** for this account and the `notifications`
   layer, read the plan, and approve. Merging alone applies nothing. Plan
   messages name only the webhook key, never the URL or secret.
7. **After apply, read the output.** In the `<account>-notifications-apply` job,
   the `Terraform apply` step prints `notification_webhooks` under `Outputs:`.
   - `type` is what Cloudflare detected from the URL. A Slack or Teams URL showing
     `generic` is being sent JSON the channel will not render.
   - `last_success` and `last_failure` are Cloudflare's own record of delivery.

## Where the secret ends up

- The values are marked sensitive, so plan output does not print them.
- Terraform still writes them to this layer's state and to the saved plan in
  plain text.
- Cloudflare never returns a `cf-webhook-auth` secret. The environment secret is
  the only record of it, and changing it there is the only way to rotate it.
- The read-only plan token can read a webhook's URL back from Cloudflare. For a
  chat service, that URL is the credential.

Give each webhook its own channel and URL. Then a leaked one can be revoked
without silencing every other alert.

## Removing or rotating a webhook

- **Remove:** take the key out of every policy's `webhook_keys` and out of
  `notification_webhooks`. Remove its entry from the secret too, before the next
  plan, or the plan fails on an orphaned entry. Then revoke the URL at the chat
  service.
- **Rotate:** change the value in the secret, then run the apply workflow by hand
  for this account and the `notifications` layer. See
  [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).

Keep the file and the secret in step. The nightly drift check plans with the same
secret, so a mismatch fails there too.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `These webhooks commit a credential-shaped URL in notifications.tfvars` | Remove `url` from the file and put it in the secret. Revoke the URL at the chat service: it is in git history now. |
| `These webhooks have no URL` | Add `url` to the file, or add it to the secret under the same key. If the secret is set, check the key spelling. |
| `These webhooks have a url in notifications.tfvars and another in notification_webhook_secrets` | Keep it in one place. A credential URL goes in the secret only. |
| `notification_webhook_secrets holds entries for keys that are not in var.notification_webhooks` | Fix a misspelled key, or remove the leftover entry and revoke its URL. |
| `These webhooks dispatch over plain http://` | Use `https://`. This checks URLs in the secret as well. |
| `notification_webhooks[*].url must be an http:// or https:// URL` | Fix the URL. |
| `notification_webhooks keys must be lowercase alphanumeric with underscores` | Rename the key. |
| `Two webhooks share a name` | Change one `name`. The check ignores case. |
| `webhook_keys names a webhook that is not in var.webhooks` | A policy names a key you have not declared. Add it, or fix the spelling. |

## Related

- [Notifications layer overview](Layer-Notifications)
- [Add an alert policy](Notifications-Add-an-Alert-Policy)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
