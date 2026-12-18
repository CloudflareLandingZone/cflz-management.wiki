# Layer: device posture

| | |
|---|---|
| **Product** | Cloudflare One device posture (Zero Trust) |
| **File you edit** | `deployment/accounts/<account>/device_posture.tfvars` |
| **Layer folder** | `deployment/layers/device_posture/` |
| **Tier / order** | Tier 2. Applies after `account_governance` (tier 1) and before `zerotrust` (tier 3). Applies alongside `gateway` (also tier 2) |
| **Depends on** | No other layer. It reads no zone. The account ID comes from `account.tfvars` |
| **Used by** | `zerotrust` (Access policies) and `gateway` (Gateway policies), by rule ID |
| **Module** | `terraform-cloudflare-lz-device-posture`, version `1.0.0` |
| **Apply environment** | `<account>-device_posture-apply`, token with `Zero Trust:Edit` at account scope |
| **Secret** | `TF_VAR_DEVICE_POSTURE_INTEGRATION_SECRETS`, in the `<account>-plan` environment |

This layer defines what a "healthy device" means. Access and Gateway policies then require a device to pass those checks.

## What this layer manages

- Device checks run by the Cloudflare One Client (WARP) on the device: client running, OS version, disk encryption, firewall, a signed application or file, serial number lists and more.
- Service provider checks, which read a verdict from an MDM or EDR: Intune, CrowdStrike, SentinelOne, Kolide, Tanium, Workspace ONE or a custom API.
- The service provider integrations those checks read through, with their connection settings.
- How often results refresh, and how long a result stays valid.

## What it does not manage

| Thing | Where it lives |
|---|---|
| Access policies that require a check | `zerotrust.tfvars`, see [Layer: Zero Trust](Layer-Zero-Trust) |
| Gateway policies that require a check | `gateway.tfvars`, see [Layer: Gateway](Layer-Gateway) |
| The Zero Trust list a `serial_number` or `unique_client_id` check reads | Not this layer. It can be a `SERIAL` or `DEVICE` entry in `gateway_lists`, see [Layer: Gateway](Layer-Gateway) |
| Client (WARP) device settings, device profiles, split tunnels | `devices.tfvars`, see [Layer: Devices](Layer-Devices) |

## How Access and Gateway use a check

Neither `zerotrust` nor `gateway` can read this layer's state. They take a rule's ID instead.

1. This layer applies and prints `device_posture_rule_ids` in its apply job log.
2. You copy an ID into the consuming layer on a later pull request.

| Consumer | Where the ID goes | How several IDs combine |
|---|---|---|
| Access (`zerotrust.tfvars`) | `device_posture_ids` inside a rule set, for example `access_policies.<key>.require.device_posture_ids` | In `require`, every listed check must pass. In `include`, any one is enough |
| Gateway (`gateway.tfvars`) | `gateway_policies.<key>.device_posture_check_ids`, on the policy itself, not under `match` | The layer compiles the list to `any(device_posture.checks.passed[*] in {...})`, so passing any one listed check matches |

A Gateway `resolver` policy cannot take posture checks at all.

Full steps: [Require a posture check in Access or Gateway](Device-Posture-Require-a-Check-in-Access-or-Gateway).

## The key and the name

The map key is a handle in your file. The `name` is the rule's identity in Cloudflare.

Changing a `name` replaces the rule and gives it a new ID. Every policy still holding the old ID then requires a check that no longer exists. The same is true of an integration's `name`, and it takes every rule reading through it along too.

## Inputs at a glance

You set these in `device_posture.tfvars`:

| Input | What it is for |
|---|---|
| `device_posture_rules` | The checks, keyed by a logical key. Each has a `name`, a `type`, and usually an `input` |
| `device_posture_integrations` | Connections to an MDM or EDR, keyed by a logical key. Non-secret settings only |

The pipeline sets this one. Never put it in a file:

| Input | What it is for |
|---|---|
| `device_posture_integration_secrets` | Each integration's credential, keyed like `device_posture_integrations`. Arrives as `TF_VAR_device_posture_integration_secrets` from the `<account>-plan` environment |

