# Configuration of pfsense firewall (fw01)
## vSphere "cabling" setup
Firewall is cabled to have two network adaptors, one to the WAN and another to the LAN, this allows the firewall to be the bridge between our LAN to the WAN.
* Network adaptor 1 is set to "SYS255-01-WAN"
* Network adaptor 2 is set to "SYS255-01-LAN-joseph.marchesini"
![image](https://user-images.githubusercontent.com/39593578/188337853-00075d62-ee95-4442-bebf-c1b4ef42d3d0.png)
## Firewall Interface assignment
This is where the WAN and LAN are hooked up to their respective em0 and em1 interfaces to be used by the firewall.
* Turn on and open the firewall through vSphere
* Enter option 1
  * Set WAN interface to em0
  * Set Lan interface to em1

![image](https://user-images.githubusercontent.com/39593578/188338058-0b378875-92b7-4d1c-84a4-fabe2c0f6f5c.png)
## Interface IP assignment
Now each interface, em0(WAN) and em1(LAN) will be set their respective IPs from the Network assignments given to us.
* Enter option 2
  * Select 1 for WAN
    * Enter WAN IP, ex. 10.0.17.104
    * Enter subnet, ex. 24
    * Enter Upstream Gateway, ex. 10.0.17.2
    * Bypass IPv6
    * No to HTTP, not secure

Now repeat for LAN
* Enter option 2
  * Select 2 for LAN
    * Enter LAN IP, ex. 10.0.5.2
    * Enter subnet, ex. 24
    * Bypass IPv6
    * No to HTTP, not secure

![image](https://user-images.githubusercontent.com/39593578/188338366-7908d097-7e6e-4b6e-9e1d-21f063147fab.png)

## Online Wizard setup for pfsense
This is where we enter our settings for the firewall using the online GUI.
* General Info
  * Enter a Hostname, ex. fw1-joe
  * Enter Domain name, ex. joe.local
  * Enter Primary DNS, 8.8.8.8
* WAN Interface
  * RFC1918 Networks setting: Uncheck "Block private networks from entering via WAN"
* Root Password
  * Set secure password, don't forget it!