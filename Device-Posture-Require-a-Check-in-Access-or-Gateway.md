# Task: require a posture check in Access or Gateway

| | |
|---|---|
| **Product** | Cloudflare Access and Cloudflare Gateway, with device posture |
| **Files you edit** | `zerotrust.tfvars` for Access, `gateway.tfvars` for Gateway |
| **Layers** | `zerotrust` (tier 3) or `gateway` (tier 2) |
| **Prerequisite** | The posture rule is already applied by the `device_posture` layer |
| **Pull requests** | Two: one to create the rule, one to require it |

A posture rule only takes effect when a policy names it. Policies name it by ID, because neither `zerotrust` nor `gateway` can read the `device_posture` state.

## Steps

1. Add the rule in `device_posture.tfvars`. See [Add a device posture check](Device-Posture-Add-a-Posture-Check).
2. Merge that pull request and approve the `<account>-device_posture-apply` job.
3. Open that job's log. At the end of the `Terraform apply` step, under `Outputs:`, find `device_posture_rule_ids` and copy the ID for your key.
4. Open a second pull request that puts the ID in an Access policy or a Gateway policy. Examples below.
5. Read the plan, merge, and approve the apply.

Add a comment next to each ID saying which rule it is. An ID on its own tells the next reviewer nothing.

## In an Access policy

Put the ID in `device_posture_ids` inside a rule set. `require` is the usual place.

```hcl
access_policies = {
  staff_managed_device = {
    name     = "Staff on a Managed Device"
    decision = "allow"
    include  = { email_domains = ["example.com"] }
    require = {
      device_posture_ids = [
        "00000000-0000-0000-0000-000000000001", # require_client
        "00000000-0000-0000-0000-000000000002", # disk_encryption
      ]
    }
  }
}
```

| Rule set | Effect of `device_posture_ids` |
|---|---|
| `require` | Every listed check must pass |
| `include` | Passing any one listed check is enough |
| `exclude` | Passing any one listed check refuses the request |

A `non_identity` policy can match on posture with no login. See [Layer: Zero Trust](Layer-Zero-Trust).

A rule scoped with `platforms` is still required of every device that reaches a `require` list. Check how Cloudflare evaluates a rule on a platform it does not run on before you mix platform-specific rules there.

## In a Gateway policy

Put the IDs in `device_posture_check_ids`. It sits on the policy itself, not under `match`.

```hcl
gateway_policies = {
  allow_finance_app_managed = {
    name       = "Allow finance app from managed devices"
    type       = "http"
    action     = "allow"
    precedence = 3300
    match      = { hosts = ["finance.example.com"] }

    device_posture_check_ids = [
      "00000000-0000-0000-0000-000000000001", # require_client
    ]
  }
}
```

The layer compiles the list to `any(device_posture.checks.passed[*] in {...})`. A device that passed any one listed check matches. Read the compiled expression in the `gateway` layer's `policy_expressions` output.

Gateway checks to know:

- Every ID must be a UUID.
- A `resolver` policy cannot take posture checks.
- `device_posture_expression` takes a raw expression instead. You cannot set it and `device_posture_check_ids` on the same policy.
- Precedence below the reserved ceiling belongs to the platform baseline, and every policy in the account needs its own number, of any type. See [Layer: Gateway](Layer-Gateway#precedence-the-one-rule-to-remember).

## Removing a check safely

`device_posture` applies before `zerotrust` and alongside `gateway`. Remove both in one run and the rule can be deleted while a policy still names it. That policy then requires a check nothing can pass.

1. Remove the ID from every Access and Gateway policy. Merge and apply.
2. Then remove the rule from `device_posture.tfvars`. Merge and apply.

Renaming a rule's `name` has the same effect as removing it: the ID changes. Update the policies with the new ID straight after.

## What the plan will refuse

| Message starts with | Layer | Fix |
|---|---|---|
| `Each policies[*].match.dlp_profile_ids and policies[*].device_posture_check_ids entry must be a UUID` | `gateway` | Copy the full ID from `device_posture_rule_ids` |
| `These policies set both a structured matcher and a raw expression for the same dimension` | `gateway` | Use `device_posture_check_ids` or `device_posture_expression`, not both |
| `These resolver policies carry something a resolver policy cannot use` | `gateway` | Remove the posture check from the `resolver` policy |
| `These rule sets name no conditions at all` | `zerotrust` | An empty `require` enforces nothing. Add the ID or remove the rule set |

The `zerotrust` layer does not check the format of a posture ID. A wrong ID there is not caught by the plan, so compare it against the apply log.

## Related

- [Layer: device posture](Layer-Device-Posture)
- [Add a device posture check](Device-Posture-Add-a-Posture-Check)
- [Layer: Zero Trust](Layer-Zero-Trust)
- [Layer: Gateway](Layer-Gateway)
- [Put an application behind Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access)
