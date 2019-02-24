## The powershell script header ##
The script header is required by the application to read and generate command-line argument input fields which are required by the script. A badly formated script header will cause the application to generate an error message or crash. A script can have no command-line input fields. Below is a list of requirements of the header:
* The script header must be the very first part of the script, no leading spaces.
* The script header must contain the _Description_ and _Header_ keys, but values in quotation marks can be empty.
* The script header variables cannot contain spaces as they will be translated to corresponding script variables, the variables are case insensitive.

## An example ##
```powershell
<#
Description = "A powershell test-script for a GitHub Wiki-page!"
Header = "Wiki-Script"
[username]AdminUser = "The administrator username."
[password]AdminPassword = "The administrator password."
[string]ComputerName = "A computer name."
[int]Age = "Age in days"
[multiline]Joke = "A good joke."
#>

param(
     $adminUser,
     $adminPassword,
     $computerName,
     $age,
     $joke
     )
     
$numDaysInAYear = 365
$ageYears = $age / $numDaysInAYear

Write-Output "$($adminuser) is the username belonging to our IT-administrator. His password
seems to be $($adminpassword), which is not very secure... Our administrator's
computer name is $($computerName) and the computer has lasted for $($ageYears)
years now. Our computer administrator's favourite joke: $($joke)"
```
## The result ##
[[images/PSGui2.png]][[images/PSGui3.png]]