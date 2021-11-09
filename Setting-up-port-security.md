Following the task list assigned in LAB 9-2 :

Task 1:
* Sudo minicom -s
* Unplug while holding mode until prompted
* Flash_init
* Dir flash:
* Del flash:config.text
* Del flash:vlan.dat
* boot


Task 2:
* Enable, config
* Hostname SW-1
* Banner unauthorized access is prohibited


* Line console 0
* Password xxxxxxx
* Login
* Service password-encryption
* Copy run start (from exit)
* Ip domain-name Foster202.com


Task 3:
* Username (name) privilege 15 secret 0 (xxxx)
* Crypto key generate rsa
* 1024
* Sh ip ssh
* Line vty 0 4
* Transport input ssh


Task 4:
* Int vlan 1
* Ip address 192.168.202.1 255.255.255.0
* No shutdown
* Copy running-config startup-config


Task 5:
* Vlan 1
* Name michael
* Interface range Gi2/0/1-20
* Switchport mode access
* Switchport access vlan 1


Task 6:
* Interface range Gi2/0/1-20
* Switchport port-security
* Switchport port-security maximum 1
* Switchport port-security mac-address sticky
