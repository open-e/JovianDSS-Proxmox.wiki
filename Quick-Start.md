This guide shows you how to set up the JovianDSS Proxmox plugin on a single ProxmoxVE server in just a few steps.

## Installing plugin

Download latest `deb` package from [github](https://github.com/open-e/JovianDSS-Proxmox/releases).

Install the package using the `apt` package manager.


```bash
apt install ./open-e-joviandss-proxmox-plugin_0.10.0.deb
```

## JovianDSS preparation

### Enable REST API
Make sure that `REST` services is enabled on JovianDSS storage.
`REST` configuration can be found at `System Settings->Administration`
Set user name and password for `REST` API access.
In following guide we will use user:`admin` and password:`admin`.
We believe in user wisdom to set more secure password at the very beginning. 

Default property of JovianDSS REST API port is `82`.
Following guide assumes that user leaves default port untouched.
Communication with JovianDSS over REST API is done using SSL/TLS only.
Changing port number will not affect type of connection.
To overcome error: `certificate is not trusted because it is self-signed`, use `ssl_cert_verify` property [described in following section](#options) 

### Create pool
JovianDSS Proxmox plugin is designed to manage existing `JovianDSS Pool`.
User have to make sure that at least one `JovianDSS Pool` exists.
There are many guides on how to create `JovianDSS Pool`, here are some of them:

[Quick Start video](https://youtu.be/QvSFNAg2lhc?feature=shared&t=1358)

[JumpStart Paper Chapter 3](https://www.open-e.com/site_media/download/documents/productguide/JDSS_JumpStart_A4_21112024.pdf)

## Configuring plugin

Next step is to make Proxmox aware of plugin.


This is done by defining instance of `storage pool` managed by JovianDSS Proxmox plugin in ProxmoxVE `storage.cfg` configuration file.

This can be done by editing configuration file at `/etc/pve/storage.cfg` or by running
```
pvesm add joviandss jdss-Pool-0 --pool_name Pool-0 ...
```

### Editing storage.cfg

Each `storage pool` record in ProxmoxVE `storage.cfg` starts with `pool definition` in form of
```
<type>: <STORAGE_ID>
```
`type` is a name of storage plugin to use. 
    Should be assigned to `joviandss`.
`STORAGE_ID` is name of the `storage pool` that will be used in ProxmoxVE UI and CLI.
    We recommend giving concise name that would be easy to recognize and type.
    In this guide we will call it `jdss-Pool-0`.

After `storage pool` definition goes list of properties that will instruct JovianDSS Proxmox plugin on how to operate.

This guide focuses on limited number of options, that will help user to quickly setup connection and start evaluation.
To find complete list of JoviaDSS Proxmox plugin properties please check [configuration guide](https://github.com/open-e/JovianDSS-Proxmox/wiki/Plugin-installation-and-configuration).

Here we provide limited list of options that will allow you to start evaluation of JovianDSS as a storage back-end for Proxmox VE.

#### Options

Pool name that is created on the side of the JovianDSS data storage
```
pool_name Pool-0
```

REST API user name [mentioned before](#enable-rest-api)
```
user_name admin
```

REST API user password [mentioned before](#enable-rest-api), please do not forget to set secure password
```
user_password admin
```

Types of data that joviandss plugin will store
List of content types that JovianDSS Proxmox plugin will store on the side of JovianDSS 
```
content images,rootdir
```

Flag that instructs JovianDSS Proxmox plugin to accept self signed certificates.
That is important because JovianDSS Proxmox plugin always use 'SSL/TLS' to communicate with JovianDSS over `REST API`  
```
ssl_cert_verify 0
```

Comma separated list of IP addresses that will be used to communicate with JovianDSS over `REST API`
```
control_addresses 192.168.21.100
```

Comma separated list of `VIP` addresses that will be used by plugin to dynamically configure iSCSI data transfer between Proxmox VE and JovianDSS.
User have to keep in mind that thous are `VIP` addresses, and have to be assigned to pool specified before.
In particular case it is 'Pool-0'.
```
data_addresses 192.168.41.100
```

Folder on Proxmox VE server that is assigned to plugin
```
path /mnt/pve/jdss-Pool-0
```

Indicate that volumes are bound to a single physical server can be accessible/migrated within the Proxmox VE cluser.
```
shared 1
```

Resulting config record should look like:

```
joviandss: jdss-Pool-0
        pool_name Pool-0
        user_name admin
        user_password admin
        content images,rootdir
        ssl_cert_verify 0
        control_addresses 192.168.20.100
        data_addresses 192.168.40.100
        path /mnt/pve/jdss-Pool-0
        shared 1
```

### Running pvesm

Same results can be achieved by running `pvesm` with plugin configuration options provided as cli arguments:

```bash
pvesm add joviandss jdss-Pool-0-cmd --pool_name Pool-0 --user_name admin --user_password admin --content images,rootdir --ssl_cert_verify 0 --control_addresses 192.168.21.100 --data_addresses 192.168.41.100 --path /mnt/pve/jdss-Pool-0 --shared 1
```

[More about ProxmoxVE storage configuration can be found here](https://pve.proxmox.com/wiki/Storage)


[More about JovianDSS Proxmox plugin configuration can be found here](https://github.com/open-e/JovianDSS-Proxmox/wiki/Plugin-installation-and-configuration)

## Troubleshooting
### Connectivity issues

Possible source of failure during start is incorrect network configuration. User can verify connectivity by pinging IP addresses specified in /etc/pve/jdss-Pool-0.yaml config.

```
root@pve:~# ping -c 5 192.168.21.100
```

In everything is OK ping output will look like:
```
PING 192.168.21.100 (172.16.0.220) 56(84) bytes of data.
64 bytes from 192.168.21.100: icmp_seq=1 ttl=64 time=0.258 ms
64 bytes from 192.168.21.100: icmp_seq=2 ttl=64 time=0.336 ms
64 bytes from 192.168.21.100: icmp_seq=3 ttl=64 time=0.323 ms
64 bytes from 192.168.21.100: icmp_seq=4 ttl=64 time=0.357 ms
64 bytes from 192.168.21.100: icmp_seq=5 ttl=64 time=0.291 ms

--- 192.168.21.100 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4101ms
rtt min/avg/max/mdev = 0.258/0.313/0.357/0.034 ms
```

In case of error
```
root@pve:~# ping -c 5 192.168.21.100
PING 192.168.21.100 (192.168.21.100) 56(84) bytes of data.

--- 192.168.21.100 ping statistics ---
5 packets transmitted, 0 received, 100% packet loss, time 4079ms
```

Possible source of problem might be routing issues, in that case check [network configuration guide](https://github.com/open-e/JovianDSS-Proxmox/wiki/Network-configuration)