# Multipathing

Multipathing provides redundancy and load balancing for block storage by exposing multiple physical I/O paths to a single logical device.

The JovianDSS Proxmox plugin leverages this by aggregating multiple iSCSI sessions into a single device mapper entry via the host’s multipathd (multipath daemon).

The plugin itself adds and removes SCSI IDs from the kernel’s multipath subsystem and returns the resulting `/dev/mapper/…` path to Proxmox VE. 

It does not install or configure multipathd; that daemon must be provisioned and tuned externally.

Because multipathd is critical to cluster stability and to any services already relying on its configuration, its installation and configuration fall under the administrator’s purview.

## Operation

The plugin presents multipath block devices to the Proxmox VE virtualization and container services. Its workflow comprises two phases: Activation and Deactivation.

### Activation
1. iSCSI Attachment

    The plugin issues REST calls and iSCSI login to present the target volume on the host.

2. SCSI ID Retrieval
    The plugin invokes the `/lib/udev/scsi_id` utility on the new device node to obtain its unique SCSI identifier.

3. Multipath Enrollment
    The retrieved SCSI ID is added to the multipath configuration, causing the kernel’s multipath subsystem to recognize the device.

4. Device Mapping
    A corresponding `/dev/mapper/<mpath_name>` path is created for the multipath device.

5. State Persistence
    Attachment details (storage-ID, volume-ID, SCSI ID, and mapper path) are serialized into a JSON file under `/etc/joviandss/state/<STORAGE_ID>/...`

6.PATH Response
    Plugin returns `path` `/dev/mapper/<mpath_name>` of the block device for consumption.


### Deactivation

1. State Lookup
    The plugin reads the stored JSON record to retrieve the SCSI ID and mapper path for the volume.

2. Multipath Removal
    The SCSI ID is deregistered from the multipath configuration, and the kernel’s multipath maps are reloaded.

3. Device Flush
    The multipath map associated with the SCSI ID is flushed, removing the /dev/mapper entry.

4. State Cleanup
    The corresponding JSON state file under `/etc/joviandss/state/<STORAGE_ID>/...` is deleted.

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



