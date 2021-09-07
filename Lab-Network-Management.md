Setting up SNMP management

1. Change network segment to lan
2. Open web01 and login
3. nmtui and set the ip, dns, gateway and hostname.
4. adduser (username)
5. passwd (username)
6. usermod -aG wheel (username) - for adding new account to sudo
7. Set up dns entries- AD, DNS manager, new host name in forward lookup zone called (random).LOCAL
8.nslookup to make sure dns entries are working.
9. go to web interface for pfsense and select snmp under services.
10. Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface.
11. Restart bsnmpd from status-services . 

Configuring network monitor
12. Change network segment
13. Turn on and boot
14. login and nmtui to set the ip, dns, gateway and hostname
15.Set up dns entries- AD, DNS manager, new host name in forward lookup zone called (random).LOCAL (Make sure ptr record is also created).
16.adduser (username)
17. passwd (username)
18. usermod -aG wheel (username) - for adding new account to sudo
19. nano /etc/ssh/sshd_config file
20.change permitrootlogin from yes to no
21. Add AllowUsers (username).
22. Save and exit.
23. Reset from console
24. From mgmt, connect using ssh. ssh (username)@ip
25. Pfsense needs a password change
26. Download net-snmp-utils sudo yum install net-snmp-utils -y
27.To use snmpwalk- snmpwalk -Os -c (Public string) -v2c (system name/ ip) system
28. Install snmp on web server
29.Make a backup for the conf file at /etc/snmp/snmpd.conf and create a new blank file for the changes to come.
30. com2sec myNetwork 10.0.5.0/24 SYS265
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none
31. sudo systemctl restart snmpd
32. sudo systemctl status snmpd
33.To use snmpwalk- snmpwalk -Os -c (Public string) -v2c (system name/ ip) system
Install snmp service on AD01
34. Open server manager and right click on ad01
35. Select add roles and features
36.Select snmp service and install
37. Install snmp tools under features on AD01
38. Right click ad01 and select computer management
39. If the firewall is blocking, go to AD01 and enter Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
40.In the computer management menu, under services go to snmp and open the security tab. Add community string and add nmon01 to be accepted packets from as a host.
41.Restart the service
42.use snmpwalk to get info.
43. sudo tcpdump -i ens192 port 161 -c10 -AAA





