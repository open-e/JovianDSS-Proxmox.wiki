## Install and configure JovianDSS proxmox plugin

In this guide we will show how to configure backup of Proxmox `CT volumes` and `VM disk` located on JovianDSS storage.

For this purpouse we will use 2 JovianDSS storages:

1. `Production node` with pool `Pool-0` with virtual IP's 10.1.1.100, 10.2.1.100
2. `Backup node` with pool `Pool-0` with virtual IP's 10.1.2.100, 10.2.2.100

Make sure to introduce them to your proxmox as (storage pools)[https://pve.proxmox.com/pve-docs/chapter-pvesm.html] in `/etc/pve/storage.cfg` according to [configuration guide](https://github.com/open-e/JovianDSS-Proxmox/wiki/Plugin-installation-and-configuration#configuring)

### Configuration of `Production node`

In demo setup it looks like this:

#### JovianDSS side
Pool-0 present
![jdss-doc-production-node-setup-pool](https://user-images.githubusercontent.com/21205679/205956086-356c76bf-3aff-4440-84e0-e00695acd758.png)

IP addresses present
![jdss-doc-production-node-setup-vip](https://user-images.githubusercontent.com/21205679/205956204-1eed7d64-e121-4302-8eaf-aebed2d2a98f.png)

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

![proxmox view](https://user-images.githubusercontent.com/21205679/205955519-df7c9892-4d44-4f19-9da3-49d85985d981.png)

## Create VM/Container

## Enable backup feature for volume

## Disaster

## Clone backuped volume on backup machine

## Modify proxmox config

## Update data

## Restore data storage

## Use proxmox clone feature to move volume to new storage

