# nmtui

To assist with the networking process nmtui will provide an interface for easy coniguration.

1. To bring up the GUI enter the command - nmtui

![image](https://user-images.githubusercontent.com/70924561/93817970-b93e1880-fc27-11ea-8692-c4dabda5b035.png)

2. Edit connection, select your desired interface, manual configuration

![image](https://user-images.githubusercontent.com/70924561/93818366-45504000-fc28-11ea-837d-a6777ae49b47.png)

3. Enter your desired IPv4 address, gateway, DNS server, and search domain.
4. To connect the IPv4 connection make sure there are x's at the bottom.

## Changing hostname within nmtui


![image](https://user-images.githubusercontent.com/70924561/93817970-b93e1880-fc27-11ea-8692-c4dabda5b035.png)

1. Set system hostname

## Adding elavated user

1. In the linux kernal enter the command - "useradd (username)"
2. Set password with command - "passwd (username)"
3. Move to administrator group (wheel) - "usermod -aG wheel (username)"

_Usermod adds user to group. -a appends to group. -G  removes from previous group. Wheel is the admin group._