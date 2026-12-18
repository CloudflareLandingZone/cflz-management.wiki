# Task: change zone settings or TLS

| | |
|---|---|
| **Product** | Cloudflare zone settings, edge TLS |
| **File you edit** | `deployment/accounts/<account>/zone_config.tfvars` |
| **Layer** | `zones` (tier 2) |
| **Prerequisite** | The zone already exists in `zones.tfvars` |

Add or change the zone's entry in `zone_config.tfvars`, under its key from
`zones.tfvars`. Set only what differs from the platform defaults.

```hcl
zone_config = {
  primary = {
    ssl_mode         = "full"
    min_tls_version  = "1.2"
    tls_1_3          = "on"
    always_use_https = "on"

    zone_settings = {
      security_level = "high"
    }
  }
}
```

## The platform defaults

A zone with no entry, or an entry that leaves a field out, gets these.

| Field | Default | Accepts |
|---|---|---|
| `ssl_mode` | `"strict"` | `off`, `flexible`, `full`, `strict` |
| `min_tls_version` | `"1.2"` | `1.0`, `1.1`, `1.2`, `1.3` |
| `tls_1_3` | `"on"` | `on`, `off`, `zrt` |
| `always_use_https` | `"on"` | `on`, `off` |
| `zone_settings` | `{ security_level = "medium" }` | Any string-valued setting ID |

The defaults are the secure posture. Lowering one for a zone is a security decision,
so say why in the pull request.

## TLS fields

- **`ssl_mode`** is the encryption mode between Cloudflare and your origin. `strict` needs a valid certificate on the origin.
- **`min_tls_version`** is the oldest TLS a visitor may use. Write it as a string: `"1.2"`.
- **`tls_1_3 = "zrt"`** adds 0-RTT, which makes early data replayable. Use it only if every endpoint is safe to repeat.
- **`always_use_https`** redirects plain HTTP to HTTPS. Use `"on"` or `"off"`, not `true` or `false`.

To change SSL mode for one hostname rather than the whole zone, use a Configuration
Rule in the `rules` layer. See [Layer: Rules](Layer-Rules).

## Other zone settings

Put any other setting in `zone_settings` as `setting_id = "value"`.

- **Never directly on the zone.** `security_level = "high"` next to `ssl_mode` is not part of the input's type. Terraform drops it without an error, and nothing changes.
- **Strings only.** A setting that takes a number or an object cannot go here.
- **Your keys merge over the platform default.** You do not need to repeat `security_level` unless you change it.
- **The TLS fields always win.** An `ssl` key here is overruled by `ssl_mode`.
- **Each key is one resource per zone.** It adds one API read per zone to every plan, so set only what you need to enforce.
- **`dnssec` is not a setting.** Use the `dnssec` field. See [Turn on DNSSEC](Zones-Turn-On-DNSSEC).

## Steps

1. Open `zone_config.tfvars` for the account. Create it if the account has none.
2. Add or change the zone's entry, using its key from `zones.tfvars`.
3. Open a pull request. CI plans the `zones` layer offline and checks every value.
4. Merge, then run `Terraform Apply` for the account. See [Run the pipeline by hand](Pipeline-Run-a-Workflow-Manually).
5. In the plan, expect an update to `cloudflare_zone_setting` for each value you changed, and a create for each new key. Approve.

If the account has no `zone_config.tfvars` and its `dns.tfvars` assigns `zone_config`,
edit that instead. Do not create a second file that assigns `zone_config`: two files
do not merge, so the pipeline and CI's `config guards` job stop with
`zone_config is assigned in both`.

## Removing a setting does not undo it

Zone settings have no delete at Cloudflare. Taking a key out of `zone_settings`
plans a destroy, which only drops it from state. The value stays live on the zone.

To change a value back, set it to the value you want. Then remove it later, if you no
longer want Terraform to enforce it.

Removing a TLS field is different. The zone falls back to the platform default, and
the plan shows that as an update.

## Pausing a zone

`paused = true` stops Cloudflare proxying for the whole zone. Set it back to `false`,
or remove it, to resume.

## What the plan will refuse

| Message | Fix |
|---|---|
| `zone_config has entries with no matching zone in var.zones` | The key is not in `zones.tfvars`. Fix the typo. |
| `ssl_mode must be one of: off, flexible, full, strict.` | Use one of those. |
| `min_tls_version must be one of: 1.0, 1.1, 1.2, 1.3.` | Use one of those, as a string. |
| `tls_1_3 must be one of: on, off, zrt` | Use one of those. |
| `always_use_https must be one of: on, off.` | Use `"on"` or `"off"`. |
| `zone_type must be one of: full, partial, secondary, internal.` | Use one of those. |
| `zone_settings must not contain empty setting IDs or empty values.` | Remove the empty entry. |
| `zone_settings must not contain "dnssec"` | Use `dnssec = true` on the zone instead. |
| `assigns variables from more than one layer` | A file mixes inputs from two layers. Keep `zone_config` in `zone_config.tfvars` and `dns_config` in `dns.tfvars`. |
| `zone_config is assigned in both` ... `Terraform keeps only the last one. Assign each variable in one file.` | Two account files assign `zone_config`. Keep one: on an older account, that is `dns.tfvars`. |

An unknown setting ID, or a value Cloudflare does not accept, is not caught by the
plan. It fails at apply with a Cloudflare error. Check the setting ID in the
[`cloudflare_zone_setting` docs](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/zone_setting)
before you add it.

## Related

- [Layer: Zones](Layer-Zones)
- [Turn on DNSSEC](Zones-Turn-On-DNSSEC)
- [Set a zone's tier](Zones-Set-a-Zone-Tier)
- [Troubleshooting](Troubleshooting)
