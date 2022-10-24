# DHCP Windows Server setup
Setup of DHCP on a Windows Server using Server Manager on Domain Controller.
Resource Used: https://www.techtarget.com/searchnetworking/tip/A-guide-to-Windows-DHCP-server-configuration

* On Domain Controller Server Manager:
  * Making a Windows Server a DHCP server
    * Hover over Manage, select Add Roles and Features
    * Select desired server
    * Select DHCP in Roles section
    * Install
    * Authenticate server using admin account on Domain Controller
  * Adding DHCP tools to Domain Controller
    * Hover over Manage, select Add Roles and Features
    * Select Domain Controller
    * Under Features, Remote Server Administration Tools, Role Administration Tools
      * Select DHCP Server Tools