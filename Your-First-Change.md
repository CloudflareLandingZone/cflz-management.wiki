# Your first change, start to finish

A worked example: adding a `docs` CNAME to `account_a`.

Read [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare) first if you
have not.

## 1. Branch and edit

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

## 2. Open a pull request

Two workflows start on their own.

`CI` runs formatting, linting, validation and the configuration guards. It touches
no Cloudflare account. If this fails, the problem is in the file you edited and the
log will name it.

`Terraform Plan` works out which account and layer your change affects, plans it
against the real account with a read-only token, and posts a comment on the pull
request.

## 3. Read the plan comment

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

## 4. Merge

Get a review and merge. The required status check is `plan complete`, not `plan`,
because `plan` is legitimately skipped when a change affects no account.

## 5. Approve the apply

Merging to `main` starts `Terraform Apply`. It plans again, then waits, showing
something like `apply (tier 1)` pending review.

Open the run, read the plan summary in the job output, and approve. Terraform then
applies that plan file. You are approving a specific change to a specific account
and layer, which is why there is one environment per account per layer.

If the plan on that run is not what the PR showed you, do not approve. Something
changed underneath, either in Cloudflare directly or in another run.

## Related

- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record) — the rules this
  example is subject to
- [Troubleshooting](Troubleshooting)
