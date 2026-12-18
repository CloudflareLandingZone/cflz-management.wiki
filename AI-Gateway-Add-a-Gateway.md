# Task: add an AI gateway

| | |
|---|---|
| **Product** | Cloudflare AI Gateway |
| **File you edit** | `deployment/accounts/<account>/ai_gateway.tfvars` |
| **Layer** | `ai_gateway` (tier 2, account scoped) |
| **Prerequisite** | The `<account>-ai_gateway-apply` environment exists. No zone is needed |
| **Outside this repository** | The application's base URL and its `AI Gateway Run` token |

Add an entry to `ai_gateways` in `deployment/accounts/<account>/ai_gateway.tfvars`,
then open a pull request. Create the file if the account does not have one yet.

```hcl
ai_gateways = {
  support_assistant = {
    gateway_id = "support-assistant"

    cache      = { ttl = 300 }
    rate_limit = { limit = 600, interval = 60, technique = "sliding" }
    retries    = { max_attempts = 2, delay_ms = 500, backoff = "exponential" }
  }

  internal_tools = {
    gateway_id   = "internal-tools"
    collect_logs = false
  }
}
```

Only `gateway_id` is required. The first gateway above is authenticated and logs
every request, which are the platform defaults.

## Steps

1. Pick the key. Lowercase letters, digits and underscores, like `support_assistant`.
   It is the state address, so treat it as permanent.
2. Pick the `gateway_id`. Lowercase groups joined by single hyphens, up to 64
   characters. It goes in every client's URL and cannot change later.
3. Check the ID is not already in use in the dashboard. If it is, see
   [Adopting a gateway that already exists](Layer-AI-Gateway#adopting-a-gateway-that-already-exists).
4. Decide on logging. Logs hold the full prompt and response. For anything sensitive,
   set `collect_logs = false`.
5. Add `cache`, `rate_limit` or `retries` only if you need them. Leave them out to
   keep them off.
6. Open the pull request and read the plan. The `terraform_data.preflight` resource
   shows each gateway's `authentication` value.
7. Merge, run `Terraform Apply`, and approve it.
8. Read the `ai_gateway_endpoints` output and hand it to the application owner. See
   [Hand the gateway over](#hand-the-gateway-over).

## Choosing the settings

| Setting | Use it when | Watch out for |
|---|---|---|
| `collect_logs = false` | The gateway sees personal or confidential data. | Analytics, the log explorer and Logpush all need logs. |
| `cache` | Identical questions are common, like a public FAQ bot. | Every user of one provider key shares one cache. The second person to send the same request gets the first person's answer. |
| `rate_limit` | You want one ceiling on the whole gateway. | It is one shared budget, not per user. A request over it gets a 429. For per user limits, use a `rate` element in a [dynamic route](AI-Gateway-Add-a-Dynamic-Route). |
| `retries` | The provider fails now and then. | A failed request can still be billed, so a retried one can be billed more than once. |
| `log_storage` | The default 10 million logs is wrong for this gateway. | `STOP_INSERTING` stops recording, and stops Logpush, once full. |

## Hand the gateway over

A gateway does nothing until an application points at it. This repository cannot do
that part.

1. Open the `<account>-ai_gateway-apply` job of the apply run.
2. In the `Terraform apply` step, find `Outputs:` and then `ai_gateway_endpoints`.
3. Give the application owner the URL they need:
   - `base`: add the provider and its API path, for example `<base>/openai/chat/completions`.
   - `openai_compat`: the base URL for an OpenAI SDK. The model is `<provider>/<model>`.
4. If `authentication` is `true`, the application must send
   `cf-aig-authorization: Bearer <token>`. That token needs `AI Gateway Run` and is
   made by hand.

A Run token cannot be scoped to one gateway. Whoever holds one can use every gateway
on the account.

The URLs follow this shape, using example values:

```text
https://gateway.ai.cloudflare.com/v1/0123456789abcdef0123456789abcdef/support-assistant
https://gateway.ai.cloudflare.com/v1/0123456789abcdef0123456789abcdef/support-assistant/compat
```

## A new gateway may need a second apply

Cloudflare's create call does not take `dlp_policies`, `guardrails` or
`spend_limits`. If the new gateway declares any of them:

1. Let the first apply finish.
2. [Run the plan by hand](Pipeline-Run-a-Workflow-Manually) for this account and the
   `ai_gateway` layer.
3. If the plan shows those settings as a change, run the apply the same way and
   approve it.
4. Only then point a client at the gateway.

## What the plan will refuse

| Message | Fix |
|---|---|
| `ai_gateways keys must be lowercase alphanumeric with underscores` | Use underscores in the key. Hyphens belong in `gateway_id`. |
| `gateway_id must be 1-64 characters of lowercase letters, digits and underscores` | Use groups joined by single hyphens, no leading, trailing or doubled hyphens. |
| `Two keys declare the same gateway_id` | Give each gateway its own `gateway_id`. |
| `This account declares N gateways, over max_ai_gateways` | Merge gateways. The account allows 20 on Workers Paid, 10 on Workers Free. |
| `These gateways set authentication = false` | Remove `authentication = false`. Unlocking it takes a separate pull request to the layer defaults that says why. |
| `cache.ttl must be a whole number of seconds greater than zero` | To switch caching off, remove `cache`. |
| `rate_limit.technique must be fixed or sliding` | Use `fixed` or `sliding`. |
| `retries.delay_ms must be a whole number of milliseconds from 0 to 5000` | Lower `delay_ms`. The provider's limit is below the API's. |
| `retries.backoff must be one of: constant, linear, exponential` | Use one of those three. |
| `log_storage.when_full must be DELETE_OLDEST or STOP_INSERTING, in capitals` | Write it in capitals. |

## Related

- [AI Gateway layer overview](Layer-AI-Gateway)
- [Add guardrails, DLP and spend limits](AI-Gateway-Add-Guardrails-DLP-and-Spend-Limits)
- [Add a dynamic route](AI-Gateway-Add-a-Dynamic-Route)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
