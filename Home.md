Marchesini---Tech-Journal:

* Unique Notes:
ipconfig (Windows)
ipconfig /all (Windows)
ifconfig (Linux)
ip route show (Linux)


* Lab 1.1:
VMs:
-Start up VMware Workstation Window
-Click VM tab
-Start VM


* Lab 2.1:
Steps to boot your workstation to Kali:
-Plug the USB thumb drive
-Press power button on PC
-Once off press it again
-Spam f8 until boot menu appears, select "VenderCoProductMode"
-MultiBootUSB menu appears select "kali-linux-..."
-Kali menu appears select "Live (amd64)"

What steps do you take to change the IP address for in Kali?
What troubleshooting steps did you have to take to apply your IP changes?


* Lab 2.2:
Wireshark:
-Start wireshark
-Select eth0
-Start capture

ICMP Ping Request packet - is a packet that gets sent out when pinging. This works through a request and reply.


* Lab 3.1:
Admin Command Prompt:
-Right click command prompt and press run as admin.

Wireshark - ARP packets - Capture destination and source MAC addresses.


* Lab 3.2:
Kali MAC commands:
macchanger --help (See commands)
macchanger -s eth0 (See MAC addresses)
macchanger -m xx:xx:xx:xx:xx:xx eth0 (Change MAC address)


* Lab 4.1:
Packet Tracer download:
-Go to Cisco Website and find windowsx64 download
-Follow installer


* Lab 4.2:
Packet Tracer Switch command notes:
-Switch#
-If the prompt looks like:  Switch>,  then type enable to enter admin mode
-If the prompt looks like  Switch (config)#  type exit to get back to the basic mode for admin

show mac-address-table (Will display the switches MAC table)


* Lab 4.3:
Packet Tracer "Simulation Mode":
-By pressing simulation in the bottom right corner you activate this mode.
-This allows you to step through sending messages through a network you have create and make simulations of many different things to test your network.

Save configurations on routers:
-Open the router Router
-Config Tab
-Save NVRAM

Tips:
-Remember to turn on the router and its ports individually.


* Lab 5.1:
How did you connect to the edge router?
-By setting my IP address, subnet mask and default gateway.
-Then configuring the router to match.

Sign in to router:
-Open a web browser and go to 192.168.1.1. 1 point
-You should get a page saying that your connection is not secure.
-Click on the 'Advanced' button in the lower right, and then click the 'Add Exception' button that appears at the bottom of the page.
-In the new window that pops up, uncheck the 'Permanently store this exception' box in the lower left, and then click the 'Confirm Security Exception' button.
-You should now see the login page. Log in with the following credentials:
user:ubnt
password:ubnt

How did you configure the interfaces on your edge router?
-From the Dashboard Interfaces window, click "Actions" for the interface you want to change, and then click "Config".
-In the window that pops up, choose "Manually Define IP Address" in the Address drop-down menu.
-Assign the IPs

