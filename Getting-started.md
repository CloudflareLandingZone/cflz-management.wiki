# Getting started

You will not run Terraform. You edit a configuration file, open a pull request, read
the plan the pipeline posts back, and approve the apply.

That is deliberate. Nobody holds a Cloudflare token or a state key on a laptop, every
change is reviewed against a real plan before it happens, and the thing that gets
applied is the exact plan somebody approved.

## How a change reaches Cloudflare

```
edit a .tfvars file
        |
   open a pull request
        |
   CI checks + a plan, posted as a PR comment      <- nothing has changed yet
        |
   review and merge
        |
   apply runs, and pauses for approval             <- last chance to stop
        |
   you approve, Terraform applies that exact plan
```

Five things worth knowing about that loop.

A plan is free and reversible. It reads your Cloudflare account and reports what
would change. Nothing happens to a customer until somebody approves an apply.

The apply consumes the plan file from earlier in the same run. There is no
`-auto-approve` anywhere in the repository, and if state moved between the plan and
your approval, Terraform rejects the plan as stale rather than doing something you
did not review.

Only affected work runs. Change `accounts/account_a/waf.tfvars` and only the `waf`
layer for `account_a` is planned. Change a module and every layer that calls it is
planned, for every account.

`zones` goes first, then `waf`, `load_balancing` and `r2`. The apply workflow handles
that ordering for you.

There is no destroy button. Removing a zone from configuration will show up as a
destroy in a plan, and you should treat that with suspicion, because it takes every
DNS record in that zone with it.

## What you need

Write access to this repository, and a browser.

You do not need Terraform installed. You do not need a Cloudflare API token. You do
not need the R2 state credentials. Those live in GitHub Environments and only the
pipeline can reach them.

A local checkout and an editor are convenient for anything more than a one line
change, but the GitHub web editor is fine for a DNS record.

## Where things live

You only ever edit files under `deployment/accounts/`.

```
deployment/accounts/account_a/
├── account.tfvars              the Cloudflare account ID
├── zones.tfvars                which zones exist: key -> domain name, and its tier
├── dns.tfvars                  zone settings, TLS posture, bot posture, DNS records
├── waf.tfvars                  firewall and rate limiting policies
├── load_balancing.tfvars       load balancers, pools, health checks
├── r2.tfvars                   object storage buckets, CORS, lifecycle, retention
├── account_governance.tfvars   who can sign in to the account, and with what
├── zerotrust.tfvars            Cloudflare Access: who reaches what, and how
└── wan.tfvars                  Cloudflare WAN: site tunnels and static routes
```

Everything under `deployment/layers/` and `modules/` is the engine. If you find
yourself editing a `.tf` file to configure a customer, stop, because that change
belongs upstream. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Your first change, start to finish

A worked example: adding a `docs` CNAME to `account_a`.

### 1. Branch and edit

```bash
git checkout -b add-docs-record
```

Open `deployment/accounts/account_a/dns.tfvars`, find the zone key under
`zone_config`, and add a record to its list:

```hcl
zone_config = {
  primary = {
    dns_records = [
      { name = "@", type = "A", content = "203.0.113.10", ttl = 1, proxied = true },
      { name = "docs", type = "CNAME", content = "example.com", ttl = 1, proxied = true },
    ]
  }
}
```

Commit and push.

### 2. Open a pull request

Two workflows start on their own.

`CI` runs formatting, linting, validation and the configuration guards. It touches
no Cloudflare account. If this fails, the problem is in the file you edited and the
log will name it.

`Terraform Plan` works out which account and layer your change affects, plans it
against the real account with a read-only token, and posts a comment on the pull
request.

### 3. Read the plan comment

It looks roughly like this:

```
#### Terraform plan - `account_a` / `zones`

`add=1 change=0 destroy=0`

- `create` module.zones["primary"].cloudflare_dns_record.this["CNAME/docs.example.com/example.com"]
```

Check three things. Is the count what you expected, in this case one create? Is
`destroy=0`? And is the resource address the thing you meant to touch?

The comment deliberately lists addresses and actions only, with no attribute values,
because anyone with read access to the repository can see a PR comment. The full plan
is attached to the workflow run as an artifact and expires after five days.

### 4. Merge

Get a review and merge. The required status check is `plan complete`, not `plan`,
because `plan` is legitimately skipped when a change affects no account.

### 5. Approve the apply

Merging to `main` starts `Terraform Apply`. It plans again, then waits, showing
something like `apply (tier 1)` pending review.

Open the run, read the plan summary in the job output, and approve. Terraform then
applies that plan file. You are approving a specific change to a specific account
and layer, which is why there is one environment per account per layer.

If the plan on that run is not what the PR showed you, do not approve. Something
changed underneath, either in Cloudflare directly or in another run.

## For platform administrators

One time setup, not part of a normal change: the R2 state bucket and its scoped
token, the repository variables `TF_BACKEND_BUCKET` and `TF_BACKEND_ENDPOINT`, the
per account Cloudflare tokens, the GitHub Environments and their reviewers, and
branch protection with `plan complete` as the required check.

All of it, including exact token scopes and the security trade-offs, is in
[.github/workflows/README.md](.github/workflows/README.md).

## Where to go next

| Document | For |
|---|---|
| [.github/workflows/README.md](.github/workflows/README.md) | The pipeline, environments, token scopes, security notes |
| [deployment/README.md](deployment/README.md) | How layers and accounts fit together, and why |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Changing the Terraform itself rather than a customer's configuration |

Looking for what an input does or what values it accepts? Read the `description` and
`validation` blocks in the relevant layer's `variables.tf`, or the module's. That is
where the reference documentation lives.