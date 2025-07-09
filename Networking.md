# Plugin networking

## Plugin and Volume DATA

JovianDSS Proxmox plugin allows user to integrate JovianDSS and Proxmox VE allowing user to use Proxmox without any restrictions and to make JovianDSS storage being utilized by Proxmox VE providing user with native experience. And making JovianDSS storage a native part of Proxmox VE ecosystem.

Plugin works by managing(allaocating, deleting, snapshotting, reverting volume) volumes on the side of JovianDSS storage and providing access to them to Proxmox VE server over iSCSI.
Volume data is transferd over addresses provided in `data_addresses` in `storage.cfg` file only.
Since plugin version 0.10 JovianDSS Proxmox plugin organize iSCSI data transfer through VIP addresses only.

How it works:

1. User assigns VIP `192.168.41.100` and `192.168.51.100` addresses to the `Pool`, [check following paragraph on how to do it](#joviandss-vips)
2. User specifies single VIP or multiple VIP's in `storage.cfg` file in property `data_addresses` as coma separated list of IP's:
```
...
data_addresses 192.168.41.100,192.168.51.100
...
```
3. Next time when user creates and starts virtual machine, for example VM 100 with single disk vm-100-disk-0

    1. Plugin will create iSCSI target `iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0` on the side of JovianDSS and assign VIP's `192.168.41.100` `192.168.51.100` to the target `iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0`.
    
    2. Plugin will create iSCSI record

    ```
    iscsiadm --mode node -p 192.168.41.100 --targetname iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0 -o new
    iscsiadm --mode node -p 192.168.51.100 --targetname iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0 -o new
    ```
    3. Plugin will login into target

    ```bash
    iscsiadm --mode node -p 192.168.41.100 --targetname iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0 --login
    iscsiadm --mode node -p 192.168.51.100 --targetname iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0 --login
    ```
Keep in mind that JovianDSS Proxmox plugin does NOT allocate or assign VIP's to JovianDSS `Pool`.
It only assigns VIP that was already added to the `Pool` to newly created iSCSI targets.

Because of that, specifying VIP address in `data_addresses` property that have not being assigned to `Pool` before will not result in creation of additional iSCSI target and data transfer path. That is very important for multipath. 

Lack of any VIP addresses assigned to `Pool` will result in failure to provide volume to Proxmox VE server over iSCSI:
```
TASK ERROR: Unable to identify VIP name for ip's: 192.168.40.100,192.168.40.100. Please make sure that VIP are assigned to the Pool 
```
Also user have to make sure that thous Virtual IP are accessible by Proxmox server.
Check following section [Routing example](#routing-example) for more information.

## JovianDSS VIPs

### Adding VIP to JovianDSS `Pool`
Adding VIP address to JovianDSS Pool is straightforward.

User have to go to `Storage->Pool->Virtual IPs->Add Virtual IP`

![vip_select](https://github.com/user-attachments/assets/9519fdc1-4595-4765-b1d7-dca4699923cc)

And define VIP properties and what network interface in should be assigned to.

![vip_add-41](https://github.com/user-attachments/assets/a5554da9-f5ca-4b40-b73d-7690096e324c)

To find more information on JovianDSS network configurations please check:
Regarding network configuration of JovianDSS user can check [cluster setup guide](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Advanced-Metro-High-Avability-Cluster-Step-by-Step-2rings.pdf), [Open-E Knowledgebase](https://kb.open-e.com/joviandss-121/) and [iSCSI Targets Available Through Specific VIPs](https://www.youtube.com/watch?v=iFF9VPKUdTk)


In order to check more complex setup like JovianDSS storage configured in *Failover* mode please check [wiki](https://kb.open-e.com/jdss-joviandss-failover-mechanism-technologies-explained_3161.html) and [High Availability Cluster](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Advanced-Metro-High-Avability-Cluster-Step-by-Step.pdf) 




## Example

Consider case where Proxmox VE cluster connected and JovianDSS storage are both attached to 3 physical networks:

1. *Net1* 172.28.0.0/16 Management/Internet connection
2. *Net2* 172.29.0.0/16 Data network
2. *Net2* 172.30.0.0/16 Data network

![3netdiagram](https://github.com/user-attachments/assets/81987cd6-7631-4712-9999-820d313b9988)

There are 2 JovianDSS storage's with *Failover* enabled and `Pool-0` with 3 virtual IP's assigned to it:

- VIP0 192.168.28.100 associated with physical interfaces connected to *Net1* 172.28.0.0/16
- VIP1 192.168.29.100 associated with physical interfaces connected to *Net2* 172.29.0.0/16
- VIP2 192.168.30.100 associated with physical interfaces connected to *Net3* 172.30.0.0/16

![vips-4](https://github.com/user-attachments/assets/fdc717f7-e090-482c-b613-df5f09710e56)

3 node Proxmox VE cluster with every node having 3 network interfaces connected to physical networks:

- *vmbr0* connected to *Net1* associated with virtual bridge vmbr0 with ip 172.28.143.11/16 
- *vmbr1* connected to *Net2* associated with virtual bridge vmbr1 with ip 172.29.143.11/16 
- *vmbr2* connected to *Net3* associated with virtual bridge vmbr2 with ip 172.30.143.11/16

User would like to configure storage plugin to restrict data transfer over physical networks `192.168.30.100` and `192.168.29.100`.
While REST commands should be send over `192.168.28.100` only.

Here is example of part of `storage pool` section related to `jdss-Pool-0`  in `storage.cfg` file:
```
joviandss: jdss-Pool-0
        pool_name Pool-0
        shared 1
        ...
        control_addresses 192.168.28.100
        data_addresses 192.168.29.100,192.168.30.100
        ...
```

Such configurations is very complex and it is recommended to check connectivity of each Proxmox VE server in a cluster and JovianDSS VIP's. 
```
root@node1:~# ping -c 5 192.168.28.100
```

If connectivity is good, you’ll see output similar to:
```
PING 192.168.28.100 (192.168.28.100) 56(84) bytes of data.
64 bytes from 192.168.28.100: icmp_seq=1 ttl=64 time=0.228 ms
64 bytes from 192.168.28.100: icmp_seq=2 ttl=64 time=0.214 ms
64 bytes from 192.168.28.100: icmp_seq=3 ttl=64 time=0.186 ms
64 bytes from 192.168.28.100: icmp_seq=4 ttl=64 time=0.167 ms
64 bytes from 192.168.28.100: icmp_seq=5 ttl=64 time=0.178 ms

--- 192.168.28.100 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4075ms
rtt min/avg/max/mdev = 0.167/0.194/0.228/0.022 ms
```

One of the possible source of connectivity issues is lack of route configuration.


Here is example of defining static routes in Proxmox VE though addition of
`/etc/network/interfaces.d/joviandss_pool_0_vip_routes` file

```
iface vmbr0 inet static
        up /sbin/ip route add 192.168.28.100 dev vmbr0
        down /sbin/ip route add 192.168.28.100 dev vmbr0

iface vmbr1 inet static
        up /sbin/ip route add 192.168.29.100 dev vmbr1
        down /sbin/ip route add 192.168.29.100 dev vmbr1

iface vmbr2 inet static
        up /sbin/ip route add 192.168.30.100 dev vmbr2
        down /sbin/ip route add 192.168.30.100 dev vmbr2

```
