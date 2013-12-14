# FAQ Imported from Trac

# Hardware
## What kind of Wireless AP do I need? 
You need a ​[Wireless Access Point](http://en.wikipedia.org/wiki/Wireless_access_point), not a ​[Wireless Router](http://en.wikipedia.org/wiki/Wireless_router). Some Wireless Routers can act as a Wireless Access point by disabling DHCP, and using the LAN port (not the WAN port) to plugin to the Hotspot server. A Wireless Access Point operates at Layer 2 of the ethernet, and while it may have an ip address itself (to change settings), it doesn't handle DHCP requests or do any routing as such.

# Software
## How do I create vouchers for selling 
There is no difference between users and vouchers. Simply create a group with the settings you want to apply to your vouchers, then use "Batch Users" to create the number of vouchers you want. You can also print from Batch Users.

## How do I turn off Automatic updates 
Edit /etc/cron.daily/grase-repo and put an "exit 0" before the part you want to skip. Usually this will be before the apt-get line, so that the repository details are kept correct. You may need to repeat this after an update to grase-repo is installed. You can still do manual updates with "apt-get update; apt-get upgrade" although sometimes we release new packages that components depend on, and then you may need an "apt-get dist-upgrade" or manually force the install of the package that has been kept behind.

## Quick Start list for Confident System Admins 
Only setup the WAN network interface, do not setup the LAN network interface, it must be left without any settings (no ip, no netmask, etc)
Do not setup a firewall until after everything is running as the Grase Hotspot will setup it's own firewall
Do not setup things like Squid, as the Grase Hotspot packages will handle this