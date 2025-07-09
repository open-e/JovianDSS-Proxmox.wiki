# Plugin networking

## Plugin and Volume DATA

The JovianDSS Proxmox plugin integrates JovianDSS with Proxmox VE, giving you unrestricted Proxmox functionality while natively leveraging JovianDSS storage as part of the Proxmox VE ecosystem.

The plugin manages volumes on the JovianDSS side—allocating, deleting, snapshotting, and reverting them—and exposes those volumes to Proxmox VE over iSCSI.
Volume data travels only over the VIP addresses specified in `data_addresses` within your `storage.cfg` file.
Since version 0.10, the plugin routes all iSCSI data transfers exclusively through these VIP addresses.

How it works:

1. VIP's addresses allocated (e.g.`192.168.29.100`, `192.168.30.100`) to the JovianDSS `Pool`, [see the JovianDSS VIPs section for details](#joviandss-vips)
2. The `data_addresses` property in `storage.cfg` lists the VIP addresses allocated to the JovianDSS `Pool` as a comma-separated list (e.g., 192.168.29.100,192.168.30.100):
```
...
data_addresses 192.168.29.100,192.168.30.100
...
```
3. When a virtual machine is created and started (for example, VM 100 with a single disk `vm-100-disk-0`

    1. The plugin creates an iSCSI target on JovianDSS — `iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0` — and assigns the VIP addresses `192.168.29.100` `192.168.30.100` to the target `iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0`.
    
    2. The plugin creates the corresponding iSCSI record on the Proxmox VE server that is hosting the virtual machine.

    ```
    iscsiadm --mode node -p 192.168.41.100 --targetname iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0 -o new
    iscsiadm --mode node -p 192.168.51.100 --targetname iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0 -o new
    ```
    3. The plugin logs in to the target.

    ```bash
    iscsiadm --mode node -p 192.168.41.100 --targetname iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0 --login
    iscsiadm --mode node -p 192.168.51.100 --targetname iqn.2025-04.proxmox.joviandss.iscsi:vm-100-0 --login
    ```
The JovianDSS Proxmox plugin does not allocate or assign VIP addresses to the JovianDSS `Pool`.
It only assigns VIP addresses already added to the pool to newly created iSCSI targets.

Specifying VIP addresses in the data_addresses property that have not previously been assigned to the JovianDSS pool does not create additional iSCSI targets or data transfer paths; such addresses are ignored.

If no VIP addresses are assigned to the JovianDSS pool, volume provisioning to the Proxmox VE server over iSCSI fails:
```
TASK ERROR: Unable to identify VIP name for ip's: 192.168.40.100,192.168.40.100. Please make sure that VIP are assigned to the Pool 
```
Virtual IP addresses assigned to the pool must be accessible from the Proxmox VE server;
 see the [Routing example section for details](#routing-example).

## JovianDSS VIPs

### Adding a VIP to JovianDSS `Pool`

Adding a virtual IP address to the JovianDSS pool is straightforward.

Navigate to `Storage->Pool->Virtual IPs->Add Virtual IP`

![vip_select](https://github.com/user-attachments/assets/9519fdc1-4595-4765-b1d7-dca4699923cc)

Specify the VIP properties—such as its address and netmask—and select the network interface to which it is assigned.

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
