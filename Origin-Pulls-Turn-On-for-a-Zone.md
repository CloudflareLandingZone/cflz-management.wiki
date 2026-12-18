# Task: turn on Authenticated Origin Pulls for a zone

| | |
|---|---|
| **Product** | Cloudflare Authenticated Origin Pulls |
| **File you edit** | `deployment/accounts/<account>/origin_pulls.tfvars` |
| **Layer** | `origin_pulls` (tier 3) |
| **Prerequisite** | The zone exists in `zones.tfvars` and its `ssl_mode` is `full` or `strict` |
| **Secret needed** | None. This uses Cloudflare's default certificate. |
| **Also needs** | Somebody who can change the origin server's TLS settings |

This is the smallest useful setup. The edge presents Cloudflare's default
client certificate on every connection to the zone's origins.

```hcl
origin_pulls = {
  primary = {
    enabled = true
  }
}
```

`primary` is the zone key from `zones.tfvars`, not the domain name.

## What it protects against, and what it does not

- It stops anyone who found your origin IP from reaching it directly, skipping the WAF and every other edge control.
- It does not prove the request came through **your** Cloudflare account. The default certificate is the same for every Cloudflare customer.

If the origin must know it is this account, see
[Use a client certificate of your own](Origin-Pulls-Use-Your-Own-Certificate).

## Steps

1. Check the zone's `ssl_mode` is `full` or `strict`.
   On `flexible` or `off` there is no TLS to the origin, and this plan will not warn you. The platform default is `strict`.
2. Add the zone's entry to `origin_pulls.tfvars`, as above, and open a pull request.
3. Read the plan. Expect a warning that names your zone as running on the certificate Cloudflare presents by default.
   That warning is expected for this setup and does not fail the plan.
4. Merge, run `Terraform Apply`, and approve it.
   Nothing changes for visitors yet: the origin is not checking anything.
5. Open the `<account>-origin_pulls-apply` job log. Under `Outputs:` at the end of the `Terraform apply` step, copy the zone's entry from `origin_trust_bundles`.
   For this setup it is Cloudflare's Origin Pull CA.
6. Give that PEM to whoever runs the origin. They install it as the trusted client-certificate store.
7. Only now, switch the origin to require a client certificate. See below.
8. Test through Cloudflare, then test a direct connection to the origin IP. The direct one should be refused.

Doing step 7 before step 4 fails every request in between.

## What the origin team does

NGINX, or the NGINX ingress controller's server-snippet:

```nginx
ssl_client_certificate /etc/nginx/cloudflare-client-ca.pem;
ssl_verify_client on;
```

Azure Application Gateway: upload the PEM as a Trusted Client Certificate on an
SSL profile, then attach that profile to the listener.

Other servers: point the client-certificate trust store at the PEM, and require
a verified client certificate.

## Turning it off again

Run the steps backwards.

1. Stop the origin requiring a client certificate.
2. Then set `enabled = false` for the zone, and open a pull request.

Writing `enabled = false` is not the same as deleting the entry. It keeps the
zone managed, so somebody switching it on in the dashboard shows up as drift.

Deleting the zone's entry altogether removes it from this layer. Read the plan
carefully before you approve that.

## What the plan will refuse

| Message | Fix |
|---|---|
| `origin_pulls has entries with no matching zone in var.zones` | The key is not in `zones.tfvars`. Fix the spelling, or add the zone first. |
| `allow_shared_cloudflare_certificate is false, and these zones would run ...` | This account does not allow the default certificate. Use [a certificate of your own](Origin-Pulls-Use-Your-Own-Certificate). |
| A `data.cloudflare_zone` lookup error | The zone does not exist in Cloudflare yet. Let the `zones` apply finish first. |

## Related

- [Authenticated Origin Pulls layer overview](Layer-Origin-Pulls)
- [Use a client certificate of your own](Origin-Pulls-Use-Your-Own-Certificate)
- [Give one hostname its own certificate](Origin-Pulls-Give-a-Hostname-Its-Own-Certificate)
- [Add a zone](Zones-Add-a-Zone)
- [Troubleshooting](Troubleshooting)
