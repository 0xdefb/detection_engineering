https://github.com/redcanaryco/invoke-atomicredteam
## Invoke-AtomicRedTeam 
is a PowerShell module to execute tests as defined in the atomics folder of Red Canary's Atomic Red Team project. The "atomics folder" contains a folder for each Technique defined by the MITRE ATT&CK™ Framework.
* * *
## Installation instruction
https://github.com/redcanaryco/invoke-atomicredteam/wiki/Installing-Invoke-AtomicRedTeam
Install Execution Framework Only
`Install-Module -Name invoke-atomicredteam,powershell-yaml -Scope CurrentUser`

Install Execution Framework and Atomics Folder
```
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing);
Install-AtomicRedTeam -getAtomics
```

![f1c3ccf2c22da142ff858be497cac15b.png](../../_resources/f1c3ccf2c22da142ff858be497cac15b.png)
Now is ready
![b0d8a612c56d02e8778b676e595a851d.png](../../_resources/b0d8a612c56d02e8778b676e595a851d.png)