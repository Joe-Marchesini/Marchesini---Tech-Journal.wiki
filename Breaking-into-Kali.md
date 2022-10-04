Steps for Breaking in:
* Restart Kali
* Press space while its restarting
* Press E on "Kali GNU/Linux"
* Scroll down and add to the end of the "linux         /boot/vmlinuz-5..." line
  * Add: single init=/bin/bash
* Then press Cnt^x
* Once in the terminal enter the following commands:
  * mount -rw -o remount /
  * passwd
    * Enter new password
* To exit:
  * sync
  * umount /