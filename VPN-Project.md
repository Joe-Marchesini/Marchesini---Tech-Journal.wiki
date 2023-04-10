# WireGuard VPN server setup on VYOS and client setup on Windows
## Windows setup (traveler):
### Install WireGuard windows client:
* https://www.wireguard.com/install/
### Setup new tunnel:
* Click Add Tunnel -> Add empty tunnel...  
![image](https://user-images.githubusercontent.com/39593578/230934556-ed41bc1c-e46e-4810-ad49-043a7e9c4199.png)
* Edit configuration to look like so (fill in public key for [Peer] as the public key from VYOS setup after completing that...):  
![image](https://user-images.githubusercontent.com/39593578/230935095-0239288f-1c0c-4bad-89f3-b3fca18a9a96.png)

## VYOS setup (edge01):
### Interface:
* set interfaces wireguard wg0 address 10.0.0.1/24
* set interfaces wireguard wg0 peer traveler-joe allowed-ips 10.0.0.2/32
* set interfaces wireguard wg0 peer traveler-joe public-key (wireguard PUB key)
* set interfaces wireguard wg0 port 51820
### Key-Gen:
* run generate pki wireguard key-pair install interface wg0
### Zone:
* set zone-policy zone VPN interface wg0
* set zone-policy zone VPN from LAN firewall name LAN-to-VPN
* set zone-policy zone LAN from VPN firewall name VPN-to-LAN
### Firewall:
* set firewall name VPN-to-LAN default-action drop
* set firewall name VPN-to-LAN enable-default-log
* set firewall name VPN-to-LAN rule 1 action accept
* set firewall name VPN-to-LAN rule 1 destination address 172.16.200.11
* set firewall name VPN-to-LAN rule 1 source address 10.0.0.2
***
* set firewall name LAN-to-VPN default-action drop
* set firewall name LAN-to-VPN enable-default-log
* set firewall name LAN-to-VPN rule 1 action accept
* set firewall name LAN-to-VPN rule 1 state established enable
