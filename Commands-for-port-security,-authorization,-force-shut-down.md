Enable sticky

    1. enable, conf t, select interface range

    2. switchport port-security

    3. switchport port-security mac-address sticky


See port security info

    1. show port-security interface

    2. show port-security interface fastethernet 0/x

    3. show port-security address

    4. show running-config


Allow authorized machines post shutdown

    1. interface fastethernet 0/x

    2. shutdown

    3. no shutdown

Shut down a range of ports

    1. int range fastethernet 0/x-x

    2. shut