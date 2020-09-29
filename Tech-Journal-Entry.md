# DHCP Release Packet

* Source is from Wks01 to Dhcp server

![image](https://user-images.githubusercontent.com/70924561/94498252-b1521b80-01c7-11eb-82d8-b20c8882d8d1.png)

* UDP packet traveling from Port 68 to Port 67

![image](https://user-images.githubusercontent.com/70924561/94498400-055d0000-01c8-11eb-9bf6-f1223523813e.png)

* DHCP Release packet contrains messege type of "Boot Request"

# DHCP Offer Packet

* Travels from Port 67 to Port 68 using UDP

![image](https://user-images.githubusercontent.com/70924561/94498154-73ed8e00-01c7-11eb-9552-5deab7391632.png)

* Source is from Dhcp server to WKS01

![image](https://user-images.githubusercontent.com/70924561/94498089-3b4db480-01c7-11eb-8c1c-da98b86aac8f.png)

* Offer packet messege is a "Boot Reply"

![image](https://user-images.githubusercontent.com/70924561/94498184-8667c780-01c7-11eb-8f35-c3f228f8bb0b.png)

# DHCP ACK Packet

* Source is from the Dhcp server, destination is the client (Wks01)

![image](https://user-images.githubusercontent.com/70924561/94498453-30475400-01c8-11eb-8041-010d4ac66fb3.png)

* UDP packet from port 67 of the server to port 68 on the client

![image](https://user-images.githubusercontent.com/70924561/94498521-6258b600-01c8-11eb-8078-8c1e4cc381e1.png)

* The ACK packet contains the messege "Boot Reply (2)"
