Time standardization in logging with rsyslog can be done easily by commenting out a line in /etc/rsyslog.conf
* sudo nano /etc/rsyslog.conf
* comment out the line following "# Use default timestamp format" or something of that nature (changes from version to version)