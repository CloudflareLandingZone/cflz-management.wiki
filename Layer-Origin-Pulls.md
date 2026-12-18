# Layer: Authenticated Origin Pulls (`origin_pulls`)

| | |
|---|---|
| **Product** | Cloudflare Authenticated Origin Pulls (mutual TLS from the edge to your origin) |
| **File you edit** | `deployment/accounts/<account>/origin_pulls.tfvars` |
| **Secret it reads** | `TF_VAR_ORIGIN_PULL_CERTIFICATES` in the `<account>-plan` environment, only when a zone uses a certificate of its own |
| **Layer folder** | `deployment/layers/origin_pulls/` |
| **Tier/order** | Tier 3, applied after tier 2 (`zones`) |
| **Depends on** | The zone in `zones.tfvars`, already created. Its `ssl_mode` must be `full` or `strict`. |
| **Module** | `CloudflareLandingZone/lz-authenticated-origin-pulls/cloudflare`, version `1.0.0`, one instance per zone |
| **Apply environment** | `<account>-origin_pulls-apply` |

Authenticated Origin Pulls makes the Cloudflare edge present a client
certificate when it connects to your origin. An origin set up to check that
certificate refuses anyone who skips Cloudflare and connects to it directly.

This layer only changes what Cloudflare sends. The origin has to be configured
separately, see [What the origin must do](#what-the-origin-must-do).

## What this layer manages

- Zone-level Authenticated Origin Pulls: on or off, for every hostname in a zone.
- A zone-wide client certificate of your own, uploaded to the zone.
- Per-hostname associations: one hostname bound to one certificate.
- Per-hostname client certificates, uploaded to the zone.
- The trust bundle your origin needs, as the `origin_trust_bundles` output.

A zone with no entry in `origin_pulls` is left exactly as Cloudflare has it.
This layer writes nothing for a zone it was not given.

## What it does not manage

| Thing | Where it lives |
|---|---|
| The zone itself, and its `ssl_mode` | `zones` layer, `zones.tfvars` and `zone_config.tfvars`. See [Add a zone](Zones-Add-a-Zone). |
| An SSL mode override for one hostname | `rules` layer, `rules.tfvars`. See [Override the SSL mode for one hostname](Rules-Override-the-SSL-Mode-for-One-Hostname). |
| Edge certificates visitors see (custom certificates, certificate packs, Origin CA) | `certificates` layer, `certificates.tfvars` |
| Client certificates presented *by visitors* to Cloudflare (API Shield, Access mTLS) | Not managed by this layer |
| The origin server's own TLS and client-certificate settings | Your origin. Nothing in Terraform state can see it. |

The plan does not check the zone's `ssl_mode`. On `flexible` or `off` there is
no TLS connection to the origin, so there is nothing to authenticate. The
platform default is `strict`.

## Two scopes

| Scope | What it covers | Set with |
|---|---|---|
| Zone-level | Every hostname in the zone, on one certificate | `enabled`, `certificate_key` |
| Per-hostname | One hostname, on a certificate of its own | `hostnames` |

Where both cover a hostname, Cloudflare applies the per-hostname association.

## Two kinds of certificate

| Certificate | Proves | Needs a secret |
|---|---|---|
| Cloudflare's default (no `certificate_key`) | The request came through Cloudflare, from **any** Cloudflare account | No |
| Your own (`certificate_key` or `certificate_id`) | The request came through **this** account | Yes, for `certificate_key` |

The default certificate is presented by the edge for every Cloudflare customer.
It is still a real filter, so it is allowed, but the plan prints a warning for
every zone using it.

## Inputs at a glance

Set in `origin_pulls.tfvars`:

| Input | What it is for |
|---|---|
| `origin_pulls` | Map keyed by zone key (as in `zones.tfvars`). One entry per zone you want this layer to manage. |
| `origin_pulls.<zone>.enabled` | Zone-level on or off. Omit to use `default_zone_level_enabled` (`false`). |
| `origin_pulls.<zone>.certificate_key` | Name of a certificate in the secret to present zone-wide. Omit to use Cloudflare's default certificate. |
| `origin_pulls.<zone>.hostnames` | List of per-hostname associations: `hostname`, `enabled` (default `true`), and one of `certificate_key` or `certificate_id`. |

Never set in a file:

| Input | What it is for |
|---|---|
| `origin_pull_certificates` | Certificate and private key PEM, keyed by `certificate_key`. Arrives only as `TF_VAR_origin_pull_certificates` from the `<account>-plan` environment secret `TF_VAR_ORIGIN_PULL_CERTIFICATES`. |

Platform defaults in `deployment/layers/origin_pulls/defaults.auto.tfvars`:

| Input | Default | What it is for |
|---|---|---|
| `default_zone_level_enabled` | `false` | Zone-level is opt-in per zone, not inherited. |
| `allow_shared_cloudflare_certificate` | `true` | `false` fails the plan for any zone running on Cloudflare's default certificate. |
| `cloudflare_origin_pull_ca_certificate` | `null` | Uses the CA copy at `layers/origin_pulls/ca/cloudflare_origin_pull_ca.pem` (expires 2029-11-01). See `ca/README.md` to refresh it. |

An account can override these in its own tfvars. Review that as a policy
exception. For every nested attribute, read
`deployment/layers/origin_pulls/variables.tf` and the module's `variables.tf`.

## How private keys are supplied

Certificate material never goes in a `.tfvars` file. It goes in one GitHub
environment secret per account:

- Name: `TF_VAR_ORIGIN_PULL_CERTIFICATES`
- Environment: `<account>-plan` (not the apply one: apply runs the saved plan and never re-reads `TF_VAR_*`)
- Value: one JSON object, keyed by the `certificate_key` names your tfvars use

```json
{"api_origin":{"certificate":"-----BEGIN CERTIFICATE-----\n...","private_key":"-----BEGIN PRIVATE KEY-----\n..."}}
```

The pipeline exports it as `TF_VAR_origin_pull_certificates` on plans of this
layer only, and only when it is set. Build it with `jq -n --rawfile` so the PEM
line breaks survive. See
[Use a client certificate of your own](Origin-Pulls-Use-Your-Own-Certificate).

Three things to know:

- The private key ends up in plain text in this layer's state and in the saved plan. Anyone holding either can pose as the Cloudflare edge to your origin.
- The `<account>-plan` environment has no reviewer gate. Anyone who can dispatch a plan can reach the secret.
- `accounts/*/*.tfvars` is explicitly un-ignored in git. A key written there is committed by the next `git add .`. CI runs a secret scanner, but that is a backstop.

If the state or a saved plan leaks: upload a replacement certificate, then remove
the old one from the origin's trust store.

## What the origin must do

1. Wait for this layer to apply.
2. Take the zone's PEM from the `origin_trust_bundles` output. It is printed under `Outputs:` at the end of the `Terraform apply` step of the `<account>-origin_pulls-apply` job.
3. Install it as the origin's trusted client-certificate store.
4. Switch the origin to require and verify a client certificate. Do this last.

The reverse order fails every request in between.

```nginx
# NGINX, or the NGINX ingress controller's server-snippet
ssl_client_certificate /etc/nginx/cloudflare-client-ca.pem;
ssl_verify_client on;
```

For Azure Application Gateway, upload the same file as a Trusted Client
Certificate on an SSL profile, and attach that profile to the listener.

Both check the chain only, not *which* certificate was presented. A bundle with
more than one certificate accepts any of them.

### What is in a zone's bundle

| Part | When it is included |
|---|---|
| Cloudflare's Origin Pull CA | Only when the zone is on with no `certificate_key` (running on the default certificate) |
| The zone certificate | When the zone sets `certificate_key` |
| Each per-hostname certificate uploaded here | Always, for that zone |
| A certificate referenced by `certificate_id` | Never. Get it from wherever it was uploaded. |

The bundle is per zone. For a hostname with a dedicated certificate, install only
that hostname's certificate at its origin, or that origin trusts the zone's other
certificates too. `origin_trust_bundle_sources` lists what is in each bundle, in order.

## Outputs

| Output | What it shows |
|---|---|
| `origin_trust_bundles` | Zone key to the PEM bundle its origins must trust. Certificates only, never a private key. |
| `origin_trust_bundle_sources` | Zone key to what went into the bundle. `cloudflare_origin_pull_ca` means the zone runs on the default certificate. |
| `zone_level_enabled` | Zone key to whether the edge presents a certificate zone-wide. Says nothing about whether the origin checks it. |
| `certificates` | Certificate IDs, issuer, status and `expires_on`. Cloudflare does not renew an uploaded certificate. |
| `hostname_associations` | Zone key to hostname to the bound certificate ID and whether it is presented. |
| `zone_ids` | Zone key to resolved zone ID. |

## Guardrails

From the layer (`preflight.tf`, `variables.tf`):

| Message starts with | Fix |
|---|---|
| `origin_pulls has entries with no matching zone in var.zones` | Use a key that exists in `zones.tfvars`, or add the zone there first. |
| `These entries name a certificate that was not supplied` | Add that key to `TF_VAR_ORIGIN_PULL_CERTIFICATES` in `<account>-plan`, fix the spelling, or use `certificate_id` for a certificate uploaded outside Terraform. |
| `origin_pull_certificates holds certificates nothing refers to` | Remove the unused key from the secret (and revoke it if it was ever deployed), or fix a misspelt `certificate_key`. |
| `allow_shared_cloudflare_certificate is false, and these zones would run ... on the certificate Cloudflare presents by default` | Give each named zone a `certificate_key`. |
| `cloudflare_origin_pull_ca_certificate must be PEM` | Set it to a PEM starting `-----BEGIN CERTIFICATE-----`, or `null`. |
| Warning: `zone(s) run Authenticated Origin Pulls on the certificate Cloudflare presents by default` | Not a failure. Accept it, or upload a certificate of your own where the origin must know it is this account. |

From the module:

| Message starts with | Fix |
|---|---|
| `zone_certificate does not look like PEM` | Rebuild the secret with `jq -n --rawfile`. Headers, footers and line breaks must survive. |
| `These hostname_certificates entries do not look like PEM` | Same fix, for the named keys. |
| `hostnames contains the same hostname more than once` | `api` and `api.example.com` are the same hostname. Keep one entry. |
| `These hostnames do not belong to` | Use a single label (`api`), `@`, or a name ending in the zone's domain. Put other zones' hostnames under their own zone key. |
| `certificate_key does not match any entry in var.hostname_certificates` | Same as `These entries name a certificate that was not supplied`. |
| `These hostnames name no certificate` | Add `certificate_key` or `certificate_id`, or drop the entry to leave the hostname on the zone-level setting. |
| `A hostnames entry sets both certificate_key and certificate_id` | Keep one. |
| `hostnames[*].certificate_id must be a Cloudflare certificate identifier` | Use the ID as Cloudflare shows it: hexadecimal and hyphens. |
| `Each hostnames entry must set a non-empty hostname` | Fill in `hostname`. |

## Related

- [Turn on Authenticated Origin Pulls for a zone](Origin-Pulls-Turn-On-for-a-Zone)
- [Use a client certificate of your own](Origin-Pulls-Use-Your-Own-Certificate)
- [Give one hostname its own certificate](Origin-Pulls-Give-a-Hostname-Its-Own-Certificate)
- [Add a zone](Zones-Add-a-Zone)
- [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually)
- [Troubleshooting](Troubleshooting)
- Full reference: the "Authenticated Origin Pulls" section of `deployment/README.md`, and `VARIABLES_AND_SECRETS.md`
