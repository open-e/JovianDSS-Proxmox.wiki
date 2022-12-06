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

## Enable backup feature for volume

## Disaster

## Clone backuped volume on backup machine

## Modify proxmox config

## Update data

## Restore data storage

## Use proxmox clone feature to move volume to new storage

