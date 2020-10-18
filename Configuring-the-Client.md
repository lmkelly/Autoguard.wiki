## Configuration for Windows Client

```
[Interface]
## client private key ##
PrivateKey = sKVVArGeo75fCkskltZc8WRIi9fPQ3SPLXmrr8uBp3M=
 
## client ip address ##
Address = 192.168.5.2/24
 
[Peer]
## CentOS 8 server public key ##
PublicKey = qdjdqh2+N3DEMDUDRob8K3b+9BZFJbT59f+rBrl99zM
 
## set ACL ##
AllowedIPs = 192.168.5.0/24
 
## Your CentOS 8 server's public IPv4/IPv6 address and port ##
Endpoint = 172.105.120.136:31194
 
##  Key connection alive ##
PersistentKeepalive = 15
```

## Add configuration to the /etc/wireguard/wg0.conf
```
[root@Wireguard-Srv ~]# systemctl stop wg-quick@wg0
```
```bash
[Peer]
## client VPN public key ##
PublicKey = HETBd4ddKSe9nPLtQP0h8nIbI90casQqnZvOajEXyzE=
 
## client VPN IP address (note /32 subnet) ##
AllowedIPs = 192.168.10.2/32
```