Minicom set up - 

* Connect console cable from switch to PC
* command terminal - sudo minicom -s
* Press "A" to setup which serial port to use.  For our CentOS systems, it should be /dev/ttyUSB0  (that is a zero)
* Press "E" to change baud rate to 9600
* Escape back and press F to turn off hardware flow control
* "Save Setup to dfl"
* Select Exit - this will take you to the normal minicom session

Allowing telnet to access - 

Switch(config)#line vty 0 15

Switch(config-line)#exec-timeout 8 20

Switch(config-line)#logging synchronous

Switch(config-line)#login

Switch(config-line)#history size 15