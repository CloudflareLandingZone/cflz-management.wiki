# Task: add a dynamic route

| | |
|---|---|
| **Product** | Cloudflare AI Gateway dynamic routing |
| **File you edit** | `deployment/accounts/<account>/ai_gateway.tfvars` |
| **Layer** | `ai_gateway` (tier 2, account scoped) |
| **Prerequisite** | The gateway has `authentication` on, which is the default |
| **Outside this repository** | BYOK keys for the providers the route calls |

Add a `routes` entry to a gateway in `deployment/accounts/<account>/ai_gateway.tfvars`,
then open a pull request.

```hcl
ai_gateways = {
  support_assistant = {
    gateway_id = "support-assistant"

    routes = {
      support-default = {
        elements = {
          start = { type = "start", outputs = { next = "primary" } }
          primary = {
            type     = "model"
            provider = "openai"
            model    = "gpt-5-mini"
            retries  = 1
            timeout  = 30000
            outputs  = { success = "end", fallback = "budget" }
          }
          budget = {
            type     = "model"
            provider = "workers-ai"
            model    = "@cf/meta/llama-3.1-8b-instruct"
            retries  = 0
            timeout  = 30000
            outputs  = { success = "end" }
          }
          end = { type = "end" }
        }
      }
    }
  }
}
```

A client uses this route by sending model `dynamic/support-default` to the gateway's
OpenAI-compatible endpoint. The other endpoints do not route.

## Steps

1. Pick the route name. It is what clients send, so treat it as permanent.
2. Add one `start` element and at least one `end` element.
3. Add the elements in between. Each element's `outputs` names the element that runs
   next.
4. Make sure every element except `start` has an output pointing at it.
5. Check the providers the route calls have BYOK keys stored on the gateway.
   Cloudflare's docs expect them, and they are added in the dashboard.
6. Open the pull request and read the plan.
7. Merge, run `Terraform Apply`, and approve it.
8. Tell the application owner the model string. It is in the `ai_gateway_routes`
   output.

## Element types

| Type | Outputs | Properties |
|---|---|---|
| `start` | `next` | None. One per route. |
| `conditional` | `true`, `false` | `conditions`, written as `jsonencode({ ... })` |
| `rate` | `success`, optional `fallback` | `key`, `limit`, `limit_type` (`count` or `cost`), `window` in seconds |
| `model` | `success`, optional `fallback` | `provider`, `model`, `retries`, `timeout` in milliseconds |
| `end` | None | None |

Without a `fallback`, a rate limited or failed request ends the route with an error.

A `rate` element limits per value, for example per user. The gateway's own
`rate_limit` is one budget for everyone.

A conditional element, for example to send free plan users somewhere else:

```hcl
plan_check = {
  type       = "conditional"
  conditions = jsonencode({ "metadata.plan" = { "$eq" = "free" } })
  outputs    = { true = "per_user_cap", false = "primary" }
}
```

## Changing a live route

Any change to a route's elements replaces the route. It is deleted and recreated
under the same name.

- Clients call it by name, so they need no change.
- Requests to the route fail for the seconds between the delete and the create.
- The route's version history goes with the old route.

Schedule element changes on a live route.

## What is not supported

Percentage splits. The provider cannot represent their outputs, so build that route
in the dashboard and leave it out of this file.

The plan does not check that every element is reachable from `start`, or that the
graph has no loop.

## What the plan will refuse

| Message | Fix |
|---|---|
| `Cloudflare only offers dynamic routing, BYOK and Zero Data Retention on an authenticated gateway` | Remove `authentication = false` from the gateway. |
| `is not a valid routing graph` | The message lists each problem: no `start`, no `end`, an output pointing at a missing element, at itself or back at `start`, or an element nothing points at. |
| `Element type must be one of: start, conditional, rate, model, end` | Fix the `type`. Percentage splits are not supported here. |
| `Element outputs do not match their type` | `start` takes `next`; `conditional` takes `true` and `false`; `rate` and `model` take `success` and optionally `fallback`; `end` takes none. |
| `A conditional element needs conditions` | Add `conditions = jsonencode({ ... })` with at least one condition. |
| `A rate element needs key` | Set `key`, `limit`, `limit_type` and `window`. |
| `A model element needs provider` | Set `provider`, `model`, `retries` (0 for none) and `timeout`. |
| `An element sets a property its type does not take` | Move the property to the right element type, or remove it. |
| `routes keys are route names` | No empty name, no leading or trailing spaces, no `/`. |
| `Element IDs (the keys of routes[*].elements) must be letters, digits, underscores and hyphens` | Rename the element key. |

## Related

- [AI Gateway layer overview](Layer-AI-Gateway)
- [Add a gateway](AI-Gateway-Add-a-Gateway)
- [Add guardrails, DLP and spend limits](AI-Gateway-Add-Guardrails-DLP-and-Spend-Limits)
- [Troubleshooting](Troubleshooting)
