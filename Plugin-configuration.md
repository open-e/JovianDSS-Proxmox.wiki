# Configuring

## Docs

Please visit [wiki](https://github.com/open-e/JovianDSS-Proxmox/wiki) for more information.
1. [Quick Start](https://github.com/open-e/JovianDSS-Proxmox/wiki/Quick-Start)
2. [JovianDSS recovery from a major storage failure](https://github.com/open-e/JovianDSS-Proxmox/wiki/JovianDSS-recovery-from-a-major-storage-failure)
3. [Connecting to JovianDSS Virtual IP's on Proxmox](https://github.com/open-e/JovianDSS-Proxmox/wiki/Network-configuration)


## Brief Proxmox VE Storage configuration intro

Proxmox VE’s storage subsystem is built around a plugin architecture.
And all cluster-wide storage plugin definitions live in a single file: `/etc/pve/storage.cfg`.
Where each storage `type` represents a plugin that implements a common interface so that the rest of the system can call uniformly.

```
<type>: <STORAGE_ID>
        <property> <value>
        <property> <value>
        <property>
        ...
```

`type` specifies the storage plugin (set this to joviandss).

`STORAGE_ID` names the storage pool as it appears in the Proxmox VE UI and CLI.

`property` and `value` are key-value pairs of property and its value 

The `type` of JovianDSS Proxmox plugin is `joviandss`

[More about ProxmoxVE storage configuration can be found here](https://pve.proxmox.com/wiki/Storage)

## Plugin properties

`/etc/pve/storage.cfg` 
Here is example of `storage pool` record:

```
joviandss: jdss-Pool-0
        pool_name Pool-0
        content images,rootdir
        debug 0
        multipath 0
        path /mnt/pve/jdss-Pool-0
        shared 1
        disable 0
        target_prefix iqn.2025-06.proxmox.pool-0
        user_name admin
        user_password admin
        ssl_cert_verify 0
        control_addresses 192.168.21.100
        control_port 82
        data_addresses 192.168.41.100
        data_port 3260
        thin_provisioning 1
        luns_per_target 8
        block_size 32K
        log_file /var/log/joviandss/joviandss.log
```

### pool_name

**Default**: Pool-0

**Type**: *string*

**Required**: `True`

The `pool_name` property specifies the target storage `pool` on the JovianDSS side.
It is case-sensitive and must exactly match an existing `pool` created via the JovianDSS GUI or CLI before plugin configuration.
If the specified `pool` does not exist, the plugin fails.

This property is foundational: all resources managed by the plugin (volumes, snapshots, iSCSI targets) are provisioned within the named `pool`.

Never create multiple storage `pool` records with the same `pool_name`, as doing so may cause race conditions and unpredictable behavior.

### content

**Default**: None

**Type**: *string*

**Required**: `True`

**Supported values**: `images` `rootdir`

Specifies the types of content stored on this backed. Since version 0.10.0, the joviandss plugin supports only two formats:

    images — VM disk images

    rootdir — container root-directory disks

### path

**Default**: None

**Type**: *string*

**Required**: `False`

The folder associated with the JovianDSS Proxmox plugin—intended to host disks and resources presented to the Proxmox VE system—remains unused.

Instead, the plugin attaches iSCSI block devices and creates multipath devices as needed; once a block device appears under `/dev/...` on the Proxmox node, the plugin registers it with the Proxmox VE storage subsystem.


### shared

**Default**: 0

**Type**: *int*

**Required**: `False`

The `shared` property is part of the [Proxmox VE storage system](https://pve.proxmox.com/wiki/Storage)—not the joviandss plugin—and indicates that volumes created on one node are accessible from other nodes.

It has no impact on the plugin’s operation, since all data (volumes and snapshots) resides on the JovianDSS storage from the start.

Its sole purpose is to inform the Proxmox cluster that VMs and containers can be migrated across nodes.

To enable the `shared` property, set it to `1`.

### multipath

**Default**: 0

**Type**: *int*

**Required**: `False`

After enabling multipathing with `multipath 1`, any volume attached thereafter is presented as a multipath device only on the node where Proxmox attaches it. During live migration, the device may briefly appear on both the source and target nodes, but Proxmox guarantees it won’t be attached to more than one node at a time outside of migration.

Changes to multipath or additions to [data_addresses](#data_addresses) take effect only after a full deactivate–activate cycle of the VM/container:
- VMs or containers started with `multipath 0` continue using direct iSCSI devices. To enable multipathing for a running VM/container, fully deactivate it (Full stop) and then start it again.
- VMs or containers started with `multipath 1` continue using multipath block devices. To disable multipathing, perform the same full deactivate–activate cycle, setting `multipath 0` before reactivation.
- Adding a new [data_address](#data_address) does not add paths to running multipath devices, and removing an existing [data_address](#data_address) does not remove paths from them. The VM/container must undergo the full deactivate–activate cycle for the multipath configuration to pick up any additions or removals in data_addresses.

The plugin interacts with multipath devices but does not configure the host’s multipath services.
Ensure the `multipathd` service is enabled on every node in a cluster and its configuration complies with the JovianDSS Proxmox plugin requirements.

### disabled

**Default**: 0

**Type**: *int*

**Required**: `False`

When set to 1, the storage entry remains in the cluster configuration but is effectively taken “offline”:
- Proxmox will skip mounting or activating that storage on any node.
- The storage no longer appears in individual node listings, though it stays visible under `Datacenter` → `Storage`.
- Backups, live-migrations, clones, snapshot jobs, replication tasks, etc., will all ignore this storage.
- Ideal for planned maintenance or testing: you can disable it temporarily without deleting the definition.
- Editing out (commenting) the 'storage pool' section risks having your configuration removed by the GUI or the API. Using disable preserves the entry and its metadata safely.


### user_name

**Default**: admin

**Type**: *string*

**Required**: `True`

The `user_name` property specifies the JovianDSS REST API user name the plugin uses for authentication and command execution.
Configure it in the JovianDSS web UI under the REST API settings. For details, see:
- [Quick Start: Enabling the REST API](https://github.com/open-e/JovianDSS-Proxmox/wiki/Quick-Start#enable-rest-api)
- [Advanced Metro HA Cluster Step-by-Step (2-rings)](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Advanced-Metro-High-Avability-Cluster-Step-by-Step-2rings.pdf)


### user_password

**Default**: None

**Type**: *string*

**Required**: `True`

The `user_password` property specifies the JovianDSS REST API password the plugin uses for authentication and command execution. Configure it in the JovianDSS web UI under the REST API settings. For details, see:
- [Quick Start: Enabling the REST API](https://github.com/open-e/JovianDSS-Proxmox/wiki/Quick-Start#enable-rest-api)
- [Advanced Metro HA Cluster Step-by-Step (2-rings)](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Advanced-Metro-High-Avability-Cluster-Step-by-Step-2rings.pdf)


### ssl_cert_verify

**Default**: `1`

**Type**: *int*

**Required**: `False`

Controls the strictness of SSL/TLS certificate verification for connections from Proxmox to JovianDSS.

By default, strict verification is enabled (`ssl_cert_verify 1`), ensuring only certificates the server considers secure are accepted.

To permit self-signed or otherwise `untrusted` certificates (commonly useful during initial evaluation), set `ssl_cert_verify 0`.


Check following JovianDSS guides:
- [Setting a custom HTTPS certificate](https://www.open-e.com/support-and-services/academy/video-tutorials/video/setting-a-custom-https-certificate/)
- [HTTPS certificate regeneration](https://kb.open-e.com/jdss-https-certificate-regeneration_3121.html)

### control_addresses

**Default**: None

**Type**: *string*

**Required**: `True`

A comma-separated list of IP addresses used to send REST requests to JovianDSS.
The plugin cycles through these addresses in round-robin fashion—retrying up to three times before giving up on a command.
If [data_addresses](#data_addresses) is not specified, the plugin falls back to using `control_addresses` for iSCSI data transfer.


### control_port

**Default**: 82

**Type**: *int*

**Required**: `False`

Specifies the TCP port used for REST commands to JovianDSS over all entries in [control_addresses](#controll_addresses).
JovianDSS accepts connections only over SSL/TLS; changing this port does not alter the protocol.


### data_addresses

**Default**: None

**Type**: *string*

**Required**: `False`

A comma-separated list of Virtual IP addresses used for iSCSI data transfer.
Assigning non-VIP addresses to the `data_addresse`s property causes VM/container startup to fail.

If data_addresses is not specified, the plugin falls back to using control_addresses.

VIPs must be preassigned to the specified JovianDSS `pool`; dedicated data addresses are strongly recommended.
For more information, see the [Networking](https://github.com/open-e/JovianDSS-Proxmox/wiki/Networking#plugin-networking) guide.


### data_port

**Default**: 3260

**Type**: *int*

**Required**: `False`

Specifies the TCP port for iSCSI data connections to all entries in [data_addresses](#data_addresses).
If not set, the default port 3260 is used.


| Option                     | Default value                     | Description                                                         |
|----------------------------|-----------------------------------|---------------------------------------------------------------------|
| `pool_name`                | Pool-0                            | Pool name that is going to be used. Must be created in \[1\]        |
| `content`                  | None                              | List content type that you expect JovianDSS to store. Supported values: images,rootdir |
| `path`                     | /mnt/proxmox-content-jdss-\<pool\_name\> | Location that would be used to mount proxmox dedicated volume |
| `shared`                   | 0                                 | Migrate flag, setting this flag indicate that plugin support VM and Container migration. It is recommended to enable this flag.|
| `multipath`                | 0                                 | Multipath flag, place 1 to enable                                   |
| `disabled`                 | 0                                 | Flag that instructs Proxmox not to use this storage. Setting this flag will not result in volume deactivation or unmounting |
| `user_name`                | admin                             | JovianDSS REST user name, must be set according to the settings in \[1\] |
| `user_password`            | admin                             | JovianDSS REST password \[2\], **should be changed** for security purposes 
| `ssl_cert_verify`          | 1                                 | Verify TLS/SSL certificates of JovianDSS |
| `control_addresses`        | None                              | Coma separated list of IP address of the JovianDSS, only addresses specified here would be used for multipathing, [check for more network related information](https://github.com/open-e/JovianDSS-Proxmox/wiki/Network-configuration)
| `control_port `            | 82                                | Rest port according to the settings in \[2\]                        |
| `data_addresses`           | None                              | Coma separated list of VIP\[3] addresses that will be used to send storage data over iscsi protocol. If none is given controll_addresses will be used. Only VIP addresses are alowed for iSCSI data transfer. Make sure that given addresses are being specified on specific JovianDSS Pool. |
| `data_port`                | 3260                              | iSCSI target port, 3260 is dafault for JovianDSS |
| `thin_provisioning`        | 0                                 | Create VM disk as thin. Default is False. |
| luns_per_target            | 8                                 | Maximum number of volumes that should be attached to a single iSCSI target. |
| `block_size`               | 16K                               | Block size for newly created volumes           |
| `debug`                    | 0                                 | Debugging flag, place 1 to enable                                    |  
| `log_file`                 | /var/log/joviandss/joviandss.log  | Path to log file                   | 

[1] [Can be created by going to JovianDSS Web interface/Storage](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Advanced-Metro-High-Avability-Cluster-Step-by-Step-2rings.pdf)

[2] Can be enabled by going to JovianDSS Web interface/System Settings/REST Access

[3] [Can be created by going to JovianDSS Web interface/Storage](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Advanced-Metro-High-Avability-Cluster-Step-by-Step-2rings.pdf)

[More info about Open-E JovianDSS](http://blog.open-e.com/?s=how+to)


### Multiple Pools

Plugin allows proxmox use multiple joviandss `Pool` at a same time.
To introduce new `Pool` to proxmox user have to duplicate storage section in `storage.cfg`.

Make sure that variables `pool_name`, `path` and `content_volume_name` are different.
Here is an example of presenting 2 pools `Pool-0` and `Pool-1` to `Proxmox` as 2 independent storage's `jdss-Pool-0` and `jdss-Pool-1` using `joviandss` plugin.


And here is 2 `config` files referenced in `storage.cfg` file above:

```
joviandss: jdss-Pool-0
        pool_name Pool-0
        content images,rootdir
        debug 0
        multipath 0
        path /mnt/pve/jdss-Pool-0
        shared 1
        disable 0
        target_prefix iqn.2025-06.proxmox.pool-0
        user_name admin
        user_password admin
        ssl_cert_verify 0
        control_addresses 192.168.20.100
        control_port 82
        data_addresses 192.168.40.100
        data_port 3260
        thin_provisioning 1
        block_size 32K
        log_file /var/log/joviandss/joviandss.pool-0.log

joviandss: jdss-Pool-1
        pool_name Pool-1
        content images,rootdir
        debug 0
        multipath 0
        path /mnt/pve/jdss-Pool-1
        shared 1
        disable 0
        target_prefix iqn.2025-06.proxmox.pool-1
        user_name admin
        user_password admin
        ssl_cert_verify 0
        control_addresses 192.168.21.100
        control_port 82
        data_addresses 192.168.41.100
        data_port 3260
        thin_provisioning 1
        block_size 32K
        log_file /var/log/joviandss/joviandss.pool-1.log
```




## Multipathing

In order to enable multipathing user should provide a set of modifications to `storage.cfg` and `multipath.conf`

For instance if user wants to enable multipathing on for storage `jdss-Pool-0` described in config files as:


`/etc/pve/storage.cfg`
```
joviandss: jdss-Pool-0
        pool_name Pool-0
        content images,rootdir
        debug 0
        multipath 0
        path /mnt/pve/jdss-Pool-0-lvm
        shared 1
        disable 0
        target_prefix iqn.2025-06.proxmox.pool-0
        user_name admin
        user_password admin
        ssl_cert_verify 0
        control_addresses 192.168.20.100
        control_port 82
        data_addresses 192.168.40.100
        data_port 3260
        thin_provisioning 1
        block_size 32K
        log_file /var/log/joviandss/joviandss.log
```


He should apply following changes:

### storage.cfg

Set `multipath` option to `1` and expand data addresses with additional pathways.
In the example below we expand original `data_addresses 192.168.40.100` with VIP `192.168.50.100`

`/etc/pve/storage.cfg`
```
joviandss: jdss-Pool-0
        pool_name Pool-0
        content images,rootdir
        debug 0
        multipath 1
        path /mnt/pve/jdss-Pool-0-lvm
        shared 1
        disable 0
        target_prefix iqn.2025-06.proxmox.pool-0
        user_name admin
        user_password admin
        ssl_cert_verify 0
        control_addresses 192.168.20.100,192.168.30.100
        control_port 82
        data_addresses 192.168.40.100,192.168.50.100
        data_port 3260
        thin_provisioning 1
        block_size 32K
        log_file /var/log/joviandss/joviandss.log
```



### multipath.conf

Make sure that multipath service is present 

```bash
apt install multipath-tools sg3-utils
```
Make sure that multipath service is running:
```bash
systemctl enable multipathd
systemctl start multipathd
systemctl status multipathd
```
Starting with version 0.9.7, the plugin uses the SCSI ID wwid to serve multipath volumes. Because of this, users should avoid blacklisting by wwid:

```
blacklist {
        wwid .*
}
```
The user must check their configuration and ensure that such a line is NOT present. If it is, it must be removed to allow the plugin to work properly with multipath volumes.

Also to avoid unnecessary volumes to be managed by multipath, it is recommended to `blacklist` by vendor. If user choose to do so, he also have to set exception for JovianDSS volumes.
Example of multipath blacklist and blacklist exception is provided below.

```
blacklist {
    device {
        vendor ".*"
    }
}

blacklist_exceptions {
    device {
        vendor "SCST_BIO"
    }
}
```




## Installing/Uninstalling

### Install from source 

Installation can be done by `make` inside source code folder

```bash
apt install python3-oslo.utils git
git clone https://github.com/open-e/JovianDSS-Proxmox.git
cd ./JovianDSS-Proxmox
make install
```

Removing proxmox plugin with `jdssc`
```bash
make uninstall
```
### Installation for `deb` package
Or by installing it from debian package

```bash
apt install ./open-e-joviandss-proxmox-plugin_0.10.0.deb
```

After installation  restart the Proxmox service.

```bash
systemctl restart pvedaemon
```
### Clustering

Plugin have to be installed and configured on all nodes in cluster.
