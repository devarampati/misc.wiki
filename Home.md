### Two level SSH tunneling
1. Host1: ssh -N -f -L localhost:8883:localhost:8881 root@<dest>
2. Host2: ssh -N -f -L localhost:8881:localhost:8888 root@<host1>
### Change ssh port
* Add port number in  /etc/ssh/sshd_config
* restart service sshd restart
### Format HD
* sudo parted /dev/sd<c> mklabel gpt
* sudo parted -a opt /dev/sd<c> mkpart primary ext4 0% 100%
* sudo mkfs.ext4 -L <diskname> /dev/sd<c1>
* sudo mkdir -p /mnt/<disk2>
* sudo mount -o defaults /dev/sd<c1> /mnt/<disk2> 
* echo "LABEL=<diskname> /mnt/<disk2> ext4 defaults 0 2" >> sudo /etc/fstab
* reboot
### C++11
* sizeof string  - 32
* sizeof Vector - 24
* no change in sizeof due to addition of class or friend class
* sizeof parent gets added to the child for inheritance 

### PBS commands
* lshosts

* bhosts

* bsub

* lsid

* bjobs

* bqueues

* bsub

* bkill

* bpeek
