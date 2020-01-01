## The powershell script header ##
The script header is required by the application to read and generate command-line argument input fields which are required by the script. A badly formated script header will cause the application to generate an error message and close. A script can have no command line input fields. Below is a list of requirements of the header:
* The script header must be the very first part of the script, no leading spaces.
* The script header must contain the _Description_ key, but values in quotation marks can be empty.
* The script header variables cannot contain spaces as the command line argument names must match the header variables.

## An example ##
```powershell
<#
Description          = "Demonstration of PsGui"
[username]User       = "The user ID"
[password]Password   = "The password."
[checkbox]Admin      = "Check if the user is an administrator."
[radiobutton]PC      = "Check if the user is using a PC."
[radiobutton]Mac     = "Check if the user is using a Mac."
[string]ComputerName = "The user's computer name"
[multiline]Bio       = "A text describing the user."
#>
param(
     $user,
     $password,
     $admin,
     $pc,
     $mac,
     $computerName,
     $bio
)

$isAdministrator = "is not"
if($admin -eq "true") {
	$isAdministrator = "is"
}

$computerType = ""
if($pc -eq "true") {
	$computerType = "PC"
} elseif($mac -eq "true") {
	$computerType = "Mac"
}

Write-Output "cust: User $($user) with password: $($password) $($isAdministrator) administrator."
Write-Output "cust: The user is using a $($computerType) for work with the computer name: $($computerName)."
Write-Output "cust: The user's bio is:`r`n$($bio)"

try {
	Get-ADUser -Identity "bob"
} catch {
	Write-Error -Message "This is an error message example." -TargetObject "Get-ADuser()"
}
```
## The result ##
[[images/PSGui2.png]][[images/PSGui3.png]]