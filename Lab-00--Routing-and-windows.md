Our goal is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them

We started off this lab by setting up pfSense, which seemed to work much better than Opnsense, in that mine didn't break in the first 5 minutes. We then proceeded to set up WKS-01 in basically the same way we set it up last semester. Using the pfsense FW wizard we set up the domain and connected to it on wks01.
Set up for AD01 was a little different as it's now no longer a windows machine and instead is a windows server core machine. We installed Active Directory and Forest onto this machine. On the MGMT machine, we set up ADDS and DNS, along with 2 new domain users, one being an admin and the other being a normal user. We also created a reverse lookup zone for the 10.0.5 network and an A record along with a PTR record for fw01-nilesh, ad01, and mgmt01.

# Steps
IP = 10.0.17.115
WAN Default Gateway: 10.0.17.2
ad01: 10.0.5.5
mgmt01: 10.0.5.10
wks01: 10.0.5.100
web01: 10.0.5.200

FW01
1. On FW01 click edit and change Network Adapter 2 from WAN to LAN
  Load FW01
  Click 2
  Change the WAN IP to 10.0.17.115
  Change the LAN IP to 10.0.5.2
  Use 24 for subnet
  (Click no or enter for all other options)
  PROBLEMS ON FWO1: cant ping google
  
wks01  
2. On wks01 click edit and change Network Adapter 1 from WAN to LAN
Go to IPv4 protocols page and Select Use the following IP Address
    IP Address: 10.0.5.100
    Subnet mask: 255.255.255.0
    Default Gateway: 10.0.5.2
  Select use the following DNS server addresses
    Preferred DNS server: 10.0.5.5

## Configure PFSense
Go to Chrome and type in 10.0.5.2
Set up of pfsense
Step 2 
  Hostname: fw01
  Domain: nilesh.local
  Primary DNS Server: 8.8.8.8
Step 4
  RFC1918 Networks: deselect Block private networks from entering via WAN
Steo 6
  create password
  
Create New Local Admin
  type `lusrmgr.msc` in search bar
  ...
  ...
  PROBLEMS ON WKS01:
  Cant create new admin local group
  cant ping champlain or google
  
AD01
3. On ad01 click edit and change Network Adapter 1 from WAN to LAN 
`change pass`
`tyoe sconfig`
 ` IP:  10.0.5.5`
	`Netmask: 255.255.255.0`
	`Gateway: 10.0.5.2`
	`Preferred DNS: 10.0.5.5`
  `Computer Name:  ad01-yourname`
  Manual Windows Update
  
 click `8 `to change network settings
 Click `1`
 select `static`
 enter info
 select `2 `for preferred dns
 enter info
 select `4 `to exit to main part
 select `13 `to reboot
 serlect 15?? for exit command line
 Type `powershell`
 Type `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
 Type `Install-ADDSForest -DomainName nilesh.local`
 select A
 

MGMT - Join domain on AD01, do same with workstation (doublecheck)

MGMT01
4. On mgmt01 click edit and change Network Adapter 1 from WAN to LAN
log on and select ethernet settings 
MGMT01 should have the IP address of 10.0.5.10
gateway of 10.0.5.2
DNS should be set to the IP of ad01(10.0.5.5) 
Hostname should be mgmt01-firstname
Join it to yourname.local

...
Feature inst...all on MGMT

Domain Users
...

A lot of things went wrong with this lab, I looked at old labs from SYS255, I have some ideas of where I went wrong but there were also some issues with the vm, I tried to add the Domain users AD DS setting but got errors.
When trying to add ad01 server, it cant find it bcuz im on reg admin, need adm account, plus no other user option when i log out

# Words to study-
## Server Core
Windows Server Core is a minimal installation of Windows Server, lacking the normal UI that comes with Windows Server with Desktop Experience. Server Core has all of the capabilities of desktop experience, but without a traditional UI.
## Containerization
Basically, containerization is a slimmed-down alternative to a full virtual machine, which allows a vm to run on any suitable machine without any worries about dependency issues.
## DNS resource record
DNS Resource Records, or RR's, are units of information in DNS zone files. They're the fundamental building blocks of host-name and IP information. RR's come in many different types and formats.
