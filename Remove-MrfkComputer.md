Removes the given hostname from AD and MECM.
# Single computer
```powershell
Remove-MrfkComputer -Hostname "HOSTNAME"
```
# Multiple computers
```powershell
"HOSTNAME1","HOSTNAME2","HOSTNAME3" | Remove-MrfkComputer
```
```powershell
@("HOSTNAME1","HOSTNAME2","HOSTNAME3") | Remove-MrfkComputer
```
```powershell
[array]$Arr = "HOSTNAME1","HOSTNAME2","HOSTNAME3"
$Arr | Remove-MrfkComputer
```