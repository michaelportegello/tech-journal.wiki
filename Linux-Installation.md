**Installation:**

> sudo yum install net-snmp-utils

> If you're yum is having trouble with finding the repo make sure you can ping the internet.

> Now that snmp is installed you can navigate to it's config page at /etc/snmp/snmpd.conf.

**After editting the page you want to start/enable the service:**

> systemctl enable snmpd
> systemctl status snmpd

**Add operating port to firewall:**

> firewall-cmd --permanent --zone=public --add-port=161/udp

**More Information**

> After looking for some more information and uses on snmp I came accross [this video and tutorial.](https://medium.com/cloud-guru/snmp-configuration-on-linux-snmpd-conf-net-snmp-92b44ecdee1e)
> The guide tells lots of useful information and goes in depth on some of the uses.