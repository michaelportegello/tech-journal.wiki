Command used to set a switch to be a root bridge

(The lower number is higher priority)

* spanning-tree vlan 1 priority 4096




Command used to set a switch to be a secondary root bridge

(The lower number is higher priority so don't set this to lowest)

* spanning-tree vlan 1 priority 4096



Command to set up PortFast on a switch

    SwitchA#config t

    SwitchA(config)#interface fastethernet 0/10

    SwitchA(config-if)#spanning-tree portfast

    SwitchA(config-if)#exit

    SwitchA(config)#
