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

## Port Forwarding
* configure
* set nat destination rule [X] description "[DESCRIPTION]" _EX:"SSH->JUMP"_
* set nat destination rule [X] destination port [XX] _EX:22_
* set nat destination rule [X] inbound-interface eth0
* set nat destination rule [X] translation address [ADDRESS] _EX:172.16.50.4_
* set nat destination rule [X] translation port [XX] _EX:22_
* set nat destination rule [X] protocol [PROTOCOL] EX: tcp

## RIP setup
* set protocols rip interface eth[X]
* set protocols rip network [ADDRESS/SUBNET] _EX:172.16.50.0/29_

## Firewall zone config
* set zone-policy zone [ZONE1] interface [INTERFACE]
* set firewall name [ZONE1]-to-[ZONE2] default-action drop
* set firewall name [ZONE1]-to-[ZONE2] enable-default-log
* set zone-policy zone [ZONE1] from [ZONE2] firewall name [ZONE2]-to-[ZONE1]
### The following is an Example Usage of the commands above:
* set zone-policy zone WAN interface eth0
* set zone-policy zone DMZ interface eth1
* set zone-policy zone LAN interface eth2
* -
* set firewall name WAN-to-DMZ default-action drop
* set firewall name DMZ-to-WAN default-action drop
* set firewall name WAN-to-DMZ enable-default-log 
* set firewall name DMZ-to-WAN enable-default-log
* -
* set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
* set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
* commit
* save

## Firewall rule config
* set firewall name [ZONE]-to-[ZONE] rule [X] action accept
* set firewall name [ZONE]-to-[ZONE] rule [X] description [DESCRIPTION]
* set firewall name [ZONE]-to-[ZONE] rule [X] destination address [ADDRESS]
* set firewall name [ZONE]-to-[ZONE] rule [X] destination port [PORT]
* set firewall name [ZONE]-to-[ZONE] rule [X] protocol [PROTOCOL] EX: tcp
* -
* set firewall name [ZONE]-to-[ZONE] rule [X] state established enable
