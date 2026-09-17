# NFS plugin networking

## Plugin and volume data

The JovianDSS NFS plugin connects Proxmox VE to an existing JovianDSS NAS volume (dataset). VM and container disks are stored as files on its NFS share. The plugin uses the JovianDSS REST API for storage identity checks and snapshot operations.

These two types of traffic can use separate networks:

| Traffic | Destination | Purpose |
|---|---|---|
| NFS data | `server` | Mount the share and read or write guest disk files |
| REST control | `control_addresses` | Query the pool and manage snapshots, temporary clones, and shares |

Every Proxmox VE node that uses the storage needs access to both destinations. REST credentials authenticate API requests; access to the NFS share is controlled by the share's NFS permissions.

### How it works

#### Configuration

1. Create a JovianDSS pool and a NAS volume, and export the NAS volume over NFS. The export must refer to the dataset itself, in the form `/Pools/<pool>/<dataset>`; the plugin derives the pool and dataset names from this path.
2. Set [server](Plugin-configuration-NFS#server) to the address used for NFS data traffic.
3. Set [export](Plugin-configuration-NFS#export) to the NFS export path and [path](Plugin-configuration-NFS#path) to its local mount point on Proxmox VE.
4. Set [control_addresses](Plugin-configuration-NFS#control_addresses) to a comma-separated list of addresses for REST API requests. [control_port](Plugin-configuration-NFS#control_port) defaults to `82`.
5. Configure [user_name](Plugin-configuration-NFS#user_name) and [user_password](Plugin-configuration-NFS#user_password) for REST API access.

The NFS destination is always `server`. When `control_addresses` is omitted, REST requests use `data_addresses` if it is set, or `server` otherwise:

```text
NFS data:      server
REST control: control_addresses → data_addresses → server
              (use the first configured property)
```

The arrows describe configuration fallback, not failover between these properties after a request fails. If `control_addresses` is set, REST retries use that list; they do not switch to `server`.

> **Note:** `data_addresses` does not create additional NFS connections or alternate mount destinations. The NFS plugin does not expose the iSCSI plugin's `multipath` setting. In a configuration with a separate REST address, leave `data_addresses` unset.

#### Operation

When Proxmox VE activates the storage, the plugin mounts `<server>:<export>` at `path`. If the correct share is already mounted there, it reuses the mount. If another resource occupies the mount point, activation fails.

For example, this storage configuration:

```ini
joviandss-nfs: jdss-nfs-Pool-2
        server 192.168.29.102
        export /Pools/Pool-2/data2
        path /mnt/pve/jdss-nfs-Pool-2
        control_addresses 192.168.28.102
        control_port 82
        user_name admin
        content images,rootdir
        shared 1
```

results in a mount equivalent to:

```bash
mount -t nfs 192.168.29.102:/Pools/Pool-2/data2 /mnt/pve/jdss-nfs-Pool-2
```

This command illustrates what the plugin does; normal storage activation manages the mount for you. If `options` is configured, the plugin passes it to `mount` with `-o`.

The REST password is stored separately in `/etc/pve/priv/storage/joviandss-nfs/jdss-nfs-Pool-2.pw`. Set it using `pvesm add` or `pvesm set`, as described in the [NFS Quick Start](Quick-Start-NFS#configuration).

Guest disk I/O flows through the NFS mount. Taking a snapshot sends a REST request to create a dataset snapshot. During rollback, the plugin:

1. Uses REST to publish a clone of the dataset snapshot as a temporary NFS share.
2. Mounts that temporary share through the same `server` address, under the storage's `private/mounts/` directory.
3. Copies the selected disk file from the snapshot to the active disk file over NFS.
4. Unmounts the temporary share and uses REST to remove the temporary share and clone.

Rollback therefore needs both working REST access and NFS access to the temporary share. The temporary share inherits selected NFS settings from the original export, including its client access list; it does not inherit write access. Ensure the original export permits all Proxmox VE nodes that may perform snapshot operations.

## JovianDSS VIPs and high availability

For a JovianDSS HA deployment, use pool virtual IP addresses (VIPs) for both `server` and `control_addresses`. This keeps the configured destinations associated with the pool when it moves between JovianDSS nodes. REST credentials must be consistent across the JovianDSS nodes serving that pool.

Assign the VIPs to the pool before configuring the plugin. The plugin does not create VIPs or configure network routes. See [Adding a VIP to a JovianDSS pool](Networking#joviandss-vips) for the illustrated procedure.

Using a VIP avoids changing the NFS server address after a pool failover. Recovery still depends on the JovianDSS HA configuration, network reachability, and NFS client behavior; a VIP alone does not guarantee uninterrupted I/O.

The `shared 1` setting tells Proxmox VE that other nodes can access the same storage. It does not configure NFS permissions, networking, or JovianDSS failover.

## Example

Consider a three-node Proxmox VE cluster and a JovianDSS HA pair connected to two networks:

| Network | Subnet | Pool-2 VIP | Purpose |
|---|---|---|---|
| Management | `192.168.28.0/24` | `192.168.28.102` | REST API requests |
| Storage | `192.168.29.0/24` | `192.168.29.102` | NFS data |

On the first Proxmox VE node, the interfaces are:

- `vmbr0`: `192.168.28.11/24`, connected to the management network.
- `ens224`: `192.168.29.11/24`, connected to the storage network.

The other nodes use their own addresses on both subnets, for example `.12` and `.13`. The NAS volume `data2` on `Pool-2` is exported as `/Pools/Pool-2/data2`, with NFS access granted to the Proxmox VE nodes' storage-network addresses.

Use the storage record shown in [Operation](#operation). REST traffic goes to `192.168.28.102:82`, while the share is mounted from `192.168.29.102`. Both destinations are on directly connected subnets in this example.

For routed networks, configure routes and return routes appropriate to your topology. Check the source address selected on each Proxmox VE node; it must match the client addresses permitted by the NFS export.

### Verify connectivity

Run these checks on every Proxmox VE node that uses the storage:

```bash
ip route get 192.168.28.102
ip route get 192.168.29.102
ping -c 5 192.168.28.102
ping -c 5 192.168.29.102
```

The route output shows the selected interface and source address. A successful ping confirms IP reachability, but does not verify REST authentication or NFS access.

To check the configured REST HTTPS endpoint without sending credentials:

```bash
curl --connect-timeout 5 --max-time 10 --output /dev/null --write-out 'HTTP %{http_code}\n' https://192.168.28.102:82/
```

An HTTP response, including an authentication error or a response for an unknown path, confirms that the HTTPS service responded. It does not verify the plugin's REST credentials. A certificate error indicates a trust or identity problem that must be resolved for certificate verification to succeed. The plugin's `ssl_cert_verify` setting does not change how this separate `curl` command verifies certificates.

### Verify NFS access

For the default connection check, the plugin lists the server's exports:

```bash
showmount --no-headers --exports 192.168.29.102
```

Confirm that `/Pools/Pool-2/data2` is exported and that its client permissions cover every node using the storage. Listing an export does not prove that the client can mount it or write to it.

After Proxmox VE has activated the storage, inspect the actual mount:

```bash
pvesm status
findmnt -M /mnt/pve/jdss-nfs-Pool-2 -o SOURCE,TARGET,FSTYPE,OPTIONS
```

Check that the source is `192.168.29.102:/Pools/Pool-2/data2`. The mount options show the negotiated NFS version and transport.

### NFS versions and service access

The plugin passes NFS mount options through to the host's NFS client. When no version is specified, the mount command negotiates with the server. Set `vers=` only to a version supported by your JovianDSS appliance.

The plugin changes its reachability check when `options` explicitly includes `vers=4` or a version beginning with `4`:

- Without an explicit NFSv4 option, it uses `showmount --exports`.
- With an explicit NFSv4 option, it uses `rpcinfo` for NFS version 4. If that probe fails, it attempts a TCP connection to port `2049`, or to the port specified by the `port=` mount option.

For example, to reproduce the IPv4 NFSv4 RPC probe:

```bash
rpcinfo -T tcp 192.168.29.102 nfs 4
```

A successful TCP probe only confirms that a port is reachable; it does not confirm export permissions or successful mounting. Permit the NFS and RPC services required by your appliance, protocol version, and these checks through intervening firewalls. `control_port` changes only the REST destination port; it does not configure NFS services.

## Troubleshooting

| Symptom | What to check |
|---|---|
| NFS share cannot be mounted | Route and source address to `server`, export path, client permissions, and NFS/RPC service access |
| Disk access works but snapshot operations fail | REST address selection, `control_port`, credentials, certificate verification, and whether `export` identifies the dataset itself |
| Snapshot creation works but rollback cannot mount its temporary share | NFS access through `server`, inherited export permissions, and mount options used for the temporary share |
| Adding `data_addresses` does not change NFS traffic | NFS mounts use `server`; `data_addresses` only participates in REST address fallback |
| Storage becomes unreachable after a JovianDSS failover | Pool VIP availability, routes from every Proxmox VE node, NFS service recovery, and REST credentials on the active JovianDSS node |
| Storage activation reports another resource at `path` | Inspect the existing mount with `findmnt`; resolve the conflict during maintenance before retrying |

The NFS plugin marks `server`, `export`, and `path` as fixed properties. Plan these values when creating the storage; changing `data_addresses` is not a way to move an existing NFS mount to another server.

For detailed plugin logs, see [Gathering Logs](Quick-Start-NFS#gathering-logs).

## See also

- [NFS Quick Start](Quick-Start-NFS)
- [NFS plugin configuration](Plugin-configuration-NFS)
- [iSCSI plugin networking](Networking)
