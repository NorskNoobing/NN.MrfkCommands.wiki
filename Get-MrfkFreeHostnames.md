# Examples
The function uses 3 parameters `Prefix`, `LocationCode`, and `Digits`, which are all mandatory. You could optionally pass the `Count` param in order to get that exact amount of free hostnames.

If the function is passed without the `Count` param, it'll output all free hostnames alphabetically based on the filter.
```powershell
Get-MrfkFreeHostnames -Prefix LT -LocationCode SADM -Digits 3
```

This outputs the alphabetically first free hostname.
```powershell
Get-MrfkFreeHostnames -Prefix LT -LocationCode SADM -Digits 3 -Count 1
```
# Parameters
## Prefix
The `Prefix` param has 3 options.
|Prefix|Type|
|---|---|
|LT|Laptop|
|PC|Desktop|
|TB|Tablet|

Note that the tablet naming is deprecated and atleast SADM doesn't use that naming on new tablet laptops.
## LocationCode
The `LocationCode` param is a shorthand for the location of the computer. This is set according to the MRFK naming scheme, so for example `Sentraladministrasjon` is `SADM`.
## Digits
The `Digits` param determines how many digits you'll use at the end of a hostname. Take for example `LT-SADM-001`, which uses 3 digits.
## Count
The `Count` param determines how many hostnames you want in the output. If you want to for example add 2 new machines to MECM, and therefore you need 2 hostnames, you can run the following.
```powershell
Get-MrfkFreeHostnames -Prefix LT -LocationCode SADM -Digits 3 -Count 2
```