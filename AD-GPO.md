## Creating an OU via powershell
`PS C:\> New-ADOrganizationalUnit -Name "UserAccounts" -Path "DC=FABRIKAM,DC=COM"`

## Deleting an OU via powershell (and any issues)\
`PS C:\> Remove-ADOrganizationalUnit -Identity "OU=Accounting,DC=FABRIKAM,DC=COM" -Recursive`
Make sure the Path is complete.

## Moving Items to a new OU (via powershell or gui)
`Move-ADObject –Identity "CN=$ComputerObject,CN=Computers,DC=domain,DC=com" -TargetPath "OU=Computers,OU=Computers,OU=domain,DC=domain,DC=com"`

## Searching the Event Log using Powershell
`Get-EventLog -LogName System -Newest 5`
https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-eventlog?view=powershell-5.1