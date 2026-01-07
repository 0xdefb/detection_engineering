## Processes
Input > processing  > output
1.Input	: Souces can be from anyone.
	- Hunting, Intel, Response, Detection, Business units
2.Processing: Reatable processes.
	- Testing, Alert Creation, Alert tuning, documentations, knowledge transfer
3.Output: Incident response teams is the main "Customer"
	- Detection Documentation, Alerts for incident response, gap identification, metrics.

	**good processes creates good output (that's why it is repeatable.**
* * *
## Detection engineering workflow
1.Information gathering
- Initial requirements: Scope, context, criteria (tickets from anyone (Hunts, intel, IR, IT staffs))
- New log source: access right, vendor docs, contact of key persons
- Prioritization: Managing by risks??
  
2.Unit testing: confirm alert logic, repatable, gap identification (Complete?), tooling validation(runs properly in the SIEM or XDR?).
  - Review log source:Verify you’re using the correct log source(s).
  - Perform test: Generate or simulate test data that should trigger the alert.
  - Review data:Validate the results (alert triggered?, alert only when it should?, corrent enrichment?)
	
3.Alert Development
  - Initial query: Write a simple SIEM query that captures the suspicious activity you want to detect.Example: search for multiple failed logins from a single IP.
  - Refinment:Tune the query to remove noise and false positives.Add filters, thresholds, and time windows.Test against historical data to make sure you only catch true issues.
  - Enrichment: Add context to make the alert actionable with minimal manual hunting. Example, Threat intel (is IP malicious?), Asset data (is this a critical server?), User identity info (service account or human user?), Include key fields for investigation (hostname, geo-location, process name).
  - finalise: Deploy the alert as a formal SOC detection in production environment. severity level, response playbook. Documentation, monitor performance.

4.Documentation Creation
- Standardization: Stardard or format within your environment. For examples, Sigma: Format in splunk is YAML, Elastic TOML.
- Tools: Github/Gitlab/AzureDevOps, Python, https://uncoder.io/, https://socprime.com/

5.Peer Review / Handover
- DE peer review
- Incident response handover
- Doc uploaded
- Alert enabld
- Ticket closed.
	