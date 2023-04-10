# WireGuard VPN server setup on VYOS and client setup on Windows
## VYOS setup:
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
* set firewall name VPN-to-LAN

