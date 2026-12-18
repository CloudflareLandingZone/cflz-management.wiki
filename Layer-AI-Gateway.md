# Layer: AI Gateway

| | |
|---|---|
| **Product** | Cloudflare AI Gateway |
| **File you edit** | `deployment/accounts/<account>/ai_gateway.tfvars` |
| **Layer folder** | `deployment/layers/ai_gateway/` |
| **Tier/order** | Tier 2 of 3. Account scoped, attached to no zone |
| **Depends on** | Nothing. It reads no other layer and no layer reads it |
| **Module(s)** | [`terraform-cloudflare-lz-ai-gateway`](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-ai-gateway), pinned to `1.0.0` |
| **Apply environment** | `<account>-ai_gateway-apply`, token scope `AI Gateway:Edit` only |

An AI gateway is a proxy between an application and its AI providers. It logs,
caches, rate limits, and applies DLP, guardrails and spend limits to every request.

A client reaches a gateway by URL. Nothing here has to match a key in `zones.tfvars`.

## What this layer manages

- AI gateways, one per entry in `ai_gateways`.
- Each gateway's authentication, log collection and log storage cap.
- Caching, a gateway-wide rate limit and retries.
- DLP policies, guardrails and spend limits.
- Zero Data Retention, the Logpush public key and the link to a Secrets Store.
- Dynamic routes: named graphs that pick a model per request.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The application's base URL | The application. Hand it the `ai_gateway_endpoints` output. |
| The `AI Gateway Run` token callers authenticate with | Made by hand. It is the application's credential, not the pipeline's. |
| BYOK provider keys and provider configs | Secrets Store, added in the dashboard. The provider has no resource for them. |
| The Logpush job for the AI Gateway dataset | The dashboard. This layer only sets the gateway's public key. |
| DLP profiles | Zero Trust. This layer only references their UUIDs. |
| `otel`, `stripe` and `workers_ai_billing_mode` settings | Not managed on purpose. See the comment at the top of the module's `main.tf`. |
| Route percentage splits | The dashboard. The provider cannot represent them. |

## Inputs at a glance

You set one input, `ai_gateways`. It is a map of gateways keyed by a logical key.

| Attribute | What it is for |
|---|---|
| `gateway_id` | The gateway's ID and the path segment in every client's URL. Fixed at creation. |
| `authentication` | Callers must send a token with `AI Gateway Run`. Defaults to `true`. |
| `collect_logs` | Store every prompt and response. Defaults to `true`. |
| `log_storage` | `max_logs` (10000 to 10000000) and `when_full` (`DELETE_OLDEST` or `STOP_INSERTING`). |
| `cache` | `{ ttl, invalidate_on_update }`. Leave out for no caching. |
| `rate_limit` | `{ limit, interval, technique }`. One budget shared by every caller. |
| `retries` | `{ max_attempts, delay_ms, backoff }`. Retries a failed provider request. |
| `zero_data_retention` | Unified Billing traffic to OpenAI and Anthropic only. Not a logging switch. |
| `logpush_public_key` | The public half of an RSA key pair, PEM. Turns Logpush on for the gateway. |
| `secrets_store_id` | The Secrets Store holding BYOK keys. |
| `dlp_policies` | Policy ID to `{ action, check, profiles, enabled }`. |
| `guardrails` | `{ prompt, response }`, each a map of category to `FLAG` or `BLOCK`. |
| `spend_limits` | Rule ID to `{ limit, window, ... }`. Limit is in US dollars. |
| `routes` | Route name to `{ elements }`. Clients call it as `dynamic/<name>`. |

The full reference is in `deployment/layers/ai_gateway/variables.tf` and, field by
field, in the module's `variables.tf`.

### Platform defaults

Set in `deployment/layers/ai_gateway/defaults.auto.tfvars`. You do not change these
in an account file.

| Setting | Default | Effect |
|---|---|---|
| `default_authentication` | `true` | A gateway that does not say otherwise needs a Run token. |
| `default_collect_logs` | `true` | Logs are on unless a gateway sets `collect_logs = false`. |
| `default_log_storage` | `10000000`, `DELETE_OLDEST` | Keeps the most recent 10 million logs. |
| `max_ai_gateways` | `20` | Cloudflare's Workers Paid limit. Workers Free allows 10. |
| `allow_unauthenticated_gateways` | `false` | `authentication = false` fails the plan. |

## Things that catch people out

**The key and `gateway_id` are permanent.** Renaming the key plans a delete and a
create. Rename it with a `moved` block. Changing `gateway_id` replaces the gateway,
deletes its logs and routes, and breaks every client on the old URL.

**Logs are prompts.** Any token with `AI Gateway Read` can read them, including the
shared `<account>-plan` token. For anything sensitive, set `collect_logs = false` or
use `dlp_policies`.

