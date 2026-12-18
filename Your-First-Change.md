# Your first change, start to finish

A worked example: adding a `docs` CNAME to the `primary` zone (`example.com`) in
`account_a`.

Read [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare) first if you
have not.

| | |
|---|---|
| **File you edit** | `deployment/accounts/account_a/dns.tfvars` |
| **Layer** | [`dns`](Layer-DNS), tier 3 |
| **Apply environment** | `account_a-dns-apply` |

## 1. Branch and edit

```bash
git checkout -b add-docs-record
```

Open `deployment/accounts/account_a/dns.tfvars`. Find the zone key under `dns_config`
and add one line to its `dns_records` list:

```hcl
dns_config = {
  primary = {
    dns_records = [
      { name = "@", type = "A", content = "203.0.113.10", ttl = 1, proxied = true },
      { name = "www", type = "CNAME", content = "example.com", ttl = 1, proxied = true },
      # ... the zone's other records stay as they are ...
      { name = "docs", type = "CNAME", content = "example.com", ttl = 1, proxied = true },
    ]
  }
}
```

The key, `primary`, must match a key in `zones.tfvars`. Commit and push.

If your file assigns `zone_config` instead of `dns_config`, it is the older layout.
See [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record#check-your-file-first).

## 2. Open a pull request

Two workflows start on their own. Neither touches a Cloudflare account.

| Workflow | What it does |
|---|---|
| `CI` | Formatting, linting, `terraform validate`, the configuration guards, and an offline plan |
| `Secret Scanning` | Looks for credentials in the change |

The offline plan skips `dns`. The layer looks the zone up through the Cloudflare API
at plan time, so it cannot plan without a token. The job summary says no
offline-plannable layer was affected. That is expected.

If `CI` fails, the problem is usually in the file you edited, and the log names it.
For example, `config guards` stops a change that sets `dns_config` in a second file
as well. See [A file feeds more than one layer](Troubleshooting#a-file-feeds-more-than-one-layer).

## 3. Optional: preview the plan

Run `Terraform Plan` by hand to see the change against the real account before you
merge.

1. Go to Actions, then `Terraform Plan`, then Run workflow.
2. Pick your branch under "Use workflow from".
3. Set `account` to `account_a` and `layer` to `dns`.
4. Open the finished run and read the job summary.

## 4. Read the plan summary

The summary has a heading naming `account_a` / `dns` with the counts, then one line
per resource:

```
add=1 change=0 destroy=0

- `create` module.dns["primary"].cloudflare_dns_record.this["CNAME/docs.example.com/example.com"]
```

Check three things:

1. Is the count what you expected? Here, one create.
2. Is `destroy=0`?
3. Is the address the record you meant? It is keyed on type, full name and content.

The summary lists addresses and actions only, with no attribute values. The full plan
is a `tfplan-...` artifact on the run, kept for five days.

## 5. Merge

Get a review and merge. Merging applies nothing.

## 6. Run the apply

1. Go to Actions, then `Terraform Apply`, then Run workflow.
2. Leave "Use workflow from" on `main`. The apply environments only accept `main`.
3. Set `account` to `account_a` and `layer` to `dns`.

Tiers 1 and 2 are skipped, because `dns` is the only layer selected. `plan (tier 3)`
plans `dns`, then `apply (tier 3)` waits for review on `account_a-dns-apply`.

## 7. Approve

1. Open the run and read the plan summary from the `plan (tier 3)` job.
2. Check it matches what you saw in step 4.
3. Approve the pending `account_a-dns-apply` deployment.

Terraform then applies that saved plan file and nothing else.

If the plan is not what you expected, do not approve. Something changed underneath,
either in Cloudflare directly or in another run. A declined approval turns the run
red on purpose, so the record shows the apply did not happen.

## Related

- [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record): the rules this
  example is subject to
- [Layer: DNS](Layer-DNS)
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
