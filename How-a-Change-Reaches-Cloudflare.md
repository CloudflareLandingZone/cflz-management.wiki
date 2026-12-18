# How a change reaches Cloudflare

The delivery model every task on this wiki assumes.

```
edit a .tfvars file
        |
   open a pull request
        |
   CI: checks, plus an offline plan of the layers that can plan offline
        |                                           <- nothing has changed yet
   optional: run Terraform Plan by hand on your branch
        |
   review and merge                                 <- merging applies nothing
        |
   run Terraform Apply by hand, from main
        |
   it plans each tier, then pauses for approval     <- last chance to stop
        |
   you approve, Terraform applies that exact plan
```

## Six things worth knowing

1. **Merging does not apply.** `Terraform Apply` has no push trigger. Somebody runs it
   from the Actions tab after the merge.
2. **A plan changes nothing.** It reads your Cloudflare account and reports what would
   change. Nothing happens to a customer until somebody approves an apply.
3. **The apply uses the plan you approved.** It downloads the plan file from earlier in
   the same run. There is no `-auto-approve` in the repository. If state moved after
   the plan, Terraform rejects it as stale.
4. **The pull request gets no live plan.** `ci.yml` plans offline, with no token, and
   only the layers that make no Cloudflare read at plan time. For the rest, run
   `Terraform Plan` by hand if you want a preview.
5. **Manual runs cover what you ask for.** `Terraform Plan` and `Terraform Apply` run
   every pair the `account` and `layer` inputs allow. Both default to `all`, which is
   the whole fleet. Narrow them.
6. **There is no destroy button.** Removing a zone from configuration shows up as a
   destroy in a plan. Treat that with suspicion: it takes every DNS record in the zone
   with it.

## What you need

- Write access to the repository, and a browser.
- To approve an apply, you must be a reviewer on that layer's apply environment.

You do not need Terraform installed, a Cloudflare API token or the R2 state
credentials. Those live in GitHub, and only the pipeline can reach them.

A local checkout and an editor help for bigger changes. The GitHub web editor is fine
for a DNS record.

## The three tiers

`Terraform Apply` runs layers in three tiers. Each tier is planned only after the
previous tier has applied. Layers in the same tier run at the same time.

| Tier | Layers | Why here |
|---|---|---|
| 1 | [`account_governance`](Layer-Account-Governance) | Account permissions. Every later token is checked against what this applies, so it goes first and alone. |
| 2 | [`zones`](Layer-Zones), [`ai_gateway`](Layer-AI-Gateway), [`bulk_redirects`](Layer-Bulk-Redirects), [`d1`](Layer-D1), [`device_posture`](Layer-Device-Posture), [`devices`](Layer-Devices), [`gateway`](Layer-Gateway), [`lists`](Layer-Lists), [`turnstile`](Layer-Turnstile), [`wan`](Layer-WAN) | `zones` creates zones. The rest touch no zone. `lists` lands before `waf`, `device_posture` before `zerotrust` and `d1` before `workers`. |
| 3 | [`certificates`](Layer-Certificates), [`dns`](Layer-DNS), [`load_balancing`](Layer-Load-Balancing), [`logpush`](Layer-Logpush), [`notifications`](Layer-Notifications), [`origin_pulls`](Layer-Origin-Pulls), [`pages`](Layer-Pages), [`r2`](Layer-R2), [`rules`](Layer-Rules), [`tunnels`](Layer-Tunnels), [`waf`](Layer-WAF), [`workers`](Layer-Workers), [`zerotrust`](Layer-Zero-Trust) | They look a zone up with `data "cloudflare_zone"`, which fails until tier 2 has created it. `zerotrust` declares tier 3 itself, because Access applications are addressed by hostname. |

After the last tier, a `resource tags` job writes Cloudflare resource tags for the
layers that output them. It has no approval step of its own.

