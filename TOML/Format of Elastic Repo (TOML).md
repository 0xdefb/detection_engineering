Elastic’s Detection Engine uses TOML mainly in rule development repositories (like the elastic/detection-rules GitHub repo

https://github.com/elastic/detection-rules
The GUI setup are formatted in TOML and all key values are essentially similar
![bfc60edb865197825473e7b02713ae30.png](../../_resources/bfc60edb865197825473e7b02713ae30.png)

https://github.com/elastic/detection-rules/blob/main/rules/windows/defense_evasion_msbuild_making_network_connections.toml
![64af4209caf0453411521391964081ab.png](../../_resources/64af4209caf0453411521391964081ab.png)
![1101764d49035f7b6fbcacd6443da1ef.png](../../_resources/1101764d49035f7b6fbcacd6443da1ef.png)

Steps: Aiming Create rules programatically and alert
1. Create CI/CD Pipeline which create documents in TOML
2.  Push them into Elastic portal via CI/CD Pipeline
* * *
YAML (TarraForm, Other SIEM such as Splunk)
https://yaml.org/
https://github.com/splunk/security_content
https://github.com/splunk/security_content/blob/develop/detections/endpoint/access_lsass_memory_for_dump_creation.yml