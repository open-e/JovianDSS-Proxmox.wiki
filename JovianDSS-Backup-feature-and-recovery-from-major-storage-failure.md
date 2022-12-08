## Install and configure JovianDSS proxmox plugin

In this guide we will show how to configure backup of Proxmox `CT volumes` and `VM disk` located on JovianDSS storage.

For this purpouse we will use 2 JovianDSS storages:

1. `Production node` with pool `Pool-0` with virtual IP's 10.1.1.100, 10.2.1.100
2. `Backup node` with pool `Pool-0` with virtual IP's 10.1.2.100, 10.2.2.100

Make sure to introduce them to your proxmox as [storage pools](https://pve.proxmox.com/pve-docs/chapter-pvesm.html) in `/etc/pve/storage.cfg` according to [configuration guide](https://github.com/open-e/JovianDSS-Proxmox/wiki/Plugin-installation-and-configuration#configuring)

### Configuration of `Production node`

In demo setup it looks like this:

#### JovianDSS side

Pool present
![jdss-setup-iscsi-base](https://user-images.githubusercontent.com/21205679/205968596-d5f0b061-6e10-4d72-a7ff-5f0c329dbe81.png)

Virtual IP's present
![Production-node-virtual-ip's](https://user-images.githubusercontent.com/21205679/205966976-e5abf53e-2768-49da-832f-ef05c866151b.png)


REST API is ON
![jdss-doc-enable-rest](https://user-images.githubusercontent.com/21205679/205957343-7d968e14-61e8-4980-ad50-8050313a0f54.png)

#### Proxmox side

/etc/pve/storage.cfg
```cfg
joviandss: jdss-Production-node-Pool-0
           pool_name Pool-0
           config /etc/pve/jdss-Production-node-Pool-0.yaml
           content iso,backup,images,rootdir,vztmpl
           content_volume_name proxmox-content-jdss-production-node-pool-0
           content_volume_size 100
           path /mnt/jdss-Production-node-Pool-0
           debug 0
           multipath 0
```

/etc/pve/jdss-Production-node-Pool-0.yaml
```yaml
driver_use_ssl: True
target_prefix: 'iqn.2022-12.production.iscsi:'
jovian_block_size: '64K'
jovian_rest_send_repeats: 3
rest_api_addresses:
    - '10.1.0.100'
    - '10.2.0.100'
rest_api_port: 82
target_port: 3260
rest_api_login: 'admin'
rest_api_password: 'admin'
thin_provision: True
loglevel: info
logfile: /var/log/jdss-Production-node-Pool-0.log
```

### Configuration of `Backup node`

#### JovianDSS side
Pool present
![jdss-setup-backup-iscsi-base](https://user-images.githubusercontent.com/21205679/205971464-6fc6aced-f1d3-4163-942e-cfa7330220d6.png)

Virtual IP's present
![jdss-setup-backup-vip-base](https://user-images.githubusercontent.com/21205679/205971482-21ef462c-d58a-4fb4-8553-65582eac9193.png)

REST API is ON
![jdss-doc-enable-rest](https://user-images.githubusercontent.com/21205679/205957343-7d968e14-61e8-4980-ad50-8050313a0f54.png)

#### Proxmox side

/etc/pve/storage.cfg
```cfg
joviandss: jdss-Backup-node-Pool-0
           pool_name Pool-0
           config /etc/pve/jdss-Backup-node-Pool-0.yaml
           content iso,backup,images,rootdir,vztmpl
           content_volume_name proxmox-content-jdss-backup-node-pool-0
           content_volume_size 1
           path /mnt/jdss-Backup-node-Pool-0
           debug 0
           multipath 0
```

/etc/pve/jdss-Backup-node-Pool-0.yaml
```yaml
driver_use_ssl: True
target_prefix: 'iqn.2022-12.production.iscsi:'
jovian_block_size: '64K'
jovian_rest_send_repeats: 3
rest_api_addresses:
    - '10.1.1.100'
    - '10.2.1.100'
rest_api_port: 82
target_port: 3260
rest_api_login: 'admin'
rest_api_password: 'admin'
thin_provision: True
loglevel: info
logfile: /var/log/jdss-Production-node-Pool-0.log
```
### Final check
To check that both storages configured properly, you can check proxmox server web page.

![jdss-setup-proxmox](https://user-images.githubusercontent.com/21205679/205975586-32cca3cd-118b-4450-b621-8729eb738a0e.png)

Here`jdss-Production-node-Pool-0` and `jdss-Backup-node-Pool-0` are online.

or use command line:
```bash
root@proxmox-demo:~# pvesm status
Name                               Type     Status           Total            Used       Available        %
jdss-Backup-node-Pool-0       joviandss     active       499122176        26214400       472907776    5.25%
jdss-Production-node-Pool-0   joviandss     active       266338304        46137344       220200960   17.32%
local                               dir     active        14145416         2831516        10573548   20.02%
```

## Create VM/Container

![demo-create-1](https://user-images.githubusercontent.com/21205679/206229987-b0db3d1f-c059-4c21-af59-d8136815b0f7.png)
![demo-create-2](https://user-images.githubusercontent.com/21205679/206230010-d8927d9e-26a0-45aa-8538-7c2a98e772cb.png)
![demo-create-3](https://user-images.githubusercontent.com/21205679/206230021-73acb0e3-702e-4516-8d10-3279662f9c99.png)
![demo-create-4](https://user-images.githubusercontent.com/21205679/206230041-bb4c8760-b596-4073-b03f-4df76f04822f.png)
![demo-create-5](https://user-images.githubusercontent.com/21205679/206230055-257748e7-26d3-4d76-9115-0b6fb14168ed.png)
![demo-create-6](https://user-images.githubusercontent.com/21205679/206230134-17b7e5ca-c82d-4ea0-920c-0add87768c7f.png)
![demo-create-7](https://user-images.githubusercontent.com/21205679/206230135-541e220c-e4d0-4bd4-baac-a7f1f60105f5.png)
![demo-create-8](https://user-images.githubusercontent.com/21205679/206230136-f1065fa6-cf10-46fe-9dae-63b79c4e8a99.png)


## Enable backup feature for volume

Now when everything is working we would setup backup task for VM `100(windows-demo)`.

To do this we will create dedicated `zvol` on `Backup node` and set `Production node` to store back up information on it.

### Create a `zvol` responsible for storing backups on `Backup node`

Go to `Storage` tab of `Backup node` and create `backup-vm-100-disk-0` `zvol`. Name is arbitraty, but it would be better if this name will be easely associated with original volume.
![demo-create-backup-volume](https://user-images.githubusercontent.com/21205679/206247447-366dfde0-cd22-41df-8eef-75eed716ef6f.png)
![demo-create-backup-volume-2](https://user-images.githubusercontent.com/21205679/206247455-402f9050-d920-4abc-9b6e-898f0f57dbeb.png)

### Set the backup task on `Production node`
1. Go to `Storage/iSCSI Targets` tab of `Production node`
2. Find `zvol` `v_vm-100-disk-0` attached to respective target
3. Click setting for `v_vm-100-disk-0`
4. Select `Add to backup task`
![demo-add-backup-task-1](https://user-images.githubusercontent.com/21205679/206247246-3fa7ebb2-1a5c-47f0-8a48-6546c3d6e433.png)
5. Specify appropriate `retension-interval` plans
![demo-add-backup-task-2](https://user-images.githubusercontent.com/21205679/206247258-a9a92c6e-2cbb-483a-8596-0a642d6579ac.png)
6. Set `Destination server` field to `Backup node` by providing its IP address in. In this case it is 
7. Set `Resource path` as `Pool-0/backup-vm-100-disk-0` or other `zvol` name if you named `zvol` `backup-vm-100-disk-0` differently.
![demo-add-backup-task-remote-vol-2](https://user-images.githubusercontent.com/21205679/206247279-fee587b2-c055-44d8-9c22-93058dabd9f1.png)
![demo-add-backup-task-remote-vol](https://user-images.githubusercontent.com/21205679/206247270-7aec2b00-535c-4f07-9034-224e15acf404.png)

8. Go through other configurations

![demo-add-backup-task-remote-vol-3](https://user-images.githubusercontent.com/21205679/206247307-009d48eb-0474-4544-9a89-ffdd9159068f.png)
![demo-add-backup-task-remote-vol-4](https://user-images.githubusercontent.com/21205679/206247341-a40cb8fb-4805-4113-8979-c4299be3c626.png)
![demo-add-backup-task-remote-vol-5](https://user-images.githubusercontent.com/21205679/206247352-e409669b-894e-4797-ad03-3cc29970621a.png)
9. Check `Production node` `Storage` menu `Snapshot` tab. `v_vm-100-disk-0` includes `A` and `B` icons.
* `A` for Auto-snapshots
* `B` for Backup functionality.
![demo-add-backup-task-remote-vol-6-done](https://user-images.githubusercontent.com/21205679/206247386-e0f465b6-e949-4fbc-ab6e-e0f93f8a5b37.png)

## Disaster
Imagine that something bad happens and virtul machine or its data gets corrupted, encrypted or entire server was dammaged by fire or other disaster.
In that case you can restore your virtual machine from back up that was made on `Backup node`.
All you need to do is to clone backuped volume and assign it to copy of a virtual machine.
In the next section we will show how user can do it.

## Clone backuped volume on backup machine

To get access to you previously backed up data user have to make a clone of appropriate snapshot stored on `Backup node`:
1. Go to `Backup node`, and in `Storage` menu find `Snapshots` tab.

![demo-clone-backup-1](https://user-images.githubusercontent.com/21205679/206448735-42aae0ff-f723-4da8-bf3c-b18a8c42d513.png)

2. Select `zvol` that you want to restore by pressing `Select resource` and finding appropriate volume. This action will list you all
available snapshots.
![demo-clone-backup-2](https://user-images.githubusercontent.com/21205679/206448746-0d9b0722-c397-44ca-8865-535b73fd66b7.png)

3. Select snapshot that contains most actual version of storage that you are interested in and press `Clone`.
![demo-clone-backup-3](https://user-images.githubusercontent.com/21205679/206448754-2207a71e-bfd7-404d-80c7-56289189ab74.png)

4. Name new clone in a way that will resemble format `v_vm-<vm id>-disk-<disk id>`.
* `vm id` is a virtual machine identifier that is unique id inside proxmox
* `disk id` is unique disk identifier if disk assocaited with virtual machien `100`.
Where `disk id` is number that is expected to be unique respective to virtual machine with id `100`.
So that couple 
 In out case it is `v_vm-100-disk-1`.

![demo-clone-backup-4](https://user-images.githubusercontent.com/21205679/206459111-589ff02d-9a1d-4388-a30b-e12fb7a9a28b.png)

5. If everything is `OK` you will see new `zvol` in `iSCSI targets` tab of `Storage` menu.
![demo-clone-backup-5](https://user-images.githubusercontent.com/21205679/206459118-7f99ce1f-44eb-4811-8254-4bc55d11f82d.png)

6. Also volume `v_vm-100-disk-1` will appear in `VM Disks` tab of `storage pool` `jdss-Backup-node-Pool-0` in Proxmox.
![demo-clone-backup-6](https://user-images.githubusercontent.com/21205679/206459121-774fa953-db82-4d5c-9e35-cf73b6ad3185.png)

## Modify proxmox config
Once volume is restored user can create temporary virtual machine.

## Update data

## Restore data storage

## Use proxmox clone feature to move volume to new storage

