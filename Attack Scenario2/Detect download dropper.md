## Detect event.dataset: zeek.http 
Aim to correlate download file activity.

1.Get parameter such as url.path, user.agentname, url.extension, source/desination ip


![9c1cd37324d0875568b23b6a6942400f.png](../../_resources/9c1cd37324d0875568b23b6a6942400f.png)


If you have seen something like this in corporate network, there would be a suspicious bat file circling around. It could be automation file used by system help desk or sys admin. 
## How to create alert

1.Create alert on bat file on abnormal port. but this can be bypass if the downloaded file is obfusicated from .bat to .txt for example. This alert has to be considered in context with other alerts around the same time to understand the incident as a whole picture.
![8b9f602b96fe712cf1d17e43946a151d.png](../../_resources/8b9f602b96fe712cf1d17e43946a151d.png)

`event.dataset: zeek.http and destination.port :8000 and url.extension : bat`
and subpress source.ip at 5 min.

Using Zeek HTTP data, we're looking at .bat file extensions on any destination port that isn't port 80

2.Whitelisting on some of sources or destinations
So that the bat file appears legitimate on servers hosted by admin and help desk in a good faith.
* * *
## Detect event.dataset: "windows.sysmon_operational" 
Aim to analyse process and command line in Windows.

1.Get parameter such as process.command_line, process.parent.command_line, process.parent.name
![18d4574b67069d0c622fec26aeacc439.png](../../_resources/18d4574b67069d0c622fec26aeacc439.png)

2.We can see killchain from 
2.1 bottom line: Victim click on testing.bat with process cmd.exe and excute code in powershell.
2.2 middle line: Shell code automatically execute payload shell.bat where locate in /temp
2.3 top line: shell.bat send reverse shell back to attacker.
![4fbc7f8356f5846e7d96b16f60ee127b.png](../../_resources/4fbc7f8356f5846e7d96b16f60ee127b.png)
## How to create alert
1.Instead of detect explicitly, we can do in more generic way. Alert generate when powershell is executed from the batch file. (middle line above)

`event.dataset: "windows.sysmon_operational" and process.command_line:powershell* and process.parent.command_line:*bat* and process.parent.name = cmd.exe`

![d1358bfae3151e7afae261c1f0d0dfda.png](../../_resources/d1358bfae3151e7afae261c1f0d0dfda.png)
and subpress is host.hostname at 5 min.

From looking at the sysmon operational logs, we're triggering on powershell running through a bat file execution.

2. Alert invoke-webrequest, a function of powershell. (in bottom line above). As the attacker may obfusicate download file from webserver by .txt, we will capture the OutFile in powershell.

`event.dataset: "windows.sysmon_operational" and process.parent.command_line:*Invoke-WebRequest* and process.parent.name:powershell.exe and process.command_line:*bat*`

![795ef49dcf1084997f6f3a5327e7b6b1.png](../../_resources/795ef49dcf1084997f6f3a5327e7b6b1.png)



3.detect reverse payload that crafting from msfvenom. (top line)
`event.dataset: "windows.sysmon_operational" and process.parent.name:*powershell* and process.command_line: *\"cmd.exe\"* and message : "*powershell -w hidden -nop -c $a='*"`

![7b37409387e0a4984be68ce8250585d8.png](../../_resources/7b37409387e0a4984be68ce8250585d8.png)


This is summary of rules: 4 rules for this scenario.
![7e4db193992a5a2471974107d247bc79.png](../../_resources/7e4db193992a5a2471974107d247bc79.png)
* * *


