## Installation
```bash
[root@Wireguard-Srv ~]# yum update -y
[root@Wireguard-Srv ~]# yum install epel-release -y
[root@Wireguard-Srv ~]# yum config-manager --set-enabled PowerTools
[root@Wireguard-Srv ~]# yum copr enable jdoss/wireguard
[root@Wireguard-Srv ~]# yum install -y wireguard-dkms wireguard-tools
```

## Configuration

### Creating empty config file
```bash
[root@Wireguard-Srv ~]# sh -c 'umask 077; touch /etc/wireguard/wg0.conf'
```

### Generate Pub/private key pair
```bash
[root@Wireguard-Srv wireguard]# sudo sh -c 'umask 077; wg genkey | tee privatekey | wg pubkey > publickey'
```

