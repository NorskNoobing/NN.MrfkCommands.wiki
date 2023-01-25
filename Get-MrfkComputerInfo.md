Get's the computerinfo of any given hostname or users computers. Output is in the following format:

![image](https://user-images.githubusercontent.com/39239702/214587508-da4ddbbf-1e59-4f42-ac8d-f361e6c23d65.png)

# Input options
## Hostname
Get computer by hostname
### Get single computer
Get a single computer by hostname.
```powershell
Get-MrfkComputerInfo -Hostname "HOSTNAME"
```
### Get multiple computers
Get multiple computers by hostname. It's recommended that we use piping, because it's faster than using foreach in this case.
```powershell
"HOSTNAME1","HOSTNAME2","HOSTNAME3" | Get-MrfkComputerInfo
```
```powershell
@("HOSTNAME1","HOSTNAME2","HOSTNAME3") | Get-MrfkComputerInfo
```
```powershell
[array]$Arr = "HOSTNAME1","HOSTNAME2","HOSTNAME3"
$Arr | Get-MrfkComputerInfo
```
## Username
The username option only allows for a single username as the input.
```powershell
Get-MrfkComputerInfo -Username "USERNAME"
```