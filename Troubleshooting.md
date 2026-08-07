# When it goes wrong

Almost everything below is a guardrail that fired before anything reached Cloudflare,
and the fix is in the message.

## CI failed

| Message | What happened |
|---|---|
| `terraform fmt` check failed | Formatting only. The log prints the exact diff, so apply it by hand. The official Terraform extension for VS Code will also format on save. |
| `Every account var file is claimed by at least one layer` | A new file in an account tree assigns a variable no layer declares, or splits variables across two layers. One variable belongs to one file. |
| `Nothing secret is tracked in git` | Something credential shaped appeared in a committed tfvars file. Remove it and use an environment secret. |

## The plan failed

### Zones and DNS

| Message | What happened |
|---|---|
| `zone_config has entries with no matching zone in var.zones` | A key in `dns.tfvars` that is not in `zones.tfvars`. Without the check that zone would deploy with no DNS records. |
| `Each zones entry must have a distinct domain_name` | One zone per domain per account. |
| `dns_records with proxied = true must use ttl = 1` | Remove the explicit TTL, or set `proxied = false`. |
| `Only A, AAAA and CNAME records can be proxied` | Set `proxied = false` on that record. |
| `dns_records contains duplicate type/name/content combinations` | Two records resolving to the same thing. Names are qualified, so `www` and `www.example.com` collide. |
| `BILLING: this run manages the Cloudflare rate plan for N zone(s)` | A warning, not an error. `manage_zone_subscriptions` is on, so the apply will change plans and billing. |

See [Add a zone](Zones-Add-a-Zone),
[Add or change a DNS record](DNS-Add-or-Change-a-DNS-Record),
[Set a zone's tier](Zones-Set-a-Zone-Tier).

### Tier 2 layers cannot find the zone

| Message | What happened |
|---|---|
| `failed to make http request` on `waf`, `load_balancing` or `r2` | The zone does not exist yet. Add the zone in its own pull request first. |
| `zone_key does not match any entry in var.zones` | A typo, or you added a policy for a zone you have not declared. Valid keys are listed in the error. |

See [the two-pull-request note](Zones-Add-a-Zone#use-two-pull-requests-if-the-zone-also-needs-waf-a-load-balancer-or-an-r2-custom-domain).

### WAF and bot traffic

| Message | What happened |
|---|---|
| `Unknown baseline rule name` | Misspelt catalogue entry. The error lists every valid name. |
| `A baseline WAF rule was selected without the input it depends on` | You asked for a rule whose list is empty. Fill in `waf_trusted_ip_ranges` or `waf_blocked_countries`. |
| `Two waf_policies entries target the same zone_key` | Cloudflare allows one ruleset per phase per zone. Merge the two policies. |
| `custom_block_rules[*].action must be one of` | Probably `skip`, which is not supported. |
| `must leave mitigation_timeout unset or 0` | A log-only rate limit takes no timeout. Delete the line. |
| `bot_traffic is configured on a zone below bot_traffic_min_tier` | The zone's `zone_tier` in `zones.tfvars` is below `pro`. Set the plan the zone is really on, or drop `bot_traffic` for that policy. |
| `bot_management sets fields the zone's tier does not support` | A plan-locked setting on too low a tier. The error names each field and the tier it needs. |
| `bot_management sets fight_mode = true alongside sbfm_*` | Bot Fight Mode and Super Bot Fight Mode are the same control at two plan levels. Set one. |
| `bot_traffic.category_overrides sets an empty category list` | An override with no categories would emit `in {}`, which Cloudflare rejects. Remove the behaviour instead. |

See [Add a WAF rule](WAF-Add-a-WAF-Rule),
[Control bot and AI crawler traffic](WAF-Control-Bot-and-AI-Crawler-Traffic).

### Load balancing

| Message | What happened |
|---|---|
| `A load balancer hostname is not inside the zone it references` | `lb_hostname` must sit under that zone's domain. |
| `pool_minimum_origins ... cannot exceed the number of origins` | The pool could never become healthy. Add origins or lower the minimum. |
| `health_check_timeout ... must be shorter than health_check_interval` | Probes would overlap. |

### R2

| Message | What happened |
|---|---|
| `These buckets ask for anonymous public access on their r2.dev URL` | The r2.dev domain serves every object to anyone. Use a `custom_domains` entry, or unlock `allow_public_r2_dev_domains` on its own pull request. |
| `These CORS rules allow every origin on the internet` | `allowed_origins = ["*"]`. List the origins that actually need access. |
| `These lifecycle rules delete objects with an empty prefix` | That is the whole bucket on a schedule, and R2 has no versioning. Scope it with a `prefix`. |
| `A lifecycle rule would delete objects that an object lock rule retains` | R2 accepts both and then refuses the deletion silently, so the storage is paid for forever. Narrow one of the two prefixes. |
| `A custom domain hostname is not inside the zone it references` | The hostname must sit under that zone's domain. |
| `Each lifecycle_rules[*] date must be a full RFC3339 timestamp` | `2027-01-01` is rejected by R2; write `2027-01-01T00:00:00Z`. |

See [Add an R2 bucket](R2-Add-a-Bucket).

### Access, governance and WAN

These layers have longer refusal lists that only make sense next to their
configuration, so they live on the task pages:

- [Dashboard access refusals](Account-Governance-Grant-Dashboard-Access#three-things-the-plan-will-refuse)
  — Super Administrator, email domains, orphan `member_keys`
- [Cloudflare Access refusals](Zero-Trust-Protect-an-Application-with-Access#what-the-plan-will-refuse)
  — `bypass`, team name changes, keys matching nothing, empty rule sets
- [Cloudflare WAN refusals](WAN-Connect-a-Site#what-the-plan-will-refuse)
  — single-tunnel prefixes, disabled health checks, default routes, public prefixes

### Pipeline and environments

| Message | What happened |
|---|---|
| `missing: secret CLOUDFLARE_API_TOKEN (environment ...)` | The environment for that account and layer does not exist yet, or has no token. Administration, not configuration. See [Platform administration](Platform-Administration). |

## The plan wants to destroy something

Stop and work out why before approving. Renaming a key in `zones.tfvars` is the usual
cause, because keys are identity, and renaming one destroys and recreates the
resource. For a zone that means losing every DNS record in it.

If you meant to rename rather than replace, the change is not a configuration edit
and needs somebody who can move Terraform state.

## The apply is stuck waiting

That is the approval gate. Open the run and approve the pending environment. If you
are not a listed reviewer, ask one.

## The apply ran but nothing works

Check the zone is `active` rather than `pending` in the Cloudflare dashboard. If it is
pending, the registrar is not delegating to Cloudflare yet. See
[delegate at your registrar](Zones-Add-a-Zone#then-delegate-at-your-registrar).

For an Access application specifically: check the DNS record for its hostname exists
and is **proxied**. An unproxied record bypasses Cloudflare entirely, so Access never
sees the request and the origin answers it directly - which looks exactly like Access
being switched off, because for that hostname it is.

For a new account member: the `member_statuses` output says `pending` until they
accept the Cloudflare invitation email.

For a Cloudflare WAN tunnel: a tunnel is half a tunnel until the customer device is
configured, and the health check is what tells you which half you have.

## Related

- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Run a workflow by hand](Pipeline-Run-a-Workflow-Manually)
