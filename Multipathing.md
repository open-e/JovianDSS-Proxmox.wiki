# Multipathing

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

## multipath.conf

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

