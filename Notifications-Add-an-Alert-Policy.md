# Task: add an alert policy

| | |
|---|---|
| **Product** | Cloudflare Notifications |
| **File you edit** | `deployment/accounts/<account>/notifications.tfvars` |
| **Layer** | `notifications` (tier 3) |
| **Prerequisite** | Any zone in `zone_keys` already exists in `zones.tfvars` and at Cloudflare |

Add an entry to `notification_policies` in
`deployment/accounts/<account>/notifications.tfvars`, then open a pull request.

One policy is one alert type, sent to one set of destinations.

```hcl
notification_policies = {
  # Cloudflare's own incidents, account wide.
  cloudflare_incidents = {
    name             = "Cloudflare incidents (major and critical)"
    alert_type       = "incident_alert"
    email_recipients = ["noc@example.com"]
    filters = {
      incident_impact = ["INCIDENT_IMPACT_MAJOR", "INCIDENT_IMPACT_CRITICAL"]
    }
  }

  # Universal SSL problems on two zones, to email and a webhook.
  universal_ssl = {
    name             = "Universal SSL events"
    alert_type       = "universal_ssl_event_type"
    zone_keys        = ["primary", "test_domain"]
    email_recipients = ["noc@example.com"]
    webhook_keys     = ["ops_receiver"]
  }
}
```

## Steps

1. **Pick a key.** Lowercase letters, digits and underscores, such as
   `http_ddos_primary`. The key is the state address: renaming it later destroys
   and recreates the policy.
2. **Set `name`.** This is the dashboard label. It must be unique in the file,
   ignoring case.
3. **Set `alert_type`** as the API names it, for example `incident_alert`,
   `universal_ssl_event_type` or `dos_attack_l7`. The module checks it against
   provider 5.23's list in its `variables.tf`.
4. **Add at least one destination.** Any mix of:
   - `email_recipients`: email addresses.
   - `webhook_keys`: keys from `notification_webhooks` in the same file.
   - `webhook_ids`: IDs of webhooks managed outside this layer.
   - `pagerduty_ids`: PagerDuty service IDs. Connect PagerDuty in the dashboard
     (Notifications > Destinations) first and copy each ID from there.
5. **Narrow it to zones, if needed.** List keys from `zones.tfvars` in
   `zone_keys`. Leave it out to cover every zone.
6. **Add other filters, if needed,** in `filters` as name to list of values. Which
   filters an alert type takes depends on the type: check Cloudflare's alert type
   documentation. Never put `zones` in `filters`.
7. **Optional settings.**
   - `alert_interval`: re-alert interval for the same incident, such as `"30m"`
     or `"1h"`. Only some alert types take it.
   - `enabled = false`: keeps the policy but sends nothing. Left out, it follows
     the platform default, which is on.
   - `description`: free text.
8. **Open a pull request.** CI gives no plan for this layer, because the layer
   reads zones from Cloudflare. To see one before merging, run the plan workflow
   on your branch. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
9. **Merge, then run the apply workflow by hand** for this account and the
   `notifications` layer. Merging alone applies nothing. Read the plan: expect a
   new `cloudflare_notification_policy`. Then approve.
10. **After apply, check it fires.** A wrong mailbox or an alert type the account
    is not entitled to is not caught at plan.

## Before the first policy in an account

Check whether the account already has policies made in the dashboard. If it does,
yours will be a second copy, and every alert will arrive twice. See
[Before the first apply](Layer-Notifications#before-the-first-apply-adopt-what-already-exists).

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `These policies have no destination` | Add `email_recipients`, `webhook_keys`, `webhook_ids` or `pagerduty_ids`. |
| `policies[*].alert_type is not an alert type provider 5.23 accepts` | Check the spelling. The full list is in the module's `variables.tf`. |
| `zone_keys names a zone that is not in var.zones` | Use a key that exists in `zones.tfvars`. |
| `notification_policies[*].filters must not set` | You put `zones` in `filters`. Use `zone_keys`. |
| `policies[*].filters has a filter name provider 5.23 does not accept` | Use a filter name from the module's list. |
| `policies[*].filters entries must list at least one value` | Give the filter a value, or remove it. |
| `policies[*].alert_interval must be a duration` | Use `"30m"`, `"1h"` or `"1h30m"`. |
| `policies[*].email_recipients must be email addresses` | Fix the address. |
| `These policies email an address outside allowed_email_domains` | Fix the address, or add its domain to `allowed_email_domains`. Each subdomain needs its own entry. |
| `webhook_keys names a webhook that is not in var.webhooks` | Declare the webhook first, or fix the key. See [Add a webhook destination](Notifications-Add-a-Webhook-Destination). |
| `Two policies share a name` | Change one `name`. |
| `This account has no enabled policy for these required alert types` | The platform requires these types. Add an enabled policy for each. |

## What the plan cannot catch

- **Entitlement.** Many alert types need a plan or product the account may not
  have. Cloudflare refuses those at apply.
- **Dead destinations.** An unread mailbox or a deleted channel plans and applies
  cleanly.

## Related

- [Notifications layer overview](Layer-Notifications)
- [Add a webhook destination](Notifications-Add-a-Webhook-Destination)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