**A new gateway may need two applies.** Cloudflare's create call does not take
`dlp_policies`, `guardrails` or `spend_limits`. Plan again after the first apply and
apply what it shows. See [Add a gateway](AI-Gateway-Add-a-Gateway#a-new-gateway-may-need-a-second-apply).

**A gateway that already exists fails the apply.** Gateways are often made in the
dashboard first. See [Adopting a gateway that already exists](#adopting-a-gateway-that-already-exists).

## Adopting a gateway that already exists

A gateway ID is unique per account. Declaring one that exists fails at apply, after
the plan was approved.

You adopt it with two inputs in the same `ai_gateway.tfvars`:

| Input | What goes in it |
|---|---|
| `ai_gateway_import_keys` | Keys from `ai_gateways` whose gateway already exists. Defaults to `[]`. |
| `ai_gateway_route_import_ids` | Any unique label to `{ gateway, route, id }`: the gateway key, the route name, and the route's existing generated ID (not its name). Defaults to `{}`. |

```hcl
ai_gateways = {
  support_assistant = {
    gateway_id = "support-assistant"
    # Copy the rest of the gateway's current settings here.
  }
}

ai_gateway_import_keys = ["support_assistant"]

ai_gateway_route_import_ids = {
  support_default = { gateway = "support_assistant", route = "support-default", id = "0123abcd" }
}
```

The route example only works if `support-default` is also declared under that
gateway's `routes`.

1. Read `deployment/layers/ai_gateway/imports.tf`. It has the API calls that list the
   gateways and each gateway's route IDs.
2. Copy the gateway's current settings into `ai_gateways` first.
3. If the gateway uses BYOK, set `secrets_store_id`. Otherwise the first apply unlinks
   its store.
4. Use each existing spend limit rule's ID as its key in `spend_limits`, or the apply
   replaces the rule.
5. Import a route only when its `elements` match the dashboard's JSON view exactly.
6. Add the key to `ai_gateway_import_keys`, and any routes to
   `ai_gateway_route_import_ids`.
7. Open a pull request. Read the first plan carefully: look for `to import`, and
   any dashboard change, which shows up as a change back.
8. After the apply, you can remove the entries. An entry is a no-op once the gateway
   or route is in state.

The gateway's import ID is built from its declared `gateway_id`, so you only list
the key. A route containing a percentage split cannot be adopted.

The entries go in the account's file, never in `imports.tf`. Every account runs the
same layer code, so an ID written there would be imported in every account.

CI still plans this layer offline for accounts that leave both inputs unset. An
account that sets either one is skipped in CI's offline plan, because the import
reads the API. The real plan in the pipeline still runs.

`default` is the gateway Cloudflare creates on its own. On most accounts it already
exists, so declaring `gateway_id = "default"` means importing it.

## Guardrails

### Layer checks

| Message | Fix |
|---|---|
| `Two keys declare the same gateway_id` | Each gateway needs its own `gateway_id`. Remove or rename one. |
| `This account declares N gateways, over max_ai_gateways` | Merge gateways, or raise `max_ai_gateways` once the account's limit has been raised. |
| `These gateways set authentication = false` | Turn authentication on, or set `allow_unauthenticated_gateways = true` on a pull request that says why. |
| `ai_gateways keys must be lowercase alphanumeric with underscores` | Use a key like `support_assistant`. The hyphenated name goes in `gateway_id`. |
| `cloudflare_account_id must be a 32-character hexadecimal Cloudflare account identifier` | Fix the ID in `account.tfvars`. |
| `Every ai_gateway_import_keys entry must be a key in ai_gateways` | Declare the gateway in `ai_gateways` first, or fix the key's spelling. |
| `Every ai_gateway_route_import_ids entry must name a gateway key in ai_gateways and a route declared under it` | Fix `gateway` or `route`, or declare the route under that gateway's `routes`. |
| `ai_gateway_route_import_ids[*].id must be the route's existing ID` | Fill in `id` with the route's generated ID from the routes API call in `imports.tf`. |

### Module checks

| Message | Fix |
|---|---|
| `gateway_id must be 1-64 characters of lowercase letters, digits and underscores` | Use groups joined by single hyphens, like `support-assistant`. |
| `Cloudflare only offers dynamic routing, BYOK and Zero Data Retention on an authenticated gateway` | Turn `authentication` on, or drop `routes`, `secrets_store_id` and `zero_data_retention`. |
| `sets logpush_public_key with collect_logs = false` | Turn `collect_logs` on, or remove the key. |
| `logpush_public_key looks like a PRIVATE key` | Put the public half in. Treat the private key as exposed and generate a new pair. |
| `cache.ttl must be a whole number of seconds greater than zero` | To switch caching off, remove `cache` rather than setting `ttl = 0`. |
| `rate_limit.limit and rate_limit.interval must be whole numbers of at least 1` | To switch it off, remove `rate_limit`. |
| `retries.max_attempts must be a whole number from 1 to 5` | Set 1 to 5. `delay_ms` must be 0 to 5000. |
| `is not a valid routing graph` | The message lists what is wrong with the route. See [Add a dynamic route](AI-Gateway-Add-a-Dynamic-Route). |

DLP, guardrail and spend limit messages are on
[Add guardrails, DLP and spend limits](AI-Gateway-Add-Guardrails-DLP-and-Spend-Limits).

## Related

- [Add a gateway](AI-Gateway-Add-a-Gateway)
- [Add guardrails, DLP and spend limits](AI-Gateway-Add-Guardrails-DLP-and-Spend-Limits)
- [Add a dynamic route](AI-Gateway-Add-a-Dynamic-Route)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
