# Virtual IPs and Proxmox

In case user have multiple JovianDSS storage's configured in *Failover* mode (
[wiki](https://kb.open-e.com/jdss-joviandss-failover-mechanism-technologies-explained_3161.html)
[setup example](https://www.open-e.com/site_media/download/documents/Open-E-JovianDSS-Advanced-Metro-High-Avability-Cluster-Step-by-Step.pdf) ) and would like to utilize Virtual IPs in his Proxmox.
User have to make sure that thous Virtual IP are accessible by Proxmox server.

## Example

Lets imagine that user have 2 physical networks:

1. Net1 10.0.0.0/24
2. Net2 192.168.0.0/24

There are 2 JovianDSS storage's with *Failover* enabled and virtual IP's:

- VIP 192.168.21.100 associated with physical interfaces connected to Net1 10.0.0.0/24
- VIP 192.168.31.100 associated with physical interfaces connected to Net2 192.168.0.0/24

![failover1](https://github.com/open-e/JovianDSS-Proxmox/assets/21205679/834e1dec-8fc8-400b-bf4e-c3422eccf070)