Because tiers run in order, one pull request can add a zone and its records, WAF
policy or other tier 3 config together. See
[Add a zone](Zones-Add-a-Zone#one-pull-request-is-enough). Only a manual
`Terraform Plan` of a tier 3 layer fails early, because the zone is not there yet.

## Where things live

You only ever edit files under `deployment/accounts/<account>/`.

Everything under `deployment/layers/`, and the modules in their own
`terraform-cloudflare-lz-*` repositories, is the engine. If you find yourself editing
a `.tf` file to configure a customer, stop: that change belongs upstream. See
[CONTRIBUTING.md](https://github.com/CloudflareLandingZone/cflz-management/blob/main/CONTRIBUTING.md).

## Which file goes to which layer

The pipeline routes a file by the top-level variables it assigns, not by its name.
`.github/scripts/tf-varfiles.sh` does this. A file reaches a layer when that layer
declares every variable the file assigns.

These are the files in `deployment/accounts/account_a/`.

| File | Assigns | Read by |
|---|---|---|
| `account.tfvars` | `cloudflare_account_id` | Every layer |
| `zones.tfvars` | `zones` | [`zones`](Layer-Zones), and every layer that looks a zone up by key: `bulk_redirects`, `certificates`, `dns`, `load_balancing`, `logpush`, `notifications`, `origin_pulls`, `pages`, `r2`, `rules`, `tunnels`, `waf`, `workers` |
| `zone_config.tfvars` | `zone_config` | [`zones`](Layer-Zones): zone settings, TLS posture, bot management, DNSSEC |
| `tags.tfvars` | `resource_tags` | [`zones`](Layer-Zones), [`zerotrust`](Layer-Zero-Trust), [`r2`](Layer-R2), [`workers`](Layer-Workers), [`d1`](Layer-D1) |
| `d1.tfvars` | `d1_databases` | [`d1`](Layer-D1), and [`workers`](Layer-Workers) to find a database by name |
| `account_governance.tfvars` | `account_members`, `user_groups` | [`account_governance`](Layer-Account-Governance) |
| `ai_gateway.tfvars` | `ai_gateways` | [`ai_gateway`](Layer-AI-Gateway) |
| `bulk_redirects.tfvars` | `bulk_redirect_lists`, `bulk_redirect_rules` | [`bulk_redirects`](Layer-Bulk-Redirects) |
| `certificates.tfvars` | `certificates` | [`certificates`](Layer-Certificates) |
| `device_posture.tfvars` | `device_posture_rules` | [`device_posture`](Layer-Device-Posture) |
| `devices.tfvars` | `device_settings`, `device_default_profile`, `device_custom_profiles` | [`devices`](Layer-Devices) |
| `dns.tfvars` | `dns_config` | [`dns`](Layer-DNS) |
| `gateway.tfvars` | `gateway_policies`, `gateway_lists` and the other `gateway_*` inputs | [`gateway`](Layer-Gateway) |
| `lists.tfvars` | `account_lists` | [`lists`](Layer-Lists) |
| `load_balancing.tfvars` | `load_balancers` | [`load_balancing`](Layer-Load-Balancing) |
| `logpush.tfvars` | `logpush_jobs` | [`logpush`](Layer-Logpush) |
| `notifications.tfvars` | `notification_policies`, `notification_webhooks` | [`notifications`](Layer-Notifications) |
| `origin_pulls.tfvars` | `origin_pulls` | [`origin_pulls`](Layer-Origin-Pulls) |
| `pages.tfvars` | `pages_projects` | [`pages`](Layer-Pages) |
| `r2.tfvars` | `r2_buckets` | [`r2`](Layer-R2) |
| `rules.tfvars` | `rule_policies` | [`rules`](Layer-Rules) |
| `tunnels.tfvars` | `cloudflare_tunnels`, `tunnel_routes`, `tunnel_virtual_networks`, `mesh_nodes` | [`tunnels`](Layer-Tunnels) |
| `turnstile.tfvars` | `turnstile_widgets` | [`turnstile`](Layer-Turnstile) |
| `waf.tfvars` | `waf_policies`, `waf_trusted_ip_ranges`, `waf_blocked_countries` | [`waf`](Layer-WAF) |
| `wan.tfvars` | `wan_gre_tunnels`, `wan_ipsec_tunnels`, `wan_static_routes` | [`wan`](Layer-WAN) |
| `workers.tfvars` | `worker_scripts`, `kv_namespaces`, `queues` | [`workers`](Layer-Workers) |
| `zerotrust.tfvars` | `access_applications`, `access_policies`, `access_groups`, `identity_providers`, `service_tokens`, `zero_trust_team_name`, `zero_trust_organization_name` | [`zerotrust`](Layer-Zero-Trust) |

Four rules follow from routing by variable:

- **One file, one layer's variables.** A file that assigns variables from two layers
  stops the run with `assigns variables from more than one layer`. Split it.
- **One variable, one file.** Two files that assign the same variable stop the run
  with `<variable> is assigned in both <file> and <file>, both passed to <layer>`.
  Terraform would keep only the last file's value. Move the variable into one file.
- **A file no layer claims fails CI.** The `config guards` job reports
  `no layer declares the variables in <file>`.
- **A file that assigns nothing is skipped.** A fully commented-out file is a template,
  not an error.

The `config guards` job checks the first two rules for every account and layer on
every pull request, so the error shows up there, not at apply time. A layer's own
`defaults.auto.tfvars` is not part of the check: an account file is meant to
override a platform default.

An older account may still have a `dns.tfvars` that assigns `zone_config`. The `zones`
layer reads that file, not `dns`. If the account also has a `zone_config.tfvars`, the
two files clash on `zone_config` and the run stops. See
[Layer: DNS](Layer-DNS#which-layer-reads-dnstfvars).

## Adopting what already exists

Some layers can adopt resources made in the dashboard instead of creating a second
copy. You list them in the account's own file for that layer, never in the layer's
`imports.tf`, because every account runs the same layer code.

| File | Variable | What it adopts |
|---|---|---|
| `ai_gateway.tfvars` | `ai_gateway_import_keys`, `ai_gateway_route_import_ids` | Gateways and their dynamic routes |
| `devices.tfvars` | `device_custom_profile_import_ids` | Custom device profiles |
| `gateway.tfvars` | `gateway_policy_import_ids` | Gateway policies, keyed by policy `name` |
| `notifications.tfvars` | `notification_policy_import_ids`, `notification_webhook_import_ids` | Notification policies and webhooks |
| `pages.tfvars` | `pages_project_import_keys`, `pages_domain_import_hostnames`, `pages_dns_record_import_ids` | Pages projects, their custom domains and the domains' CNAMEs |
| `turnstile.tfvars` | `turnstile_widget_import_ids` | Turnstile widgets |

For example, in `turnstile.tfvars`:

```hcl
turnstile_widget_import_ids = {
  primary = "0x4AAAAAAA0000000000000"
}
```

The key must already be in `turnstile_widgets`. The import happens in the normal
plan and apply. An entry does nothing once the resource is in state, so remove it
after the apply that adopted it. Each layer page has the details, and
[Adopt Turnstile widgets that already exist](Turnstile-Adopt-Existing-Widgets) walks
through one end to end.

Two imports need no list. The `gateway` layer adopts the account's Gateway settings
whenever `gateway_settings` is set, and the `devices` layer adopts the default device
profile whenever `device_default_profile` is set.

## Related

- [Your first change, start to finish](Your-First-Change)
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
- [Platform administration](Platform-Administration)
- [Troubleshooting](Troubleshooting)
