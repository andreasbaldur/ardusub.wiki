```bash
$ sudo nano /etc/network/interfaces
allow-hotplug eth1
auto eth1
iface eth1 inet static
   address 10.0.0.10
   netmask 255.255.255.0

$ sudo ifdown eth0 && sudo ifup eth0
```