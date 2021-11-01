# Setup
First, we set up the Centos 8 box with nmtui, which we’ve used before. We set up the system initially with the configs:

IP: 10.0.5.123/24
Gateway: 10.0.5.2
DNS: 10.0.5.5
Domain: nilesh.local
Hostname Test-nilesh We then disabled SSH remote root login via the config file located at `/etc/ssh/sshd_config` and then changing the `PermitRootLogin` line from `yes `to `no`

`$service sshd restart` (Root for this)

# NMCLI
NMCLI is basically a command line NMTUI
`$nmcli d` (run this command to see whats connections)
`$nmcli con mod ens192 ip4 10.0.5.234/24`
`$nmcli con up ens192`(to save)
`$ip a`

# Cockpit
Cockpit is a powerful web-based GUI that allows admins to manage many aspects of their CentOS- or RHEL-based servers. Cockpit allows you to get a quick look at the system performance, view logs, manage storage, enable/disable firewall, configure various aspects of networking, create new user accounts, stop and start services, view SSH sessions, view diagnostic reports and kernel dumps, manage SELinux, update software, and access a terminal on the server. In other words, it's exactly what you need to manage your CentOS server.

With CentOS 7, you had to install Cockpit after the installation of the operating system. It wasn't a terribly challenging process, but it was yet another step you'd have to take to get your CentOS machine to a state where you didn't have to rely on secure shell and the command line to administer the platform--although every admin should be capable of doing just that.

To enable Cockpit-
`$systemctl enable --now cockpit.socket`
go to a web browser from a computer that is on the same network and AD.
`10.0.5.234:9090/system/terminal`
This will give us a terminal into ansible2

# Joining a Centos Machine to a Windows AD
Make sure that the networking is done properly.
`$realm join nilesh.local -U nilesh.khetrapal-adm`
`$sudo realm list`

## How to add WinAD admins to sudoers on cockpit
`$sudo visudo`
  scroll to bottom
`  %domain\ admins@nilesh.local ALL=(ALL) ALL`
save.

