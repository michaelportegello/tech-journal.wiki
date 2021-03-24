## What is nmcli?
nmcli is a Netowrk Manager Command Line Interface tool that allows for controlling the NetowrkManager and reporting its network status.
## Format
![image](https://user-images.githubusercontent.com/70924561/112380424-c06dde00-8cbf-11eb-9d5f-f2d94e7fdff0.png)
## Example commands
sudo nmcli con edit ens192

remove ipv4.addresses

set ipv4 addresses x.x.x.x/x

save, activate, quit, print

## Useful resources

https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/networking_guide/sec-Configuring_IP_Networking_with_nmcli