## Installation
```
[root@Wireguard-Srv ~]# yum update -y
[root@Wireguard-Srv ~]# yum install epel-release -y
[root@Wireguard-Srv ~]# yum config-manager --set-enabled PowerTools
[root@Wireguard-Srv ~]# yum copr enable jdoss/wireguard
[root@Wireguard-Srv ~]# yum install -y wireguard-dkms wireguard-tools
```

## Configuration

### Creating empty config file
```
[root@Wireguard-Srv ~]# sh -c 'umask 077; touch /etc/wireguard/wg0.conf'
```

### Generate Pub/private key pair
```
[root@Wireguard-Srv wireguard]# sudo sh -c 'umask 077; wg genkey | tee privatekey | wg pubkey > publickey'
```

### Add config to wg0.conf
```bash
[Interface]
## VPN server private IP address ##
Address = 10.108.0.2/20

## VPN server port ##
ListenPort = 45376

## VPN server's private key i.e. /etc/wireguard/privatekey ##
PrivateKey = [Copy key]

## Save and update this config file when a new peer (vpn client) added ##
SaveConfig = true
```

### Add firewall service for wireguard (or allow whatever UDP port specified in config)
```
[root@Wireguard-Srv wireguard]# nano /etc/firewalld/services/wireguard.xml
```
```bash
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>wireguard</short>
  <description>WireGuard open UDP port 45376 for client connections</description>
  <port protocol="udp" port="45376"/>
</service>
```