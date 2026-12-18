# Task: give one hostname its own certificate

| | |
|---|---|
| **Product** | Cloudflare Authenticated Origin Pulls, per hostname |
| **File you edit** | `deployment/accounts/<account>/origin_pulls.tfvars` |
| **Secret you set** | `TF_VAR_ORIGIN_PULL_CERTIFICATES` in `<account>-plan`, unless you use `certificate_id` |
| **Layer** | `origin_pulls` (tier 3) |
| **Prerequisite** | The zone exists in `zones.tfvars` and its `ssl_mode` is `full` or `strict` |

Use this when one hostname's origin must trust a certificate nothing else in
the zone presents. A typical case is `api.example.com`.

Where a zone-level setting and a per-hostname association both cover a
hostname, Cloudflare applies the per-hostname one.

```hcl
origin_pulls = {
  primary = {
    hostnames = [
      { hostname = "api", certificate_key = "api_origin" },
    ]
  }
}
```

The rest of the zone follows the zone-level setting. Here `enabled` is not set,
so the layer writes the platform default, off.

Once a zone has an entry, this layer owns its zone-level setting. If somebody
turned zone-level on in the dashboard, this plan turns it off. Set
`enabled = true` to keep it on.

## Choose how the certificate arrives

| Field | Use it for | Needs the secret |
|---|---|---|
| `certificate_key` | A certificate this layer uploads | Yes |
| `certificate_id` | A certificate already uploaded to the zone outside Terraform. Terraform does not own, rotate or delete it. | No |

Set exactly one of the two on each entry.

```hcl
hostnames = [
  { hostname = "api", certificate_key = "api_origin" },
  { hostname = "partner", certificate_id = "00000000-0000-4000-8000-000000000001" },
]
```

## How hostnames are written

| You write | It becomes |
|---|---|
| `api` | `api.example.com` |
| `@` or `example.com` | `example.com` |
| `api.example.com` | `api.example.com` |
| `api.eu` | Taken as written, then refused as another zone's hostname. Write `api.eu.example.com`. |

Only a single label or `@` is qualified for you. `api` and `api.example.com` are
the same hostname, so listing both fails the plan.

## Steps

1. For `certificate_key`: generate the certificate and key, and add them to the secret under that key.
   Follow [Use a client certificate of your own](Origin-Pulls-Use-Your-Own-Certificate#steps). Keep every other key already in the secret.
2. Add the hostname entry under the right zone key, and open a pull request.
3. Read the plan. It should add one association for the qualified hostname.
4. Merge, run `Terraform Apply`, and approve it.
5. Check `hostname_associations` in the apply log. The hostname should show a certificate ID and `enabled = true`.
6. Give the hostname's origin **only** that hostname's certificate as its trust store.
   Do not use the whole zone bundle from `origin_trust_bundles`: it holds every certificate in the zone, and the origin would accept any of them.
7. Switch that origin to require a client certificate.

## Parking a hostname

Set `enabled = false` on the entry. The association and its certificate stay;
the edge stops presenting it, and the hostname is served as though only the
zone-level setting applied.

```hcl
{ hostname = "legacy", certificate_key = "api_origin", enabled = false },
```

This is the reversible way to take a hostname out. Stop the origin requiring the
certificate first.

To remove the entry for good, delete it, and remove its key from the secret if
nothing else uses it. See
[Removing a certificate](Origin-Pulls-Use-Your-Own-Certificate#removing-a-certificate).

## What the plan will refuse

| Message | Fix |
|---|---|
| `These hostnames do not belong to example.com` | Use a single label, `@`, or a name ending in `.example.com`. Another zone's hostnames go under that zone's key. |
| `hostnames contains the same hostname more than once` | `api` and `api.example.com` collide. Keep one entry. |
| `These hostnames name no certificate` | Add `certificate_key` or `certificate_id`. To leave the hostname on the zone-level setting, delete the entry. |
| `A hostnames entry sets both certificate_key and certificate_id` | Keep one. |
| `hostnames[*].certificate_id must be a Cloudflare certificate identifier` | Copy the ID as Cloudflare shows it: hexadecimal with hyphens. |
| `These entries name a certificate that was not supplied` | The `certificate_key` is not in the secret. Add it, or fix the spelling. |
| `origin_pull_certificates holds certificates nothing refers to` | A key in the secret that no entry names. Remove it, or fix a misspelt `certificate_key`. |
| `These hostname_certificates entries do not look like PEM` | Rebuild the secret with `jq -n --rawfile`, keeping headers and line breaks. |
| `Each hostnames entry must set a non-empty hostname` | Fill in `hostname`. |

## Related

- [Authenticated Origin Pulls layer overview](Layer-Origin-Pulls)
- [Use a client certificate of your own](Origin-Pulls-Use-Your-Own-Certificate)
- [Turn on Authenticated Origin Pulls for a zone](Origin-Pulls-Turn-On-for-a-Zone)
- [Troubleshooting](Troubleshooting)
