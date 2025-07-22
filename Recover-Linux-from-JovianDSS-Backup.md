JovianDSS provide volume back up feature.

This guide describe how to use it in example of 2 JovianDSS nodes source and destination.

Current settup example is an expansion of settup introduced in [Networking article](https://github.com/open-e/JovianDSS-Proxmox/wiki/Networking)

## Environment

1. *Net1* 172.28.0.0/16 Management/Internet connection
2. *Net2* 172.29.0.0/16 Data network
2. *Net2* 172.30.0.0/16 Data network

![backup-3-nodes-1](https://github.com/user-attachments/assets/6df00977-2cc2-422f-849b-c53f1ba9ae59)

### JovianDSS

Two JovianDSS storage nodes with *Failover* enabled, and `Pool-2` has three virtual IP addresses assigned:

- VIP0 192.168.28.102 associated with physical interfaces connected to *Net1* 172.28.0.0/16
- VIP1 192.168.29.102 associated with physical interfaces connected to *Net2* 172.29.0.0/16
- VIP2 192.168.30.102 associated with physical interfaces connected to *Net3* 172.30.0.0/16

![vips-3-pool2-2](https://github.com/user-attachments/assets/5adf1cf0-fe59-456f-ab74-0170e194069b)

Single JovianDSS backup node with `Pool-1-backup` has three virtual IP addresses assigned:

- VIP0 192.168.28.101 associated with physical interfaces connected to *Net1* 172.28.0.0/16
- VIP1 192.168.29.101 associated with physical interfaces connected to *Net2* 172.29.0.0/16
- VIP2 192.168.30.101 associated with physical interfaces connected to *Net3* 172.30.0.0/16

![vips-3-pool-1-backup](https://github.com/user-attachments/assets/b067e81c-a15a-49a0-bbcf-d6250db015b0)

### Proxmox

A three-node Proxmox VE cluster in which each node has three network interfaces connected to physical networks:

- *vmbr0* connected to *Net1* associated with virtual bridge vmbr0 with ip 172.28.143.11/16 
- *ens224* connected to *Net2* associated with interface ens224 with ip 172.29.143.11/16 
- *ens256* connected to *Net3* associated with interface ens256 with ip 172.30.143.11/16


Proxmox storage config file `storage.cfg`:
```
joviandss: jdss-Pool-2
        pool_name Pool-2
        content rootdir,images
        control_addresses 192.168.28.102
        control_port 82
        data_addresses 192.168.29.102,192.168.30.102
        luns_per_target 8
        multipath 1
        path /mnt/pve/jdss-Pool-2
        shared 1
        ssl_cert_verify 0
        thin_provisioning 1
        user_name admin
        user_password admin
        log_file /var/log/joviandss/jdss-Pool-2.log
        disable 0

joviandss: jdss-Pool-1-backup
        pool_name Pool-1-backup
        user_name admin
        user_password admin
        content images,rootdir
        ssl_cert_verify 0
        control_addresses 192.168.28.101
        data_addresses 192.168.29.101,192.168.30.101
        path /mnt/pve/jdss-Pool-1-backup
        log_file /var/log/joviandss/jdss-Pool-1-backup
        shared 1
```

One of the `node1` hosts and run `vm-100` that have disk `vm-100-disk-0` located on JoviandSS `Pool-2`

![debian-100](https://github.com/user-attachments/assets/91571772-8014-4ca4-baf0-02c8c204200a)

## Backup settup



For more detailed JovianDSS backup settup and configuration please check [Round the clock backup of everything with On- & Off-site Data Protection](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Round-the-clock-backup.pdf)



