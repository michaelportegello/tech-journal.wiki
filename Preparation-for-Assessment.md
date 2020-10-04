# fw01 Set up

Reference [tech journals](https://github.com/michaelportegello/tech-journal/wiki/Using-PfSense)

### Setting up Network Adapters

* Assign fw01 network adapter to WAN and the second adapter to LAN-michael.portegello

### Assigning Interfaces

* Assign em0 to WAN and em1 to LAN

     * Do not configure VLANs

### Configuring IP address

* Assign em0 (WAN) 10.0.17.111
    * Do not use DHCP to configure IPv4
* Assign 10.0.17.2 as gateway and IPv4 name server

* Assign em1 (LAN) 10.0.5.2
    * Do not use DHCP to configure IPv4

### wks01 Configuration

* Network adapter 1 should be LAN-michael.portegello
* Change hostname within settings to wks01-michael
* Change network configuration to match previous tech journal in reference
* Configure pfsense to match the following [tech journal](https://github.com/michaelportegello/tech-journal/wiki/Using-PfSense)

# ADDS
* Cable ad01 to LAN-michael

### Server Manager
* Within server  manager change the following:
    * IP address - 10.0.5.5
    * Netmask - 255.255.255.0
    * Gateway - 10.0.5.2
    * DNS - 10.0.5.2
    * Enable discoverability when prompted
    * Change timezone
    * Change computer name - ad01-michael
* Reboot

### ADDS
Referance the following [tech journal](https://github.com/michaelportegello/tech-journal/wiki/Setting-up-ADDS/) to set up and install ADDS

Referance the following [tech journal](https://github.com/michaelportegello/tech-journal/wiki/Managing-a-DNS) to set up forward and reverse look up zones.

Referance the following [tech journal](https://github.com/michaelportegello/tech-journal/wiki/Creating-and-Assigning-Users) to add admin and regular user.

### Adding wks01
* Change wks01 DNS to 10.0.5.5

Referance the following [tech journal](https://github.com/michaelportegello/tech-journal/wiki/Creating-and-Assigning-Users) to add a system to a domain.

## DHCP01 addition to domain

Referance the following [tech journal](https://github.com/michaelportegello/tech-journal/wiki/Setting-up-the-Network) for utilizing nmtui.

Match these network settings

![image](https://user-images.githubusercontent.com/70924561/95025772-230fe680-065a-11eb-96f9-86460e051272.png)

Add dhcp01-michael to domain wih the following for [tech journal](https://github.com/michaelportegello/tech-journal/wiki/New-Linux-User-Creation-and-Addition-to-Domain) for referance. (ip address is 10.0.5.3)

### DHCP

Remote Access the DHCP server from AD01 with the following [tech journal](https://github.com/michaelportegello/tech-journal/wiki/Remote-Access) for referance.

Install DHCP onto the server with the following [tech journal](https://github.com/michaelportegello/tech-journal/wiki/Configuring-DHCP-on-Linux) for referance.

Change networking on WKS01 to use dynamic addressing instead of static.

![image](https://user-images.githubusercontent.com/70924561/95025622-2eaedd80-0659-11eb-9236-a26e446ca956.png)

ipconfig /all should now display a DHCP server.

Adding DHCP on windows to change lease time (1 hour - max 4 hours): [https://github.com/michaelportegello/tech-journal/wiki/Managing-DHCP-on-Windows](https://github.com/michaelportegello/tech-journal/wiki/Managing-DHCP-on-Windows)