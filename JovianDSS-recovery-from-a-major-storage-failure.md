## Install and configure the JovianDSS Proxmox plugin

This guide shows how to configure backups of Proxmox container and VM data stored on JovianDSS.

> **Important**: Proxmox VE's built-in backup functionality does not back up snapshots created with the JovianDSS plugin. Only the base volume data is included in Proxmox backups. For complete data protection including snapshots, use JovianDSS's native backup features as described in this guide.

For this purpose we will use two JovianDSS storage nodes:

1. `Production` node with pool `Pool-0` and virtual IPs 192.168.21.100, 192.168.31.100
2. `Backup` node with pool `Pool-0` and virtual IPs 192.168.22.100, 192.168.32.100


Add the pools from both nodes to Proxmox VE as [storage pools](https://pve.proxmox.com/pve-docs/chapter-pvesm.html) in `/etc/pve/storage.cfg` according to the [configuration guide](https://github.com/open-e/JovianDSS-Proxmox/wiki/Plugin-configuration-iSCSI)

### Configuration of `Production node`

The example setup is shown below:

#### JovianDSS side

The pool is configured:
![jdss-setup-iscsi-base](https://user-images.githubusercontent.com/21205679/205968596-d5f0b061-6e10-4d72-a7ff-5f0c329dbe81.png)

Virtual IPs are configured:
![vip-prod](https://github.com/open-e/JovianDSS-Proxmox/assets/21205679/33ec3ea4-cbb4-4d91-932a-405f3791665f)


The REST API is enabled:
![jdss-doc-enable-rest](https://user-images.githubusercontent.com/21205679/205957343-7d968e14-61e8-4980-ad50-8050313a0f54.png)

#### Proxmox side

/etc/pve/storage.cfg
```cfg
joviandss: jdss-Production-node-Pool-0
        pool_name Pool-0
        user_name admin
        content images,rootdir
        ssl_cert_verify 0
        control_addresses 192.168.21.100
        data_addresses 192.168.31.100
        path /mnt/pve/jdss-Pool-0
        shared 1
```

**Note**: The REST password is set with `pvesm add` / `pvesm set --user_password <password>` and stored in `/etc/pve/priv/storage/joviandss/<storage-id>.pw` — it does not appear in `storage.cfg`.

### Configuration of `Backup node`

#### JovianDSS side
The pool is configured:
![jdss-setup-backup-iscsi-base](https://user-images.githubusercontent.com/21205679/205971464-6fc6aced-f1d3-4163-942e-cfa7330220d6.png)

Virtual IPs are configured:

![vip-back](https://github.com/open-e/JovianDSS-Proxmox/assets/21205679/78177aaa-ab7f-490c-b283-2b3abd42574f)

The REST API is enabled:
![jdss-doc-enable-rest](https://user-images.githubusercontent.com/21205679/205957343-7d968e14-61e8-4980-ad50-8050313a0f54.png)

#### Proxmox side

/etc/pve/storage.cfg
```cfg
joviandss: jdss-Backup-node-Pool-0
        pool_name Pool-0
        user_name admin
        content images,rootdir
        ssl_cert_verify 0
        control_addresses 192.168.22.100
        data_addresses 192.168.32.100
        path /mnt/pve/jdss-Pool-0
        shared 1
```

### Final check
To check that both storage instances are configured properly, open the Proxmox VE web interface.

![jdss-setup-proxmox](https://user-images.githubusercontent.com/21205679/205975586-32cca3cd-118b-4450-b621-8729eb738a0e.png)

Here `jdss-Production-node-Pool-0` and `jdss-Backup-node-Pool-0` are online.

Alternatively, use the command line:
```bash
root@proxmox-demo:~# pvesm status
Name                               Type     Status           Total            Used       Available        %
jdss-Backup-node-Pool-0       joviandss     active       499122176        26214400       472907776    5.25%
jdss-Production-node-Pool-0   joviandss     active       266338304        46137344       220200960   17.32%
local                               dir     active        14145416         2831516        10573548   20.02%
```

## Create a VM or container

![demo-create-1](https://user-images.githubusercontent.com/21205679/206229987-b0db3d1f-c059-4c21-af59-d8136815b0f7.png)
![demo-create-2](https://user-images.githubusercontent.com/21205679/206230010-d8927d9e-26a0-45aa-8538-7c2a98e772cb.png)
![demo-create-3](https://user-images.githubusercontent.com/21205679/206230021-73acb0e3-702e-4516-8d10-3279662f9c99.png)
![demo-create-4](https://user-images.githubusercontent.com/21205679/206230041-bb4c8760-b596-4073-b03f-4df76f04822f.png)
![demo-create-5](https://user-images.githubusercontent.com/21205679/206230055-257748e7-26d3-4d76-9115-0b6fb14168ed.png)
![demo-create-6](https://user-images.githubusercontent.com/21205679/206230134-17b7e5ca-c82d-4ea0-920c-0add87768c7f.png)
![demo-create-7](https://user-images.githubusercontent.com/21205679/206230135-541e220c-e4d0-4bd4-baac-a7f1f60105f5.png)
![demo-create-8](https://user-images.githubusercontent.com/21205679/206230136-f1065fa6-cf10-46fe-9dae-63b79c4e8a99.png)


## Enable backups for the volume

Now that everything is working, we will set up a backup task for VM `100 (windows-demo)`.

To do this we will create a dedicated `zvol` on the `Backup node` and configure the `Production node` to store backup data on it.

### Create a `zvol` to store backups on the `Backup node`

Go to the `Storage` tab of the `Backup node` and create the `backup-vm-100-disk-0` `zvol`. The name is arbitrary, but choose one that is easy to associate with the original volume.
![demo-create-backup-volume](https://user-images.githubusercontent.com/21205679/206247447-366dfde0-cd22-41df-8eef-75eed716ef6f.png)
![demo-create-backup-volume-2](https://user-images.githubusercontent.com/21205679/206247455-402f9050-d920-4abc-9b6e-898f0f57dbeb.png)

### Configure the backup task on the `Production node`
1. Go to the `Storage/iSCSI Targets` tab of the `Production node`
2. Find the `zvol` `v_vm-100-disk-0` attached to the respective target
3. Click the settings for `v_vm-100-disk-0`
4. Select `Add to backup task`
![demo-add-backup-task-1](https://user-images.githubusercontent.com/21205679/206247246-3fa7ebb2-1a5c-47f0-8a48-6546c3d6e433.png)
5. Specify appropriate `retention-interval` plans
![demo-add-backup-task-2](https://user-images.githubusercontent.com/21205679/206247258-a9a92c6e-2cbb-483a-8596-0a642d6579ac.png)
6. Set the `Destination server` field to the `Backup node` by providing its IP address. In this case it is 192.168.22.100
7. Set `Resource path` to `Pool-0/backup-vm-100-disk-0`, or to the name you chose if you named the `zvol` differently.
![demo-add-backup-task-remote-vol-2](https://user-images.githubusercontent.com/21205679/206247279-fee587b2-c055-44d8-9c22-93058dabd9f1.png)
![demo-add-backup-task-remote-vol](https://user-images.githubusercontent.com/21205679/206247270-7aec2b00-535c-4f07-9034-224e15acf404.png)

8. Review the remaining settings

![demo-add-backup-task-remote-vol-3](https://user-images.githubusercontent.com/21205679/206247307-009d48eb-0474-4544-9a89-ffdd9159068f.png)
![demo-add-backup-task-remote-vol-4](https://user-images.githubusercontent.com/21205679/206247341-a40cb8fb-4805-4113-8979-c4299be3c626.png)
![demo-add-backup-task-remote-vol-5](https://user-images.githubusercontent.com/21205679/206247352-e409669b-894e-4797-ad03-3cc29970621a.png)
9. Check the `Snapshot` tab of the `Storage` menu on the `Production node`. `v_vm-100-disk-0` now shows the `A` and `B` icons:
* `A` for Auto-snapshots
* `B` for Backup functionality.
![demo-add-backup-task-remote-vol-6-done](https://user-images.githubusercontent.com/21205679/206247386-e0f465b6-e949-4fbc-ab6e-e0f93f8a5b37.png)

## Disaster
A virtual machine or its data may become corrupted or encrypted, or the server may be damaged by fire or another disaster.
In that case you can restore your virtual machine from the backup that was made on the `Backup node`.
To restore the VM, clone the backed-up volume and assign it to a copy of the virtual machine.
The next section shows how to do it.

## Clone the backed-up volume on the backup machine

To access your previously backed-up data, make a clone of the appropriate snapshot stored on the `Backup node`:
1. Go to the `Backup node`, and in the `Storage` menu find the `Snapshots` tab.

![demo-clone-backup-1](https://user-images.githubusercontent.com/21205679/206448735-42aae0ff-f723-4da8-bf3c-b18a8c42d513.png)

2. Select the `zvol` that you want to restore by pressing `Select resource` and finding the appropriate volume. This lists all
available snapshots.

![demo-clone-backup-2](https://user-images.githubusercontent.com/21205679/206448746-0d9b0722-c397-44ca-8865-535b73fd66b7.png)

3. Select the snapshot that contains the most recent version of the data you are interested in and press `Clone`.

![demo-clone-backup-3](https://user-images.githubusercontent.com/21205679/206448754-2207a71e-bfd7-404d-80c7-56289189ab74.png)

4. Name the new clone following the format `v_vm-<vm id>-disk-<disk id>`.
* `vm id` is the virtual machine identifier, unique inside Proxmox VE
* `disk id` is a disk number that must be unique among the disks of that virtual machine
In our case it is `v_vm-100-disk-1`.

   If the storage is configured with a [cluster_prefix](Cluster-Prefix), include the prefix in the name, e.g. `v_pveA_vm-100-disk-1`.

![demo-clone-backup-4](https://user-images.githubusercontent.com/21205679/206459111-589ff02d-9a1d-4388-a30b-e12fb7a9a28b.png)

5. If cloning succeeds, you will see the new `zvol` in the `iSCSI targets` tab of the `Storage` menu.
![demo-clone-backup-5](https://user-images.githubusercontent.com/21205679/206459118-7f99ce1f-44eb-4811-8254-4bc55d11f82d.png)

6. The volume `v_vm-100-disk-1` will also appear in the `VM Disks` tab of the `storage pool` `jdss-Backup-node-Pool-0` in Proxmox VE.
![demo-clone-backup-6](https://user-images.githubusercontent.com/21205679/206459121-774fa953-db82-4d5c-9e35-cf73b6ad3185.png)

## Modify the Proxmox VE config
Once the volume is restored, you can create a temporary virtual machine.

To do this, go to `/etc/pve/qemu-server/`
```bash
root@proxmox-demo:~# cd /etc/pve/qemu-server/
```
and duplicate the config file of the virtual machine that you want to restore.
In this example, it is the virtual machine with ID `100`.
Make sure that the copy of the original virtual machine config has a unique ID.
In this case we use `101` as it is the next free `vm id`.

```bash
root@proxmox-demo:/etc/pve/qemu-server# ls
100.conf
root@proxmox-demo:/etc/pve/qemu-server# cp ./100.conf ./101.conf
```

Open the virtual machine config in your favorite editor:
```
boot: order=ide0;ide2;net0
cores: 4
cpu: qemu64
ide0: jdss-Production-node-Pool-0:vm-100-disk-0,size=32G
ide2: local:iso/windows-demo.iso,media=cdrom,size=5420408K
kvm: 0
machine: pc-i440fx-7.1
memory: 8192
meta: creation-qemu=7.1.0,ctime=1670424775
name: windows-demo
net0: e1000=3E:7B:70:D7:D7:E9,bridge=vmbr1,firewall=1
numa: 0
ostype: win10
scsihw: virtio-scsi-single
smbios1: uuid=7e718afc-0e17-4440-8432-0205b113d6ca
sockets: 1
vmgenid: e6ce6195-974a-4349-832f-6e7d4b115665
```
Modify the line that specifies the VM’s disk.
In this case it is the `ide0` record:
```
ide0: jdss-Production-node-Pool-0:vm-100-disk-0,size=32G
```
Make it point to the clone created in the previous step by specifying the `Backup node` storage pool and the proper volume name.
In this case it is `jdss-Backup-node-Pool-0:vm-100-disk-1`, so the line will look like this:
```
ide0: jdss-Backup-node-Pool-0:vm-100-disk-1,size=32G
```
You may also want to change the `name` field, so the VM is easier to tell apart:
```
name: windows-demo
```
change to
```
name: windows-demo-backup
```
The final configuration will look like this:
```
boot: order=ide0;ide2;net0
cores: 4
cpu: qemu64
ide0: jdss-Backup-node-Pool-0:vm-100-disk-1,size=32G
ide2: local:iso/windows-demo.iso,media=cdrom,size=5420408K
kvm: 0
machine: pc-i440fx-7.1
memory: 8192
meta: creation-qemu=7.1.0,ctime=1670424775
name: windows-demo-backup
net0: e1000=3E:7B:70:D7:D7:E9,bridge=vmbr1,firewall=1
numa: 0
ostype: win10
scsihw: virtio-scsi-single
smbios1: uuid=7e718afc-0e17-4440-8432-0205b113d6ca
sockets: 1
vmgenid: e6ce6195-974a-4349-832f-6e7d4b115665
```

Once the file is written, the virtual machine will appear in Proxmox VE:

![demo-clone-restore](https://user-images.githubusercontent.com/21205679/206463442-68747ada-bb2d-4e17-8900-e6513d38b232.png)

## Restore storage
You now have a fully functioning virtual machine and can run it to make sure that all expected data is present.
However, we do not recommend using this virtual machine in production, as its storage is located on the `Backup node`.
Therefore, the next step is to migrate this virtual machine to the `Production node`.

To do this, go to Proxmox VE and find the virtual machine that was created from the backup, in this case `101 (windows-demo-backup)`.
Select the disk `jdss-Backup-node-Pool-0:vm-100-disk-1` in the `Hardware` menu, press `Disk Action` and choose `Move Storage`.
![demo-clone-restore-2](https://user-images.githubusercontent.com/21205679/206466667-4ddd6920-e049-4cce-bb1a-adc4cdfc0868.png)

Select the storage pool associated with the `Production node`, in this case `jdss-Production-node-Pool-0`, and start the operation.

![demo-clone-restore-3](https://user-images.githubusercontent.com/21205679/206509344-413618a7-ec9b-4648-b1fd-73c939b132d2.png)

Once the operation is complete, the virtual machine is back on the `Production node` and you can continue regular operation. Note that Proxmox VE renames the volume; in this case it becomes `vm-101-disk-0`.
![demo-clone-restore-4](https://user-images.githubusercontent.com/21205679/206512276-752c8790-8172-445c-8f9d-166fa1598e9d.png)

We also recommend setting up the `backup` task again, as the moved volume is treated as a new one and no backup task is applied to it.
