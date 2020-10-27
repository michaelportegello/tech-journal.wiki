## Realmd
To install realmd enter the following command:
* sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

To join user to domain enter the following command:
* realm join --user=domain-admin-username@domain.name domain.name

To confirm that you have joined the domain enter the following command:
* realm list