### Objectives

Initial goals:
* Handle several (4 or more) Network Card ports
* Bonding
* Bridging (for example to show a VM on the wider network)
* Change IPv4-address, IPv6-address, Netmask address, DNS address (primary and secondary), Gateway address
* Monitor bandwidth usage

Future goals:
* VLAN
* VPN
* Firewall

### Tentative Design

**Network dashboard**
![mockup](https://raw.github.com/cockpit-project/cockpit-design/master/network/networking.png)

![mockup](https://raw.github.com/cockpit-project/cockpit-design/master/network/networking-bond-new.png)

![mockup](https://raw.github.com/cockpit-project/cockpit-design/master/network/networking-bond.png)

![mockup](https://raw.github.com/cockpit-project/cockpit-design/master/network/networking-bridge-new.png)

![mockup](https://raw.github.com/cockpit-project/cockpit-design/master/network/networking-bridge.png)

![mockup](https://raw.github.com/cockpit-project/cockpit-design/master/network/networking-card.png)


### Relevant Art

* [OpenMediaVault - Network interface bonding ](http://www.youtube.com/watch?v=28ODeVFSiSo)
* [VSphere NIC teaming](http://youtu.be/Hx9FAo7_H2k) and [screenshot](https://communities.vmware.com/servlet/JiveServlet/showImage/2-2080020-21083/vSphere_ip_hash_config.JPG)
* [Windows Server 2012 network teaming](http://youtu.be/DgoJv4dMJL8)
* [GNOME Network Settings](https://wiki.gnome.org/Design/SystemSettings/Network)

### Comments

### See Also

* http://en.wikipedia.org/wiki/Virtual_LAN
* [Open filer GUI Interface & Bonded Network Interfaces](http://youtu.be/2x5ji-wAqys?t=4m18s)
* http://www.cisco.com/en/US/docs/ios/12_2/switch/configuration/guide/xcfvl.html
* [VLAN Concepts](http://www.youtube.com/watch?v=2hUUaG4o3DA)
* [VPN from Eli](http://www.youtube.com/watch?v=q4P4BjjXghQ)
* [How to set up a VPN Server on Windows Server 2012 ](http://www.youtube.com/watch?v=9qbpxKRb-94)
* [Some interesting use cases](http://www.ciscopress.com/articles/article.asp?p=680834)
* [Network bonding + bridging] https://access.redhat.com/site/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Deployment_Guide/s2-networkscripts-interfaces_network-bridge.html
* [NetworkManager on GNOME Wiki](https://wiki.gnome.org/Projects/NetworkManager)