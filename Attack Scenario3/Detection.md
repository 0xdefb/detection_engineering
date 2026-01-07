## Alert malicious powershell running and modified CurrentVersion\Run Registry path

This alert looks for .ps1 files added to autorun on bootup locations in the Windows Registry.

1.Intitial search on keyword "CurrentVersion" and event.dataset: "windows.sysmon_operational" 
2.Find interesting field such as key. path in registry.
![56bdb6bf1ab6c17290c6968ec95d892a.png](../../_resources/56bdb6bf1ab6c17290c6968ec95d892a.png)
`event.dataset: "windows.sysmon_operational" and registry.key:*CurrentVersion* and event.action: "RegistryEvent (Value Set)" and registry.data.strings:*ps1 and registry.path:*Microsoft\\Windows\\CurrentVersion\\Run*`

## Alert Syspicious File Written to Temp Directory
This alert looks for both specific files and file extensions written to a file path containing Windows\Temp\

1.Intitial search on keyword "History" and event.dataset: "windows.sysmon_operational" 
This alert we are focusing on creation of the file.
![60dc7113038263e2639cb5132d56404d.png](../../_resources/60dc7113038263e2639cb5132d56404d.png)
`event.dataset:"endpoint.events.file"  and event.action: (creation or overwrite) and file.name:(history or *.txt) and process.name:"powershell.exe" and file.path:*Windows\\Temp\\*`
![473c4ffd83e8eed108247f5e9b6e3827.png](../../_resources/473c4ffd83e8eed108247f5e9b6e3827.png)

## Alert Data Archive for Potential Exfil
This alert looks for .zip file being created in a file path containing Windows\Temp
`event.dataset:"endpoint.events.file"  and event.action: (creation or overwrite) and file.name:*zip and process.name:"powershell.exe" and file.path:*Windows\\Temp\\*`
![43a451ae65cda18d5dcf7e6ca27cd64f.png](../../_resources/43a451ae65cda18d5dcf7e6ca27cd64f.png)
![0f2f50cba9b20a9521777dc463ab7bda.png](../../_resources/0f2f50cba9b20a9521777dc463ab7bda.png)

## Alert Data Exfiltration observed via FTP
This alert looks for zip files being sent over FTP
`event.dataset:"zeek.ftp" and event.action : STOR and zeek.ftp.arg: *zip`

![02b0186479074c7703ce428ad315a28a.png](../../_resources/02b0186479074c7703ce428ad315a28a.png)

Suppress alerts by: destination.ip
![e570deb09fa6d99e91f6da09294a52fc.png](../../_resources/e570deb09fa6d99e91f6da09294a52fc.png)