Platform defaults, in `deployment/layers/device_posture/defaults.auto.tfvars`:

| Input | Default | What it does |
|---|---|---|
| `default_posture_schedule` | `"5m"` | How often the client re-runs a device check with no `schedule` of its own |
| `default_integration_interval` | `"10m"` | How often Cloudflare polls a provider with no `interval` of its own |
| `derive_posture_expiration` | `true` | Gives a rule with no `expiration` one of twice its polling period |
| `require_signed_binary_checks` | `true` | Fails the plan for a `file`, `application`, `sentinelone` or `carbonblack` check with no `input.thumbprint` |
| `restricted_posture_rule_types` | `["tanium"]` | Rule types the plan refuses. Legacy `tanium` is Access-only and Gateway cannot evaluate it |

For every nested attribute and which `input` fields each type takes, read the `description` blocks in `deployment/layers/device_posture/variables.tf` and the module's `variables.tf`.

## Outputs

| Output | What it gives you |
|---|---|
| `device_posture_rule_ids` | Rule ID per key. This is what you copy into `zerotrust.tfvars` or `gateway.tfvars` |
| `device_posture_rules` | ID, name, type and `enabled` per key. `enabled = false` is Cloudflare saying nothing evaluates the rule |
| `device_posture_integrations` | Integration ID per key. No credentials |

The pipeline does not publish outputs anywhere else. Read them under `Outputs:` at the end of the `Terraform apply` step in the `<account>-device_posture-apply` job.

## Guardrails

Preflight checks in `preflight.tf`:

| Message starts with | Fix |
|---|---|
| `integration_key does not match any entry in var.device_posture_integrations` | Use a key that exists in `device_posture_integrations`, or `integration_id` for an integration managed elsewhere |
| `These integrations are missing connection settings their type needs` | Add the listed `config` field. See [Connect an MDM or EDR](Device-Posture-Connect-an-MDM-or-EDR) |
| `These integrations have no credential in var.device_posture_integration_secrets` | Ask a repository admin to add it to `TF_VAR_DEVICE_POSTURE_INTEGRATION_SECRETS` in the `<account>-plan` environment |
| `device_posture_integration_secrets holds credentials no integration uses` | Remove the stale entry from the environment secret and revoke it at the provider. Or fix a misspelled key |
| `These firewall checks set input.enabled = false` | Set `enabled = true`. `false` passes only devices whose firewall is off |
| `These checks name a binary but no signing certificate thumbprint` | Add `input.thumbprint` |
| `These rules expire their result before it is refreshed twice` | Make `expiration` at least twice the schedule or interval, or leave it unset |
| `A restricted posture rule type was requested` | Use a `tanium_s2s` integration instead of `tanium` |

Input validation in the layer and module:

| Message starts with | Fix |
|---|---|
| `device_posture_rules keys must be lowercase alphanumeric with underscores` | Rename the key, for example `disk_encryption_mac` |
| `Two device_posture_rules entries share a name` | Give each rule a unique `name`. Case and spaces are ignored when comparing |
| `Each os_version rule needs input.operating_system, input.operator and input.version` | Use a full version, `"14.4.0"`, not `"14.4"` |
| `Each file, application, sentinelone and carbonblack rule needs input.operating_system and input.path` | One rule per operating system |
| `Each disk_encryption rule needs input.require_all = true or a non-empty input.check_disks` | Add `require_all = true` |
| `A rules[*] entry sets input.operating_system to a platform its platforms list excludes` | Make `platforms` and `input.operating_system` agree |
| `Service provider rules (...) need exactly one of integration_name and integration_id` | Set `integration_key` (or `integration_id`) on a service provider rule, and neither on a device check |

## Related

- [Add a device posture check](Device-Posture-Add-a-Posture-Check)
- [Require a posture check in Access or Gateway](Device-Posture-Require-a-Check-in-Access-or-Gateway)
- [Connect an MDM or EDR](Device-Posture-Connect-an-MDM-or-EDR)
- [Layer: Zero Trust](Layer-Zero-Trust)
- [Layer: Gateway](Layer-Gateway)
- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
- [Troubleshooting](Troubleshooting)
