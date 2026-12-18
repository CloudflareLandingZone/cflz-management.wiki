# Task: run a workflow by hand

| | |
|---|---|
| **Product** | The pipeline |
| **Where** | Actions tab, pick the workflow, then Run workflow |
| **Who** | Anyone with write access can start one. Only listed reviewers can approve |
| **Applies still gated** | Yes, every apply and state edit waits for approval |

Every workflow in `.github/workflows/` has a manual trigger. Two of them,
`Terraform Plan` and `Terraform Apply`, have nothing else: they never start on their
own.

## At a glance

| Workflow | File | Starts by itself? | Inputs | Can change |
|---|---|---|---|---|
| `Terraform Plan` | `terraform-plan.yml` | No | `account`, `layer` | Nothing |
| `Terraform Apply` | `terraform-apply.yml` | No | `account`, `layer` | Cloudflare, after approval |
| `Drift Detection` | `drift-detection.yml` | Nightly at 02:17 UTC | `account`, `layer` | A GitHub issue only |
| `Terraform State Unlock` | `state-unlock.yml` | No | `account`, `layer`, `lock_id`, `confirm`, `dry_run` | The state lock, after approval |
| `Terraform State Forget` | `state-forget.yml` | No | `account`, `layer`, `addresses`, `confirm`, `dry_run` | State only, after approval |
| `CI` | `ci.yml` | Every pull request and push to `main` | None | A git release tag, on a green push to `main` |
| `Secret Scanning` | `secret-scanning.yml` | Every pull request and push to `main` | None | Nothing |

`account` is a directory name under `deployment/accounts/`, such as `account_a`.
`layer` is a directory name under `deployment/layers/`, such as `dns`.

## Terraform Plan

Plans against the live account with the read-only token in `<account>-plan`. Changes
nothing.

| Input | Default | Meaning |
|---|---|---|
| `account` | `all` | One account, or `all` |
| `layer` | `all` | One layer, or `all` |

- Run it from your feature branch to preview a change before you merge.
- The result is in each job's summary: resource addresses and actions only. The full
  plan is a `tfplan-...` artifact, kept for five days.
- A planned destroy raises a `Destroy planned` warning on the run.
- A newer plan on the same branch cancels an older one still running.
- A tier 3 layer for a zone that does not exist yet fails here. That is expected. See
  [Add a zone](Zones-Add-a-Zone#one-pull-request-is-enough).

## Terraform Apply

Plans each tier, waits for approval on each layer's `<account>-<layer>-apply`
environment, then applies the saved plan.

| Input | Default | Meaning |
|---|---|---|
| `account` | `all` | One account, or `all` |
| `layer` | `all` | One layer, or `all` |

- Run it from `main`. The apply environments only accept `main`.
- Every selected pair waits for its own approval, even with no changes. Narrow the
  inputs so you only approve what you meant to change.
- Tiers that hold no selected layer are skipped.
- The `resource tags` job runs after the last tier when a tagging layer was selected.
  It needs no approval.
- The final `apply complete` job is red if a plan succeeded but its apply did not run,
  for example because the approval was declined.

## Drift Detection

A read-only plan of every pair. It sorts each one into "changed outside Terraform",
"an apply would change" or "not checked", and keeps one rolling issue labelled
`drift-detection`.

| Input | Default | Meaning |
|---|---|---|
| `account` | `all` | One account, or `all` |
| `layer` | `all` | One layer, or `all` |

- Leave both at `all` if you want the issue updated.
- A narrowed run writes to its run summary only and leaves the issue alone.
- The nightly run does nothing until the `TF_BACKEND_BUCKET` repository variable is
  set. A manual run always runs.

## Terraform State Unlock

Releases a state lock left behind by a cancelled run. The symptom is
`Error acquiring the state lock` with `PreconditionFailed` on every plan for one
account and layer.

| Input | Default | Meaning |
|---|---|---|
| `account` | none, required | The account |
| `layer` | none, required | The layer whose state is locked |
| `lock_id` | none, required | The `ID` from the lock error, for example `0cad19f9-e895-589b-6622-33ddfc27a0ae` |
| `confirm` | none, required | The layer name again. A mismatch stops the run |
| `dry_run` | ticked | Report who holds the lock, release nothing |

1. Check the Actions tab for a plan or apply still running for that pair. If there is
   one, the lock is real: let it finish or cancel it.
2. Run with `dry_run` ticked. It reports who took the lock and when.
3. Run again with `dry_run` unticked.
4. Re-run your plan.

Both runs wait for approval in `<account>-<layer>-apply`. If an apply was what died,
read the next plan carefully: it shows how far the apply got.

## Terraform State Forget

Makes Terraform forget a resource without deleting it at Cloudflare. It runs
`terraform state rm`. Use it to hand a resource from one layer's state to another's.

| Input | Default | Meaning |
|---|---|---|
| `account` | none, required | The account |
| `layer` | none, required | The layer whose state should forget the addresses |
| `addresses` | none, required | Resource addresses, one per line |
| `confirm` | none, required | The layer name again. A mismatch stops the run |
| `dry_run` | ticked | Report what would be forgotten, change nothing |

- Run a dry run first, then again with `dry_run` unticked.
- Both runs wait for approval in `<account>-<layer>-apply`.
- It holds no Cloudflare token, so it cannot change anything at Cloudflare.
- The resource stays at Cloudflare. Until a layer adopts it, no state manages it.

## CI

Checks that need no credentials: `terraform fmt`, `tflint`, `terraform validate`,
`terraform plan (offline)`, `config guards` and `API rate limiter`. No inputs.

- On a pull request, the offline plan covers only the layers the change touches.
- A manual run selects every pair for the offline plan.
- Layers that read Cloudflare at plan time are always skipped. The job summary lists
  the layers it can plan offline.
- `ai_gateway` and `turnstile` plan offline unless the account sets one of their
  import variables, such as `turnstile_widget_import_ids`. That pair is skipped with
  `sets <variable> (import reads the API)`. Run `Terraform Plan` to preview it.
- `config guards` runs the var file routing for every account and layer. It fails
  when two files assign the same variable, or one file mixes two layers' variables.

## Secret Scanning

Runs `betterleaks` and a Cloudflare token prefix guard over the repository. No inputs.
A manual run scans the branch you pick.

## Related

- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Your first change, start to finish](Your-First-Change)
- [Platform administration](Platform-Administration)
- [Troubleshooting](Troubleshooting)
