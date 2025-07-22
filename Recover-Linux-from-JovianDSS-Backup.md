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

## Backup setup

To start back up task to `Pool-1-backup` create dedicated volume that will store backups.
In this example that is `backup-vm-100-disk-0`.

### Create `backup destination`

Set volume `backup-vm-100-disk-0` as `backup destination`

![set-backup-destination](https://github.com/user-attachments/assets/9707813f-e98b-4c70-ba93-e17254bf134e)

Volume configured as `backup destination` will look like this:

![set-backup-destination-done](https://github.com/user-attachments/assets/191a03d0-7a53-4f28-9352-d163b6a645d9)

### Enable backup task
Add back up task for volume `v_vm-100-disk-0` located on `Pool-2`

![add-back-up-task](https://github.com/user-attachments/assets/df1fa376-19ea-4800-81c1-67058a925b9a)

![add-back-up-task-1](https://github.com/user-attachments/assets/0848341c-9a64-46d3-99db-28fd6dc71302)
![add-back-up-task-2](https://github.com/user-attachments/assets/6ed75b1c-c3da-4a5e-91f3-3bf29ed0adab)
![add-back-up-task-3](https://github.com/user-attachments/assets/4d6f0dfa-1ff9-4ee9-aad2-479438f23141)

The volume with configured back up task should look like:
![add-back-up-task-done-front](https://github.com/user-attachments/assets/c751ac7a-5004-4eef-a1cf-925f79b9dee8)

Destination volume:
![add-back-up-task-done-back](https://github.com/user-attachments/assets/4d9cade4-2275-481a-821a-106b89dc0137)


For more detailed JovianDSS backup settup and configuration please check [Round the clock backup of everything with On- & Off-site Data Protection](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Round-the-clock-backup.pdf)


## Recovery

In case of major hardware failure that resulted in loss or temporal inability for JovianDSS nodes hosting `Pool-2` to operate user can recover latest state of `vm-100-disk-0` from backup stored in `backup-vm-100-disk-0` located on the `Pool-1-backup`.

![backup-snapshots](https://github.com/user-attachments/assets/f8108b9a-c043-454b-8747-44e550d795bf)


Disable `Pool-2` by setting `disable` flag to `1` and turn of VM.

![pool-2-failure](https://github.com/user-attachments/assets/98039e4d-f7f5-4053-893f-e9fb23bf5e12)

Detach disk related to `Pool-2` from VM.

![datach-disk-from-vm](https://github.com/user-attachments/assets/b9f9872a-5211-4ee2-a3db-a2eadc6390c1)

Create a clone from snapshot user is interested in, with name with free index:

![backup-clone](https://github.com/user-attachments/assets/37fa2878-a7ee-48ba-a82b-3c2699a163f0)


![backup-clone-2](https://github.com/user-attachments/assets/291a5f8e-56eb-47cc-abb1-0408ec0c49e2)


![backup-clone-3](https://github.com/user-attachments/assets/03d7f43b-6013-4f6c-95e7-066454240309)


```
v_vm-100-disk-1
``` 
Here `v_` is prefix indicating that this volume is managed by JovianDSS Proxmox plugin. And `vm-100-disk-1` name that will be seen for Proxmox VE cluster.

Attach clone created in a previous step to VM:

```bash
qm set 100 --sata0 jdss-Pool-1-backup:vm-100-disk-1
```



