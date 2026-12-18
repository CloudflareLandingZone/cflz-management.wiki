# Task: add guardrails, DLP and spend limits to a gateway

| | |
|---|---|
| **Product** | Cloudflare AI Gateway |
| **File you edit** | `deployment/accounts/<account>/ai_gateway.tfvars` |
| **Layer** | `ai_gateway` (tier 2, account scoped) |
| **Prerequisite** | The gateway is declared in `ai_gateways`. For DLP, the account has Zero Trust DLP profiles |
| **Cost** | Guardrails are billed as Workers AI inference |

Add `guardrails`, `dlp_policies` or `spend_limits` to a gateway in
`deployment/accounts/<account>/ai_gateway.tfvars`, then open a pull request.

```hcl
ai_gateways = {
  support_assistant = {
    gateway_id = "support-assistant"

    guardrails = {
      prompt   = { prompt_injection = "BLOCK", hate = "FLAG", violent_crimes = "FLAG" }
      response = { hate = "FLAG" }
    }

    dlp_policies = {
      block-financial-data = {
        action   = "BLOCK"
        check    = ["REQUEST", "RESPONSE"]
        profiles = ["00000000-0000-4000-8000-000000000000"]
      }
    }

    spend_limits = {
      per_user = { limit = 5, window = 86400, partition_by = ["user_id"] }
    }
  }
}
```

The DLP profile UUID and the spend limit `window` above are placeholders. Read the
steps before using either.

## Steps

1. Start with guardrails on `FLAG`. Move a category to `BLOCK` once you know its
   false positive rate.
2. For DLP, copy the profile UUIDs from the DLP section of the Zero Trust dashboard.
   There is no lookup by name.
3. For spend limits, verify the `window` unit first. See [Spend limits](#spend-limits).
4. Open the pull request and read the plan.
5. Merge, run `Terraform Apply`, and approve it.
6. If the gateway is new in this same pull request, plan and apply a second time.
   Cloudflare's create call does not take these three settings. See
   [A new gateway may need a second apply](AI-Gateway-Add-a-Gateway#a-new-gateway-may-need-a-second-apply).

## Guardrails

Each category is `FLAG` or `BLOCK`. Leave a category out to ignore it.

| Category | Category |
|---|---|
| `violent_crimes` | `specialized_advice` |
| `non_violent_crimes` | `privacy` |
| `sex_related_crimes` | `intellectual_property` |
| `child_sexual_exploitation` | `indiscriminate_weapons` |
| `defamation` | `hate` |
| `suicide_and_self_harm` | `sexual_content` |
| `elections` | `prompt_injection` |

- `FLAG` records the match. `BLOCK` refuses the request.
- Guardrails add about half a second to each request.
- If any category is `BLOCK` and Workers AI cannot be reached, every request is refused.

## DLP policies

The map key is the policy ID: letters, digits, underscores and hyphens.

| Attribute | Values |
|---|---|
| `action` | `FLAG` lets the request through and records the match. `BLOCK` refuses it. |
| `check` | `["REQUEST"]`, `["RESPONSE"]` or both. |
| `profiles` | At least one Zero Trust DLP profile UUID. |
| `enabled` | Optional, defaults to `true`. |

DLP profiles are account wide. Editing one changes every gateway and Gateway policy
that uses it.

## Spend limits

Once a rule's spend reaches its limit within its window, the gateway answers 429
until the window resets.

| Attribute | Values |
|---|---|
| `limit` | US dollars, greater than zero. |
| `window` | A whole number greater than zero. Cloudflare does not document the unit. |
| `technique` | `sliding` (default) or `fixed`. |
| `models`, `providers` | Count only these. Empty means all. |
| `partition_by` | Metadata keys that split the budget, for example `["user_id"]`. |
| `metadata_filters` | Metadata key to values. Count only matching requests. |

Verify `window` before relying on a number:

1. Create one rule in the dashboard.
2. Read the gateway back from the API.
3. Copy the `window` value it shows.

Other limits to know:

- At most 20 rules per gateway.
- Spend is estimated after each request finishes, so a burst can overshoot.
- A request for a model with no known price is not counted.
- On an adopted gateway, use each existing rule's ID as its key, or the apply
  replaces the rule.

## What the plan will refuse

| Message | Fix |
|---|---|
| `guardrails categories must be from:` | Use a category name from the table above. |
| `guardrails actions must be FLAG or BLOCK, in capitals` | Write `FLAG` or `BLOCK`. To ignore a category, leave it out. |
| `guardrails sets no category on either side` | Add a category, or remove `guardrails`. |
| `dlp_policies[*].action must be FLAG or BLOCK, in capitals` | Write `FLAG` or `BLOCK`. |
| `dlp_policies[*].check must list REQUEST, RESPONSE or both` | Each at most once, in capitals. |
| `dlp_policies[*].profiles must list at least one DLP profile UUID` | Copy a UUID from the Zero Trust DLP section. |
| `dlp_policies keys are sent as policy IDs` | Use letters, digits, underscores and hyphens only. |
| `spend_limits holds more than 20 rules` | Merge rules. Cloudflare allows 20 per gateway. |
| `spend_limits[*].limit must be greater than zero dollars` | Set a positive `limit` and a whole number `window`. |
| `spend_limits[*].technique must be fixed or sliding` | Use `fixed` or `sliding`. |
| `A metadata key cannot be in both partition_by and metadata_filters` | Use each metadata key in one of the two only. |
| `Every spend_limits[*].metadata_filters entry must list at least one value` | Add a value, or remove the filter. |

## Related

- [AI Gateway layer overview](Layer-AI-Gateway)
- [Add a gateway](AI-Gateway-Add-a-Gateway)
- [Add a dynamic route](AI-Gateway-Add-a-Dynamic-Route)
- [Troubleshooting](Troubleshooting)
