Setup source: https://documentation.wazuh.com/current/quickstart.html

## Setup on Host Server
* sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
  * Wait for installation to complete
  * You will see outputted admin credentials
* Navigate to "https://[IP OF HOST SERVER]"

## Agent Setup on monitored systems:
* Setup group if desired in the Management section of wazuh GUI
* in wazuh GUI navigate to agent and input system specs
* add it to desired group
* then take commands given and run them on the desired system to be monitored
* refresh and enjoy