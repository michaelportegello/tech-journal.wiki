Define VLANs:

    1. config

    2. vlan <#>

    3. name <name>

    4. exit

    5. show vlan brief


Configure interfaces:

    1. config

    2. interface range fastethernet/gigabit 0/x-x

    3. show vlan brief

Changing access/trunk ports:

    1. config

    2. interface range fastethernet/gigabit 0/x-x

    3. switchport mode trunk/access

    4. if needed - switchport trunk allowed vlan all (allow all vlans on switch to use trunk)