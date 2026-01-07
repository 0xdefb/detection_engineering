Defining Defensive Security Functions
1.Threat intelligence	:	Processes IOCs, Analyse trends of attack and Adversaries.

2.Threat hunting			: Looking for bad activities in the system, Finds gap.

3.Detection Engineering	: Create custom alerts for incident response team, creates unit tests to confirm working detections and capabilities.

4.Incident response		:  Responds to vendor based alerts, provide feedback to other teams.
* * *

SOC involves all multiple inter-related disciplines above.
Incident response reacts alerts that Detection engineering creates.
* * *
Relationship amongs Logs, SIEM and roles
```
Firewall/Proxy logging | | | Security alerts |DE, IR  
Endpoint logging |----------->>>| | Dashboards | DE,IR,Hunt,Intel  
Email logging |----------->>>| SIEM | Queryring |DE,IR,Hunt,Intel  
Application logging | | | Case managment |     ,IR,
```

Security tooling and logs are a key component to security operations.
