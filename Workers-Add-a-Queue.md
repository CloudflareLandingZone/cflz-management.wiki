# Task: add a queue

| | |
|---|---|
| **Product** | Cloudflare Queues |
| **File you edit** | `deployment/accounts/<account>/workers.tfvars` |
| **Layer** | `workers` (tier 3) |
| **Prerequisite** | The consumer Worker is declared in `worker_scripts`, or already deployed elsewhere |

A queue has three parts. Declare all three in `workers.tfvars`:

- the **queue**, with its one consumer, in `queues`
- a **dead letter queue** for messages that keep failing, also in `queues`
- a **producer**: a `queue` binding on each Worker that writes to it

```hcl
queues = {
  telemetry = {
    name = "account-a-telemetry"

    consumer = {
      worker_key            = "telemetry_processor"
      dead_letter_queue_key = "telemetry_dlq"

      settings = {
        batch_size       = 50
        max_wait_time_ms = 5000
        max_retries      = 3
        retry_delay      = 30
      }
    }
  }

  telemetry_dlq = {
    name                     = "account-a-telemetry-dlq"
    message_retention_period = 1209600
  }
}

worker_scripts = {
  telemetry_processor = {
    name        = "account-a-telemetry-processor"
    script_file = "queues/telemetry_processor.js"

    bindings = [
      { name = "TELEMETRY_QUEUE", type = "queue", queue_key = "telemetry" },
    ]
  }
}
```

Here one Worker is both producer and consumer. Its `fetch` handler writes to the queue and its `queue`
handler reads batches. The full example is `layers/workers/scripts/queues/telemetry_processor.js`.

## Steps

1. Add the queue to `queues`. Give it a `name` that includes the account or environment.
2. Add a second queue as its dead letter queue. It needs no consumer.
3. On the first queue, add a `consumer`:
   - `worker_key`: the key of the Worker that reads it, from `worker_scripts`.
   - `dead_letter_queue_key`: the key of the second queue.
   - `settings`: optional tuning. Anything left out is Cloudflare's default.
4. On each Worker that writes to it, add a binding with `type = "queue"` and `queue_key`.
5. Make sure the consumer Worker's script exports a `queue` handler.
6. Open a pull request. The plan creates the queues, then the Worker, then attaches the consumer.

Terraform works out that order from the keys. Use `worker_key` rather than `script_name` for a Worker
this layer owns: that reference is what makes the Worker deploy before the consumer is attached.

## Consumer settings

| Setting | Range | What it does |
|---|---|---|
| `batch_size` | 1 to 100 | Messages delivered at once. Cloudflare default 10. |
| `max_wait_time_ms` | 0 to 60000 | How long to wait for a batch to fill. Push consumers only. |
| `max_concurrency` | 1 to 250 | Consumer invocations at once. Leave unset to let Cloudflare scale it. Push only. |
| `max_retries` | 0 to 100 | Attempts before a message goes to the dead letter queue. Cloudflare default 3. |
| `retry_delay` | 0 to 86400 | Seconds before a failed message is retried. |
| `visibility_timeout_ms` | 1 to 43200000 | Lease on a pulled batch. Pull consumers only. |

A handler that throws puts the whole batch back, including messages it already handled. Acknowledge
message by message in the Worker where partial failure is normal.

## Queue settings

| Setting | Range | What it does |
|---|---|---|
| `message_retention_period` | 60 to 1209600 seconds | How long an unread message is kept. Default four days. |
| `delivery_delay` | 0 to 86400 seconds | How long every message waits before the consumer sees it. |
| `delivery_paused` | `true` or `false` | Stops delivery while producers keep writing. Default `false`. |

`delivery_paused` is always declared. A queue paused in the dashboard is un-paused by the next apply.

Retention is the time you have to notice and fix a broken consumer. Nothing reports the messages that
expire.

## A consumer outside this layer

- A Worker deployed elsewhere: set `script_name` to its name instead of `worker_key`.
- A pull consumer: set `type = "http_pull"` and no Worker.
- A dead letter queue owned elsewhere: set `dead_letter_queue` to its name instead of `dead_letter_queue_key`.
- A queue whose only consumer lives outside this pipeline: set `allow_queues_without_consumer = true`, on a pull request that says which consumer.

## What the plan will refuse

| Message | Fix |
|---|---|
| `These queues have nothing reading them` | Add a `consumer`. A queue used as a dead letter queue is already exempt. |
| `These queue consumers have no dead letter queue` | Add `dead_letter_queue_key`. Only set `allow_queue_consumer_without_dead_letter_queue = true` for disposable messages. |
| `These queues are their own dead letter queue` | Point it at a separate queue. |
| `A queue consumer references a Worker that this layer does not declare` | Fix `worker_key`, or use `script_name` for a Worker deployed elsewhere. |
| `A queue consumer's dead letter queue names a queue this layer does not declare` | Fix `dead_letter_queue_key`, or use `dead_letter_queue` for a queue owned elsewhere. |
| `A binding references a queue that this layer does not declare` | Fix `queue_key` on the producer binding, or pass `queue_name`. |
| `A queue consumer of type "worker" names no Worker` | Set `worker_key` or `script_name`. |
| `A queue consumer sets both worker_key and script_name` | Choose one. |
| `Two queues entries share a name` | Queue names are unique per account, ignoring case. |
| `queue_name must be 1-63 characters of letters, numbers and hyphens` | No underscores or dots in a queue `name`. |
| `These settings only apply to a pull consumer and are set on a push consumer` | Remove `visibility_timeout_ms` from a Worker consumer. |
| `These settings only apply to a push consumer and are set on a pull consumer` | Remove `max_concurrency` and `max_wait_time_ms` from an `http_pull` consumer. |
| `Each queues[*].message_retention_period must be between 60 and 1209600 seconds` | Keep it within 14 days. |

## Related

- [Layer: Workers](Layer-Workers)
- [Add or update a Worker](Workers-Add-or-Update-a-Worker)
- [Bind KV, D1 or a secret](Workers-Bind-KV-D1-or-a-Secret)
- [Troubleshooting](Troubleshooting)
