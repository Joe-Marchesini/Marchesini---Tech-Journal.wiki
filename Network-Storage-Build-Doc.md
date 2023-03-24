This is a Build Doc for a Ceph cluster file system on CentOS 7 using only 1 system. System requires at least 2 free HDDs excluding the one the OS is installed on.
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
## cephadm setup and services install:
* curl --silent --remote-name --location https://github.com/ceph/ceph/raw/octopus/src/cephadm/cephadm
* chmod +x cephadm
* sudo ./cephadm add-repo --release octopus
* sudo ./cephadm install
* sudo cephadm install ceph-common
* sudo cephadm install ceph
## Ceph cluster setup:
* ip a (this is simply to see your IP address, for our use case we will setup the monitor on our docker virtual IP which should show up at the bottom as **docker0**)
* sudo cephadm bootstrap --mon-ip (desired mon-ip) --dashboard-password-noupdate --initial-dashboard-user admin --initial-dashboard-password <password>
* sudo ceph status (you should see a display of your cluster with "HEALTH_WARN")
## Ceph OSD setup:
* sudo ceph orch device ls (this is simply to see the available HDDs for OSD nodes)
* sudo ceph orch apply osd --all-available-devices
* sudo ceph osd crush rule dump (shows you available crushmaps)
* sudo ceph osd getcrushmap -o comp_crush_map.cm
* crushtool -d comp_crush_map.cm -o crush_map.cm
* vim crush_map.cm
  * near the bottom of the file you need to change the line:
    * step chooseleaf firstn 0 type **host**
  * To:
    * step chooseleaf firstn 0 type **osd**
* crushtool -c crush_map.cm -o new_crush_map.cm
* sudo ceph osd setcrushmap -i new_crush_map.cm
* sudo ceph status (cluster should now display "HEALTH_OK")
## Create RBD file system
* sudo ceph osd pool rbd
* sudo ceph osd pool applicaton enable rbd rbd
* sudo rbd create (name of rbd) --size (X)G
* (you can repeat this as many times as you like)
* sudo rbd list (displays rbds)