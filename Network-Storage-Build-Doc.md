This is a Build Doc for a Ceph cluster file system on CentOS 7 using only 1 system.
# Build Instructions:
## Do basic setup:
* Hostname
* Network Setup
* Local admin account
* **Restart system**
## Installs and service startup:
* sudo yum update -y
* sudo yum install -y lvm2 docker ntp ntpdate ntp-doc python3 podman
* sudo ntpdate 0.centos.pool.ntp.org
* sudo hwclock --systohc
* sudo systemctl enable ntpd
* sudo systemctl start ntpd
* sudo systemctl enable docker
* sudo systemctl start docker