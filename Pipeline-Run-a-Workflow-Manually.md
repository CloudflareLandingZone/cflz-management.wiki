# Task: run the pipeline by hand

| | |
|---|---|
| **Product** | The pipeline |
| **Where** | GitHub Actions tab, then Run workflow |
| **Applies still gated** | Yes, the approval environment behaves exactly as on a merge |

Sometimes you want to plan or apply without a code change. Both workflows have a
manual trigger, under the Actions tab, then Run workflow.

| Input | Meaning |
|---|---|
| `account` | An account directory name, or `all` |
| `layer` | A layer directory name, or `all` |

A manual run has no diff to work from, so it selects everything the inputs allow.
`all` and `all` means the entire fleet across every account. Narrow it.

Reasons you might: confirming the fleet is in the state you expect after a Cloudflare
side change, or re-running one account after fixing its configuration.

## Related

- [How a change reaches Cloudflare](How-a-Change-Reaches-Cloudflare)
- [Troubleshooting](Troubleshooting)
- [Platform administration](Platform-Administration)
