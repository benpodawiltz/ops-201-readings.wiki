# pfSense - Open Source Firewall and Router Platform
 > pfSense is a free, customized distribution of FreeBSD that can turn an old computer into a full featured router and firewall.

1. Created in 2004 as part of mOnOwall project
2. Designed mainly to be installed on PCs instead of embedded devices; more flexibility and features
3. Adaptable to numerous applications from home router to firewall for large corporate networks
4. Includes many features often only found on expensive commercial routers

### Popular uses for pfSense
* LAN/WAN routers
* Internet cafes
* Wireless hotspot
* VPN router
* Firewall
* DHCP / DNS server
* Wireless access point
* Transparent Squid Proxy sever
* Multi WAN Router or Load Balancer
* DNS Blacklist
* Port Forwarding/NAT

## Why use pfSense instead of another router?
1. Customizable features for free!


## Embedded Installation
1. PC-engines, Soekris, Alix, and others
2. Good option for small, quiet power appliance to run your network
3. Download the embedded version of pfSense ~ designed to run on flash for storage
4. Special tweaks that extend life of storage media


## Getting Started
> https://youtu.be/Q0JFfpG4BWI
1. An old computer with at least 2 network cards installed
	a) LAN - connecting to your switch
	b) WAN - connects to your cable or DSL modem
2. pfSense LiveCD (download the ISO from the mirrors page, burn to blank disc)
3. Boot the LiveCD
4. pfSense console setup menu: select option 99 'Install pfSense to hard drive'
5. Select many of the default options as a general rule.
6. Once installation is complete, remove CD and reboot the computer
7. You want the system to boot from the internal hard drive you installed pfSwense onto at theis point so adjust your BIO as needed
8. Configuration - 'Enter your LAN interface name or 'a' for auto-detection'
9. Plug into ethernet cable into LAN port (for connecting to switch) and it should auto-detect
10. Option 2 'Set LAN IP Address' and enter the ip address and mask you want to set for your pfSense box
11. Enable DCHP
12. Access web interface for further configuration settings.
13. Trouble? Try to Ping the interface Ip address first

### Support Options
1. Support options available throguth the forums, amiling list and on IRC
2. BDS perimeter offers commercial support for enterprise environments
3. One-year subscription insludes 5 hours of support
4. Gain access to automatic backup of pfSense configuration

## Learning more
1. Check out the book; ___pfSense: The Definitive Guide___ by co-founder Chris Buechler

[Source: https://turbofuture.com/computers/Introduction-to-pfSense-An-Open-Source-Firewall-and-Router-Platform]
