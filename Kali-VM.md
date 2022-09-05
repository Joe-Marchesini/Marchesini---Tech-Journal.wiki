# Initial setup of Kali VM
## Google Remote Desktop setup
This is the setup of Google Remote Desktop to remote in to your Kali VM from any google browser.
* Login to Kali VM
* Start up google chrome
* Login to a gmail account, ideally one not directly attached to you.
* Go to: https://remotedesktop.google.com/access
* Follow steps to setup remote access
* Allow on device and set a pin you will remember
* To get on: On any computer, open google chrome and login to google account used in initial setup
* Go to: https://remotedesktop.google.com/access
* Click access machine
## Wireguard setup
This is the instruction of commands to install and setup Wireguard on your Kali VM
* Remote into Kali VM
* Open command line, Commands:
  * sudo apt install wireguard
  * y
  * sudo -i
  * cp /home/champuser/Desktop/wg0.conf /etc/wireguard
  * exit