1. Update yum
2. sudo vim /etc/sysconfig/selinux {:wq to save and quit}
3. Change “SELINUX=enforcing” to “SELINUX=disabled”.
4. Save and exit the file. Then reboot the system.
5. reboot
6. Sudo wget https://github.com/prometheus/prometheus/releases/download/v2.30.0-rc.0/prometheus-2.30.0-rc.0.linux-amd64.tar.gz
7. useradd --no-create-home --shell /bin/false prometheus
8. https://www.fosslinux.com/10398/how-to-install-and-configure-prometheus-on-centos-7.htm
