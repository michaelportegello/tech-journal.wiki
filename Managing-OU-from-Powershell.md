### Creating OU

New-ADOrganizationalUnit "{name}"

### Deleting OU

Get-ADOrganizationalUnit -filter "Name -eq '{name}' | Set-ADorganizationalUnit -ProtectedFromAccidentalDeletion $false

Get-AdOrganizationalUnit -filter "Name -eq '{name}' | Remove-ADOrganizationalUnit -Recursive

_We need to enter both of these commands to first turn off the deletion protection and then delete it recursivly._

### Moving Users/Computers

Move-ADObject -Identity "CN={computer name},OU={OU name},DC={domain name},DC={local/com}" -TargetPath "CN={name},DC={domain name},DC={local/com}