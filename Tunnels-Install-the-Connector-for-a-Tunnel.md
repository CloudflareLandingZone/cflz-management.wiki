# Task: install the connector for a tunnel

| | |
|---|---|
| **Product** | Cloudflare Tunnel (`cloudflared`) and Cloudflare Mesh nodes |
| **File you edit** | None for a tunnel. `tunnels.tfvars` only to adopt an existing Mesh node |
| **Layer** | `tunnels` (tier 3) |
| **Prerequisite** | The tunnel or node has been applied by the pipeline |
| **Who** | Somebody with Cloudflare dashboard or API access, and admin on the connector host |

The pipeline creates the tunnel. It does **not** give you its token, and it does not run `cloudflared`.
You fetch the token and install the connector yourself, after the apply.

## What Terraform gives you, and what it does not

| | Terraform | You |
|---|---|---|
| Tunnel, ID, ingress rules, DNS record | Creates them | |
| Tunnel secret | Sends none. Cloudflare generates one and never returns it | |
| Connector token | Never reads it. Not in state, outputs or the plan summary | Fetch it after the apply |
| `cloudflared` on the host | Nothing | Install and run it |
| Keeping the token safe | Nothing | Deliver it through a secret store |

This is on purpose. A credential in an output would end up in the plan and apply job logs.

## Steps for a `cloudflared` tunnel

1. **Wait for the apply to finish.** The tunnel's ID only exists after it.
2. **Find the tunnel ID.** Either:
   - read the `tunnels` output at the end of the apply job's log (`id` and `cname_target`), or
   - find the tunnel by its `name` in the Cloudflare dashboard.
3. **Fetch the token**, using one of:
   - the tunnel's page in the Cloudflare dashboard,
   - `cloudflared tunnel token <tunnel-id>`,
   - `GET /accounts/<account_id>/cfd_tunnel/<tunnel_id>/token` on the Cloudflare API.
4. **Put the token in a secret store** that the host can read. Do not commit it, paste it into a pull request or put it in a `.tfvars` file.
5. **Install and run `cloudflared` on the host** with that token. How depends on the host and whatever manages it. Follow Cloudflare's install instructions for its operating system.
6. **Check it connected.** The tunnel shows `inactive` until a connector runs. Check its status in the dashboard.

Anybody holding the token can run a connector for that tunnel. Treat it like a password.

## Redundancy

Run `cloudflared` with the **same token** on a second host. Cloudflare balances across connectors on one tunnel.
Do not create a second tunnel for the same hostname: the plan refuses it.

## When the token changes

A new token comes from a replaced tunnel. These plan a replacement:

- changing the tunnel's `name`,
- changing its `config_src`.

Every connector on the old tunnel disconnects. After the apply, repeat steps 2 to 6 on every host.
The DNS records follow the new tunnel ID automatically.

Read every plan for this layer for `must be replaced` on a tunnel before approving.

## Mesh nodes

A Mesh node is a host running the Cloudflare One Client headless, or the `cloudflare/mesh` container.
Its token works the same way: not in Terraform, fetched after the apply.

1. Find the node ID in the `mesh_nodes` output of the apply log, or in the dashboard by `name`.
2. Fetch the token from the dashboard, or `GET /accounts/<account_id>/warp_connector/<id>/token`.
3. Install the node with it. The failover method for `ha = true` (local VIPs or an AWS ENI) is set on the hosts or in the dashboard, not in this layer.

Changing a node's `name` or `ha` replaces it, with a new ID and token.

### Adopting a node made in the dashboard

Sometimes a node is made in the dashboard first, so its host can be installed before the pipeline runs.
The layer does not match it by name. Without an import it creates a **second** node with the same name, and nobody runs that one.

```hcl
mesh_nodes = {
  leeds_branch = {
    name = "leeds-branch-01"
  }
}

mesh_node_import_ids = {
  leeds_branch = "00000000-0000-0000-0000-000000000000"
}
```

1. List the existing node IDs. `deployment/layers/tunnels/imports.tf` has the API query.
2. Declare the node in `mesh_nodes` and map its key to the existing ID in `mesh_node_import_ids`.
3. Set `ha` to what the node already has. A node made in the dashboard may have it on.
4. Open the pull request. **Approve only a plan that shows the import and no replacement.** A different `name` is only a rename in place.
5. After the apply, you can remove the `mesh_node_import_ids` entry. It does nothing once the node is in state.

## What the plan will refuse

| Message starts with | Fix |
|---|---|
| `Every mesh_node_import_ids key must match an entry in mesh_nodes` | Declare the node in `mesh_nodes` with the same key. |
| `mesh_node_import_ids values must be Mesh node IDs` | Use the node's lower-case UUID from the dashboard or the API. |
| `Two mesh_nodes entries share a name` | Names are compared lower-cased and trimmed. |
| `The same ingress hostname appears in more than one tunnel` | Add a connector to the existing tunnel instead. |

## Related

- [Layer: tunnels](Layer-Tunnels)
- [Publish an internal app on a public hostname](Tunnels-Publish-an-Internal-App-on-a-Public-Hostname)
- [Route a private network to WARP clients](Tunnels-Route-a-Private-Network-to-WARP-Clients)
- [Troubleshooting](Troubleshooting)
