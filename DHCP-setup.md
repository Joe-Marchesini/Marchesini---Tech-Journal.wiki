# DHCP Windows Server setup
Setup of DHCP on a Windows Server using Server Manager on Domain Controller.  
Resource Used: https://www.techtarget.com/searchnetworking/tip/A-guide-to-Windows-DHCP-server-configuration

* On Domain Controller Server Manager:
  * Making a Windows Server a DHCP server:
    * Hover over Manage, select Add Roles and Features
    * Select desired server
    * Select DHCP in Roles section
    * Install
    * Authenticate server using admin account on Domain Controller
  * Adding DHCP tools to Domain Controller:
    * Hover over Manage, select Add Roles and Features
    * Select Domain Controller
    * Under Features, Remote Server Administration Tools, Role Administration Tools
      * Select DHCP Server Tools
  * Adding a DHCP scope:
    * Open DHCP Server Tools
      * Select DHCP server to be managed
      * Right click IPv4 select New Scope...
        * Setup IP range, default gateway, DNS server and any other desired DHCP features in your scope

* Set workstations to be managed by DHCP and enjoy!