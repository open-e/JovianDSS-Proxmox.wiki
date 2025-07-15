# Multipathing

Multipathing is a technique that provides redundancy and load-balancing for block storage by presenting multiple physical I/O paths to the same logical device.

JovianDSS Proxmox plugin provides multipathing by presenting multiple iSCSI block devices as multipath device with the help of `multipathd`(Multipath daemon).
It is important to keep in mind that the plugin interacts with `multipath` devices but does not configure the host’s multipath services.
Installation and configuration of `multipathd` have to be done by Administrator as it is `critical` component of a cluster as incorrect configuration might lead to cluster malfunction or disruption in other services that was installed before and relaying on current `multipathd` configuration.

## Operation

Plugin service multipath block device to virtualization services of Proxmox VE cluster.
Its logic can be broken down in 2 parts: activation and deactivation:
### Activation
1. [Attaching volume through iSCSI according to configuration](https://github.com/open-e/JovianDSS-Proxmox/wiki/Networking#plugin-and-volume-data)
2. Identify SCSI id of a block device using `/lib/udev/scsi_id`
3. Add SCSI id to a multipath wwid file by: `multipath -a <SCSI id>`
4. Identify multipath block device located in `/dev/mapper` folder.
5. Record information on activated volume at `/etc/joviandss/state/<STORAGE_ID>/...`
6. Provide `path` of multipath block device to Proxmox Virtualization and Containerization Services

### Deactivation
1. Acquire information on activated volume from `/etc/joviandss/state/<STORAGE_ID>/...`
2. Remove SCSI id from multipath wwid file by: `multipath -r <SCSI id>`
3. Reload multipath devmap `multipath -r`
4. Flush (remove) the multipath map for SCSI id by: `multipath -f <SCSI id>`
5. Remove information record on the volume

## MultipathD

### Installing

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

### Configuring

Notice:
   Distribution of Proxmox VE 8.4.0 include `multipath-tools` of version `v0.9.4`.
   It is noticed that for this version multipath configuration file should be located at `/etc/multipath/conf.d` folder.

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















Ensure the `multipathd` service is enabled on every node in a cluster and its configuration complies with the JovianDSS Proxmox plugin requirements.

This means that 

After enabling multipathing with `multipath 1`, any volume attached thereafter is presented as a multipath device only on the node where Proxmox attaches it. During live migration, the device may briefly appear on both the source and target nodes, but Proxmox guarantees it won’t be attached to more than one node at a time outside of migration.

Changes to multipath or additions to [data_addresses](#data_addresses) take effect only after a full deactivate–activate cycle of the VM/container:
- VMs or containers started with `multipath 0` continue using direct iSCSI devices. To enable multipathing for a running VM/container, fully deactivate it (Full stop) and then start it again.
- VMs or containers started with `multipath 1` continue using multipath block devices. To disable multipathing, perform the same full deactivate–activate cycle, setting `multipath 0` before reactivation.
- Adding a new [data_address](#data_address) does not add paths to running multipath devices, and removing an existing [data_address](#data_address) does not remove paths from them. The VM/container must undergo the full deactivate–activate cycle for the multipath configuration to pick up any additions or removals in data_addresses.

The plugin interacts with multipath devices but does not configure the host’s multipath services.
Ensure the `multipathd` service is enabled on every node in a cluster and its configuration complies with the JovianDSS Proxmox plugin requirements.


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



