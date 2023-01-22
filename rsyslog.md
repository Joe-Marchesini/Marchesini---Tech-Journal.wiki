## Set Up:
* sudo yum install rsyslog
* sudo systemctl enable rsyslog
* sudo systemctl start rsyslog.service
### Firewall Port Open
* sudo firewall-cmd --permanent --zone=public --add-port=514/udp
* sudo firewall-cmd --permanent --zone=public --add-port=514/tcp
### /etc/rsyslog.conf Uncomment
* sudo nano /etc/rsyslog.conf
* Uncomment section for "Provide UDP syslog reception"
* Uncomment section for "Provide TCP syslog reception"
### Restart rsyslog
* sudo systemctl restart rsyslog.service