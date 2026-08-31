JovianDSS Proxmox plugin can be installed with the `install.pl` script, which
simplifies installation and removal of the plugin across Proxmox VE clusters.

## Installation

By default `install.pl` will check and install the latest JovianDSS Proxmox plugin release on the
node that is running it:

```bash
curl -fsSL https://raw.githubusercontent.com/open-e/JovianDSS-Proxmox/main/install.pl | perl -
```

Cluster-wide installation can be done by:

```bash
curl -fsSL https://raw.githubusercontent.com/open-e/JovianDSS-Proxmox/main/install.pl | perl - --all-nodes
```

It is recommended to restart the `pvedaemon`, `pvestatd`, `pveproxy`, `pve-ha-lrm` and `pve-ha-crm` services on every Proxmox server where the plugin was installed.
Automatic restart can be done by adding the `--restart` argument:

```bash
curl -fsSL https://raw.githubusercontent.com/open-e/JovianDSS-Proxmox/main/install.pl | perl - --all-nodes --restart
```

But it is **IMPORTANT** to remember that the `install.pl` script with `--restart` should **NOT** be called from
the Proxmox Web UI as `--restart` will restart the shell interfaces provided by the Proxmox Web UI.

The recommended multipath configuration file `open-e-joviandss.conf` is automatically installed to `/etc/multipath/conf.d/` as part of the plugin package.

## Removal

Removal of the JovianDSS Proxmox plugin can be done in the same manner as installation:

```bash
# this node only
curl -fsSL https://raw.githubusercontent.com/open-e/JovianDSS-Proxmox/main/install.pl | perl - --remove

# all nodes in the cluster
curl -fsSL https://raw.githubusercontent.com/open-e/JovianDSS-Proxmox/main/install.pl | perl - --remove --all-nodes
```

## Options

- `--pre`

**Default**: `stable`

Install the latest pre-release instead of the latest stable release. Use this flag to test new features before they are officially released.

- `--version`

**Default**: None

Install a specific release tag instead of the latest version. Specify the exact GitHub release tag (e.g., `v0.10.8-2`).

- `--restart`

**Default**: `False`

Automatically restart the affected Proxmox VE services after installation or removal (see [Installation](#installation) for the list). Must **not** be used from the Proxmox Web UI shell.

- `--allow-downgrades`  

**Default**: `False`

Allow installing older package versions. By default, apt prevents downgrading packages as it can cause compatibility issues. Use this flag when you need to roll back to a previous version.

**Warning**: Downgrading packages can cause configuration incompatibilities or data issues. Ensure you have backups before downgrading.

- `--all-nodes`

**Default**: `False`

Install or remove the plugin on all cluster nodes instead of just the local node. The script automatically discovers cluster node IPs from cluster membership information.

Node discovery methods (in order of preference):
1. `/etc/pve/.members` file
2. `PVE::Cluster::get_members()` API
3. `pvecm nodes` command output

### Other options

- `--remove` — remove the plugin instead of installing it (combine with `--all-nodes` for the whole cluster)
- `--sudo` — use sudo for commands when not running as root
- `--dry-run` — show what would be done without executing any commands
- `--reinstall` — pass apt's `--reinstall` flag to force reinstallation of an already-installed package
- `--assume-yes` — answer "yes" to all prompts (non-interactive mode for automation and CI/CD)
- `--verbose`, `-v` — show detailed output
- `--help`, `-h` — show usage information

## Verification

Check installed version:
```bash
dpkg-query -W -f='${Version}\n' open-e-joviandss-proxmox-plugin
```

Verify cluster installation:
```bash
# Run on each node
pvesm status
```

## Next Steps

After successful installation:

1. **Configure Storage**: Follow the [iSCSI Quick Start](Quick-Start-iSCSI) or [NFS Quick Start](Quick-Start-NFS) to configure storage
2. **Network Setup**: Review [Networking](Networking) for optimal network configuration
3. **Multipath Setup**: See [Multipathing](Multipathing) for advanced multipath configuration
