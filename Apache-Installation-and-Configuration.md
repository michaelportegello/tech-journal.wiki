## Installing Apache
To install Apache enter the following command:
* yum install httpd

## Adding Ports
To verify the firewall is running enter the following command:
* firewall-cmd --stat

To add the port enter the following command:
* firewall-cmd --permanent --zone=public --add-port=(#)/(udp/tcp)

Reload the firewall:
*firewall-cmd --reload