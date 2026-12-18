# Task: connect an MDM or EDR

| | |
|---|---|
| **Product** | Cloudflare One device posture, service provider integrations |
| **File you edit** | `deployment/accounts/<account>/device_posture.tfvars` |
| **Layer** | `device_posture` (tier 2) |
| **Secret** | `TF_VAR_DEVICE_POSTURE_INTEGRATION_SECRETS`, in the `<account>-plan` environment. A repository admin sets it |
| **Read the plan** | This layer's state and saved plan hold the provider credential in plain text |

An integration lets Cloudflare ask your MDM or EDR what it thinks of each device. A service provider rule then reads that verdict.

## Minimal example

```hcl
device_posture_integrations = {
  intune = {
    name     = "Microsoft Intune"
    type     = "intune"
    interval = "10m"
    config = {
      client_id   = "00000000-0000-0000-0000-000000000000" # Application (client) ID
      customer_id = "11111111-1111-1111-1111-111111111111" # Directory (tenant) ID
    }
  }
}

device_posture_rules = {
  intune_compliant = {
    name            = "Intune Compliant"
    type            = "intune"
    integration_key = "intune"
    input           = { compliance_status = "compliant" }
  }
}
```

The secret goes in the environment, keyed by the same key:

```
TF_VAR_DEVICE_POSTURE_INTEGRATION_SECRETS = {"intune":{"client_secret":"<client secret>"}}
```

## Steps

1. Create a read-only credential at the provider. Give it an expiry. For Intune, the Entra app registration needs Microsoft Graph `DeviceManagementManagedDevices.Read.All` as an application permission, with admin consent.
2. Add the integration under `device_posture_integrations`. Put only the non-secret settings in `config`. See the table below.
3. Add a rule with the same `type`, and `integration_key` set to the integration's key.
4. Ask a repository admin to add the credential to `TF_VAR_DEVICE_POSTURE_INTEGRATION_SECRETS` in the `<account>-plan` environment. Do this just before you open the pull request.
5. Open the pull request and read the plan.
6. Merge and approve the `<account>-device_posture-apply` job.
7. Copy the rule's ID from the job log, and [require it in Access or Gateway](Device-Posture-Require-a-Check-in-Access-or-Gateway).

Why the timing in step 4: the plan fails for an integration with no credential, and also for a credential no integration uses. Until your pull request merges, any other `device_posture` plan for this account fails with the second message.

## What each provider needs

| `type` | `config` fields | Secret fields |
|---|---|---|
| `intune` | `client_id`, `customer_id` | `client_secret` |
| `crowdstrike_s2s` | `client_id`, `customer_id`, `api_url` | `client_secret` |
| `kolide` | none | `client_secret` |
| `sentinelone_s2s` | `api_url` | `client_secret` (the service user's API token) |
| `tanium_s2s` | `api_url` | `client_secret` |
| `workspace_one` | `client_id`, `api_url`, `auth_url` | `client_secret` |
| `uptycs` | `customer_id` | `client_key`, `client_secret` |
| `custom_s2s` | `api_url`, `access_client_id` | `access_client_secret` |

Uptycs can be connected, but no rule type reads it yet. The rule `input` fields for each provider are listed in the module's `variables.tf`, on the `rules` variable.

## Never put the credential in a file

There is no secret field in `config` on purpose. Account trees are committed, and `accounts/*/*.tfvars` is deliberately not ignored by git.

The credential still reaches state and the saved plan in plain text. Treat a leak of either as a leak of the credential, and rotate it at the provider.

To rotate: update the environment secret, then re-apply the layer.

## Things that fail at apply, not plan

Cloudflare tests the connection when the integration is created. A wrong credential, a wrong tenant ID or a missing provider permission passes the plan and fails the apply.

## Renaming or removing an integration

The `name` is the integration's identity. Changing it replaces the integration and every rule reading through it, so every rule ID changes.

To remove one:

1. Remove its rule IDs from every Access and Gateway policy. Merge and apply.
2. Remove the rules that read through it. Merge and apply.
3. Remove the integration, and have the admin remove its entry from the environment secret at the same time. Revoke the credential at the provider.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `These integrations are missing connection settings their type needs` | Add the listed `config` field |
| `These integrations have no credential in var.device_posture_integration_secrets` | Ask the admin to add it, keyed by the integration's key |
| `device_posture_integration_secrets holds credentials no integration uses` | Remove the stale entry, or fix a misspelled key, or remove a field that type does not read |
| `integration_key does not match any entry in var.device_posture_integrations` | Fix the key on the rule |
| `Service provider rules (...) need exactly one of integration_name and integration_id` | Set `integration_key` or `integration_id` on the rule, not both |
| `Each intune and workspace_one rule needs input.compliance_status` | Add `compliance_status = "compliant"` |
| `Each kolide rule needs input.auth_state` | Add, for example, `auth_state = ["Good"]` |
| `Each custom_s2s rule needs input.score and input.score_operator` | Add both |
| `Two device_posture_integrations entries share a name` | Give each integration a unique `name` |

## Related

- [Layer: device posture](Layer-Device-Posture)
- [Add a device posture check](Device-Posture-Add-a-Posture-Check)
- [Require a posture check in Access or Gateway](Device-Posture-Require-a-Check-in-Access-or-Gateway)
- [Platform administration](Platform-Administration)
- [Troubleshooting](Troubleshooting)
