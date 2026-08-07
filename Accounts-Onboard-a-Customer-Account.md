# Task: onboard a customer account

| | |
|---|---|
| **Product** | The platform itself |
| **Files you create** | `deployment/accounts/<name>/`, nine `.tfvars` files |
| **Layers** | All of them, for this account |
| **Also needs** | Somebody with repository admin rights, for the GitHub Environments |

Part of this is configuration and part of it is administration, so expect to need
somebody with repository admin rights.

## Configuration, in a pull request

1. Create `deployment/accounts/<name>/` and copy the nine files from `account_a`.
2. Put the real Cloudflare account ID in `account.tfvars`. It is the 32 character hex
   string in the dashboard URL, and also on any zone's Overview page. It is not a
   secret.
3. Fill in `zones.tfvars` and `dns.tfvars`. Delete the example WAF, load balancer,
   account governance, Zero Trust and Cloudflare WAN entries rather than leaving
   them in place - the example members are `example.com` addresses that will fail
   as soon as a domain allowlist is set, inviting people is not something to do by
   accident on a first apply, the example Access application points at a hostname
   the account does not own, and the example WAN tunnels point at documentation
   addresses that belong to nobody.

## Administration, before that pull request can apply

4. Create the GitHub Environments for the account: one `<name>-plan`, plus one
   `<name>-<layer>-apply` per layer. Each holds a Cloudflare API token scoped to that
   account and that layer, and the apply environments need required reviewers.
   Full details, including the exact token scopes, are in
   [the workflows README](https://github.com/itsharryshelton/CloudflareLandingZone/blob/main/example-.github/workflows/README.md).

No workflow edit and no `.tf` edit. The pipeline discovers accounts from the
directory tree.

## Then, per product

Work through the task pages in tier order once the account exists:

| Order | Task |
|---|---|
| 1 | [Add a zone](Zones-Add-a-Zone), then delegate at the registrar |
| 2 | [Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record) |
| 3 | [Add a WAF rule](WAF-Add-a-WAF-Rule), [bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic) |
| 3 | [Add an R2 bucket](R2-Add-a-Bucket) |
| any | [Dashboard access](Account-Governance-Grant-Dashboard-Access), [Cloudflare Access](Zero-Trust-Protect-an-Application-with-Access), [Cloudflare WAN](WAN-Connect-a-Site) |

Zero Trust has a one-time step of its own before its first apply: see
[the team name](Zero-Trust-Protect-an-Application-with-Access#before-the-first-apply-on-a-new-account-the-team-name).

## What the plan will refuse

| Message | What happened |
|---|---|
| `missing: secret CLOUDFLARE_API_TOKEN (environment ...)` | The environment for that account and layer does not exist yet, or has no token. Administration, not configuration. |
| `Every account var file is claimed by at least one layer` | A file in the new account tree assigns a variable no layer declares. One variable belongs to one file. |

## Related

- [Platform administration](Platform-Administration)
- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
