## Change user password
* configure
* set system login user [USERNAME] authentication plaintext-password [PASSWORD]
* commit
* save

## Configure of an ethX
* configure
* set interfaces ethernet eth[X] description [DESCRIPTION]
* set interfaces ethernet eth[X] address [ADDRESS/SUBNET]
* commit
* save

## Gateway
* configure
* set protocols static route 0.0.0.0/0 next-hop [GATEWAY ADDRESS]
* set system name-server [DNS SERVER(usually same as Gateway address)]
* commit
* save

## DNS Forwarding
* configure
* set nat source rule [X] description "[DESCRIPTION]" _EX:"NAT FROM MGMT to LAN"_
* set nat source rule [X] outbound-interface eth0
* set nat source rule [X] source address [ADDRESS/SUBNET] _EX:172.16.50.0/29_
* set nat source rule [X] translation address masquerade
* commit
* save
### To see nat rule (will only work if you have at least 1 nat rule made already)
* show nat source rule [X]

## RIP setup
* set protocols rip interface eth[X]
* set protocols rip network [ADDRESS/SUBNET] _EX:172.16.50.0/29_

## Firewall zone config
* set zone-policy zone [ZONE] interface [INTERFACE] EX: set zone-policy zone WAN interface eth0

