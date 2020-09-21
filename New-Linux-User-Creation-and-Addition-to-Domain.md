## Adding elavated user

1. In the linux kernal enter the command - "useradd (username)"
2. Set password with command - "passwd (username)"
3. Move to administrator group (wheel) - "usermod -aG wheel (username)"

_Usermod adds user to group. -a appends to group. -G  removes from previous group. Wheel is the admin group._


## Adding linux host to domain

![image](https://user-images.githubusercontent.com/70924561/93820878-cd841480-fc2b-11ea-842c-edc9082622ea.png)

1. Go to the DNS Manager
2. Add host to forward lookup zone
3. Enter hostname and ip address
4. Be sure to create PTR record by checking the box