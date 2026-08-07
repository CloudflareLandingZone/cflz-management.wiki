# For platform administrators

One time setup, not part of a normal change: the R2 state bucket and its scoped
token, the repository variables `TF_BACKEND_BUCKET` and `TF_BACKEND_ENDPOINT`, the
per account Cloudflare tokens, the GitHub Environments and their reviewers, and
branch protection with `plan complete` as the required check.

All of it, including exact token scopes and the security trade-offs, is in
[the workflows README](https://github.com/itsharryshelton/CloudflareLandingZone/blob/main/example-.github/workflows/README.md).

## Where to go next

| Document | For |
|---|---|
| [Workflows README](https://github.com/itsharryshelton/CloudflareLandingZone/blob/main/example-.github/workflows/README.md) | The pipeline, environments, token scopes, security notes |
| [deployment/README.md](https://github.com/itsharryshelton/CloudflareLandingZone/blob/main/deployment/README.md) | How layers and accounts fit together, and why |
| [CONTRIBUTING.md](https://github.com/itsharryshelton/CloudflareLandingZone/blob/main/CONTRIBUTING.md) | Changing the Terraform itself rather than a customer's configuration |

Looking for what an input does or what values it accepts? Read the `description` and
`validation` blocks in the relevant layer's `variables.tf`, or the module's. That is
where the reference documentation lives.

## Related

- [Onboard a customer account](Accounts-Onboard-a-Customer-Account) — the
  per-account half of this
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
