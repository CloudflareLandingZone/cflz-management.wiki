# Task: add a device posture check

| | |
|---|---|
| **Product** | Cloudflare One device posture |
| **File you edit** | `deployment/accounts/<account>/device_posture.tfvars` |
| **Layer** | `device_posture` (tier 2) |
| **Prerequisite** | Devices run the Cloudflare One Client (WARP). For an MDM or EDR check, see [Connect an MDM or EDR](Device-Posture-Connect-an-MDM-or-EDR) |
| **Read the plan** | Carefully. Loosening a check admits more devices everywhere it is required, with no policy diff |

A posture check on its own enforces nothing. It only takes effect once an Access or Gateway policy requires it.

## Minimal example

```hcl
device_posture_rules = {
  require_client = {
    name = "Cloudflare One Client Running"
    type = "warp"
  }

  disk_encryption = {
    name      = "Disk Encrypted"
    type      = "disk_encryption"
    platforms = ["windows", "mac", "linux"]
    input     = { require_all = true }
  }
}
```

That is the whole of `accounts/account_b/device_posture.tfvars`. `accounts/account_a/device_posture.tfvars` has a fuller worked example.

## Steps

1. Open `deployment/accounts/<account>/device_posture.tfvars`.
2. Add an entry under `device_posture_rules`. Use a lowercase key with underscores.
3. Give it a unique `name`. The name is its identity: changing it later replaces the rule and changes its ID.
4. Set `type` and the `input` fields that type needs. See the common shapes below.
5. Leave `schedule` and `expiration` out unless you have a reason. The platform fills them in.
6. Open a pull request. For a live preview, run `Terraform Plan` on your branch and read its job summary.
7. Merge, then approve the `<account>-device_posture-apply` job.
8. Copy the new ID from `device_posture_rule_ids` in that job's log. You need it for the next step: [Require a posture check in Access or Gateway](Device-Posture-Require-a-Check-in-Access-or-Gateway).

## Common check shapes

### OS version

Always a full version with three parts. `"14.4"` is not read as `"14.4.0"` and fails every device.

```hcl
macos_supported_version = {
  name      = "macOS 14.4 or Later"
  type      = "os_version"
  platforms = ["mac"]
  input = {
    operating_system = "mac"
    operator         = ">="
    version          = "14.4.0"
  }
}
```

### Firewall

`enabled = true` passes a device whose firewall is running. It is not an on or off switch for the check.

```hcl
firewall_windows = {
  name      = "Firewall Running - Windows"
  type      = "firewall"
  platforms = ["windows"]
  input     = { operating_system = "windows", enabled = true }
}
```

### A signed application, such as an EDR agent

One rule per operating system, because the path differs. The `thumbprint` is the SHA-1 of the vendor's signing certificate.

```hcl
edr_agent_windows = {
  name      = "EDR Agent - Windows"
  type      = "application"
  platforms = ["windows"]
  input = {
    operating_system = "windows"
    path             = "%PROGRAMFILES%\\ExampleVendor\\agent.exe"
    thumbprint       = "0000000000000000000000000000000000000000"
  }
}
```

The thumbprint is required by default. Without it, any file with that name at that path passes. On Windows, read it with `Get-AuthenticodeSignature`.

### Corporate device by serial number

The check reads a Zero Trust list of serial numbers. This layer does not create that list.

```hcl
corporate_device = {
  name      = "Corporate Device"
  type      = "serial_number"
  platforms = ["windows", "mac", "linux"]
  input     = { list_id = "<Zero Trust list UUID>" }
}
```

The list can be a `SERIAL` entry in `gateway_lists`. See [Layer: Gateway](Layer-Gateway).

## Schedule and expiration

The platform fills these in so you rarely set them.

| Setting | Default | Rule |
|---|---|---|
| `schedule` | `"5m"` for device checks | Not sent for `warp` or `gateway` checks unless you set one |
| `expiration` | Twice the schedule, or twice the integration interval | Must be at least twice the polling period, or the plan fails |

Durations are whole minutes or hours in one unit: `"5m"`, `"2h"`. Without an expiration, a device that stops reporting keeps its last pass indefinitely.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `Each os_version rule needs input.operating_system, input.operator and input.version` | Add all three. Use `"10.0.22631"`, not `"10.0"` |
| `These firewall checks set input.enabled = false` | Set `enabled = true` |
| `These checks name a binary but no signing certificate thumbprint` | Add `input.thumbprint` |
| `Each file, application, sentinelone and carbonblack rule needs input.operating_system and input.path` | Add both. Write one rule per operating system |
| `Each disk_encryption rule needs input.require_all = true or a non-empty input.check_disks` | Add `require_all = true` |
| `A rules[*] entry sets input.operating_system to a platform its platforms list excludes` | Make `platforms` include the `operating_system` |
| `These rules expire their result before it is refreshed twice` | Raise `expiration`, or remove it |
| `Two device_posture_rules entries share a name` | Rename one. Case and spacing are ignored |
| `A restricted posture rule type was requested` | Use a `tanium_s2s` integration, not `tanium` |

## Related

- [Layer: device posture](Layer-Device-Posture)
- [Require a posture check in Access or Gateway](Device-Posture-Require-a-Check-in-Access-or-Gateway)
- [Connect an MDM or EDR](Device-Posture-Connect-an-MDM-or-EDR)
- [Troubleshooting](Troubleshooting)
