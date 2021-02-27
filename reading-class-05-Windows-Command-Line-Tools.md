# Windows Command Line Tools

## SMB Port + Ports 445 and 139 Explained
1. Server Message Block Protoco (SMB) client server communication protocol used for sharing files, printers, serial ports, and data on a network
2. Response-request protocol
3. access to pritner sharing, mail slots, named pipes on remote server
4. user of application can open, read, move, create, update files on remote server
5. Barry Feignenbaum at IBM in 1983
6. OG application on top of NetBios over TCP/IP Ip 139 and UDP ports 137 and 138
7. Microsoft merged SMB protocol with LAN Manager
8. !996 (CIFS) Common Internet File System
9. By 2000 MS Windows SMB to operated over port 445
10. __Chatty__ protocol
11. SMB 1.0 block-level rather than streaming protocol developed for smaller LANs
12. SMB 2.0  more efficient with down to 19 commands
13. SMB 3.0 introduced in win 8 and win server 2012 increase in security with end to end encryption and new AES based signing algorithmn

## SMB protocol dialects?

1. multiple dialects to meet evolving network requirements
2. Important implementations include:
	a) SMB 1.0 - file sharing in DOS client side caching mechanism
	b) Samba (1992) - open source implementation SMB protocol/MS Active Directory for Unix/Linus distros
	c) CIFS (1996) - MS SMB dialect for larger file sizes, transport TCP/IP sym links and hard links
	d) NQ (1998) - family of portable SMB client and server by Visuality systems
...and many, many others...

## What are ports 139 and 445?
*Port 139* smb dialects over NetBIOS
*Port 445* Newer versions of SMB after WIN 2000 on top of TCP stack, to allow communication over internet.

## How to keep port 139/445 secure

1. Not inherently dangerous
2. known issues
3. Open ports necessary for communication on internet
4. Become dangerous when service listening to the port is misconfigured, unpatched, vulnerable to xploits, or has poor net security rules
5. Wormable ports ~ SMB protocol uses open by default
6. Wanna cry ransomware attack zero-day exploit
7. Scans for systems vulnerable to EternalBlue exploit and then nstalls Double Pulsar, a backdoor tool and executes copy of itsefl
8. Buffer overflow to take control of system
9. automatically spreads
10. WIN released security update to prevent exploit

***secure port 139/445***

	avoid exposing ports 135-139 and 445 not safe
	patch everything and keep systems up to date
	no single point of failure
	use firewall or endpoint protection
	VPN
	VLANs
	Mac Address Filtering


	 
