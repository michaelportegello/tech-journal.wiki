# Installing DHCP

![image](https://user-images.githubusercontent.com/70924561/94496042-53223a00-01c1-11eb-9d09-0c7d68529af6.png)

Entering the following command in Powershell will initiate an install of the DHCP administrator tool.

# Managing DHCP

![image](https://user-images.githubusercontent.com/70924561/94496127-82d14200-01c1-11eb-8050-54d2e8eed709.png)

Within the Server Manager you will now have the DHCP tool to configure.

You will need to define the domain, the default gateway, scope of ip addresses and length of lease.

To view information on your DHCP you can enter the following command into Powershell.

![image](https://user-images.githubusercontent.com/70924561/94496325-0b4fe280-01c2-11eb-80f9-7c5e2db67499.png)

For more information on Windows Powershell commands: https://techcommunity.microsoft.com/t5/itops-talk-blog/how-to-manage-dhcp-using-powershell/ba-p/744461

# How to Add a Default Gateway

1. Navigate to your DHCP server
2. Enter the "scope options" menu
3. Check the third box called "Router 03"
4. Add the IP address of your desired default gateway
5. Apply, and hit "Ok"
6. You shoul now see a router in your scope of devices

You may need to restart the server to see this change.