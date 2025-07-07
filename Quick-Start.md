This guide provides brief description on how to quickly setup JovianDSS Proxmox plugin on a single proxmox server.

## Installing plugin

Download latest `deb` package from [github](https://github.com/open-e/JovianDSS-Proxmox/releases).

Use `apt` package manager to install package.

```bash
apt install ./open-e-joviandss-proxmox-plugin_0.10.0.deb
```

## Configuring plugin

Add storage pool record to `storage.cfg`. Make sure that option `pool_name` stores proper pool name that you are using on your JovianDSS instance.

`/etc/pve/storage.cfg`

```
joviandss: jdss-Pool-0
        pool_name Pool-0
        user_name admin
        user_password admin
        content images,rootdir
        ssl_cert_verify 0
        luns_per_target 16
        control_addresses 192.168.21.100
        data_addresses 192.168.41.100
        path /mnt/pve/jdss-Pool-0
        shared 1
```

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