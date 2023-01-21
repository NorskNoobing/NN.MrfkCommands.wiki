# Get-MrfkUserInfo
This is a function to quickly get the info on a user.

## Input options
All input options supports using wildcards. You can search for all users with the name Bob by running `Get-MrfkUserInfo -DisplayName "Bob*"`
### Username
```powershell
Get-MrfkUserInfo -Username "USERNAME"
```
### DisplayName
```powershell
Get-MrfkUserInfo -DisplayName "FULL NAME"
```
### MobilePhone
```powershell
Get-MrfkUserInfo -MobilePhone "11122333"
```
## Output options
These output options works regardless of what input option you've used.

### Userinfo
#### Input
```powershell
Get-MrfkUserInfo -Username "USERNAME"
```
#### Output
![WindowsTerminal_Pgpd1NGRY1](https://user-images.githubusercontent.com/39239702/213884501-ecf5234e-f734-498b-9ebe-2d423c2e85d0.png)
### Userinfo with computerinfo
This includes the computerinfo of all the computers that the user uses under the `Computers` key in the PSCustomObject. It's recommended to use this if you're processing the data in PowerShell.
#### Input
```powershell
Get-MrfkUserInfo -Username "USERNAME" -IncludeComputerInfo
```
#### Output
![WindowsTerminal_Ra61emWaIw](https://user-images.githubusercontent.com/39239702/213884521-999eda4f-7b42-472f-9123-4dc8d35b74a0.png)
### Userinfo with expanded computerinfo
This is the same as the `Userinfo with computerinfo` output, but it's more human readable. It's recommended to use this if you want to quickly display all the relevant info.
#### Input
```powershell
Get-MrfkUserInfo -Username "USERNAME" -IncludeComputerInfo -ExpandComputerInfo
```
#### Output
![WindowsTerminal_IDePswGqFN](https://user-images.githubusercontent.com/39239702/213884527-f56e92af-218c-4f35-9d5b-939ebd7a67b2.png)