Initialize flash:

    1. Hold the mode putton for 15 seconds until you see an output

    2. Type "flash_init"

    3. boot -> "N"


Set new password:

    1. line console 0

    2. password <pass>

    3. login


Delete switch config file:

    1. del flash:config.text

    2. del flash:vlan.dat


Rename switch config file:

    1. rename flash:config.text flash:config.old


Reset password:

    1. conf t

    2. enable secret <new secret pass>

    3. line con 0

    4. password <new console pass>

    5. copy run start

    6. reload
