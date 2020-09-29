## Creating Users

* useradd <username> - creates user
* passwd <user> - assigns password

## Creating and Assigning Users Groups

* groupadd <new group name> - creates group
* usermod -a -G <groupname> <username> - assigns user to group

## Assigning Files Groups

* chgrp <group> <directory/file> - assigns group to directory / file
* chown <user> <directory/file> - assigns user to directory / file

## Changing Permissions

* chmod <u/g/o><+/-><r/w/x> <directory/file> - assigns a user or group or others privledges
* chmod -v <0-7><0-7><0-7> <directory / file> - assigns with an octel for each of the file user/group/other

## List Permissions

* ls -ld - lists for directory
* ls -l - lists for file