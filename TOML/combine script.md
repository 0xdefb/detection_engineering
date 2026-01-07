```
import requests
import tomllib
import os

url = "https://raw.githubusercontent.com/mitre/cti/refs/heads/master/enterprise-attack/enterprise-attack.json"
headers = {
    'accept': 'application/json'
           
}

mitreData = requests.get(url, headers=headers).json()
mitreMapped = {}
# def getMapping(mitreData):

for object in mitreData['objects']:
    tactics = []
    if object['type'] == 'attack-pattern':
        if 'external_references' in object:
            for reference in object['external_references']:
                if 'external_id' in reference:
                    if ((reference['external_id'].startswith("T"))):
                        if 'kill_chain_phases' in object:
                            for tactic in object['kill_chain_phases']:
                                tactics.append(tactic['phase_name'])
                        technique = reference['external_id']
                        name = object['name']
                        url = reference['url']
                        if 'x_mitre_deprecated' in object:
                            deprecated = object['x_mitre_deprecated']
                            filtered_object = {'tactics': str(tactics), 'technique': technique, 'name': name, 'url':url, 'deprecated': deprecated}
                            mitreMapped[technique] = filtered_object
                        else:
                            filtered_object = {'tactics': str(tactics), 'technique': technique, 'name': name, 'url':url, 'deprecated': "False"}

alert_data = {}

for root, dirs, files in os.walk(r"C:\Users\Ben\Desktop\Script\custom_alert"):
    for file in files:
        if file.endswith(".toml"):
            full_path = os.path.join(root, file)
            print(full_path)
            with open(full_path,"rb") as toml:
                alert = tomllib.load(toml)
                filtered_object_array = []
                if alert['rule']['threat'][0]['framework'] == "MITRE ATT&CK":
                    for threat in alert['rule']['threat']:
                        technique_id = threat['technique'][0]['id']
                        technique_name = threat['technique'][0]['name']

                        if 'tactic' in threat:
                            tactic = threat['tactic']['name']
                        else:
                            tactic = "none"
                        
                        if 'subtechnique' in threat['technique'][0]:
                            subtechnique_id = threat['technique'][0]['subtechnique'][0]['id']
                            subtechnique_name = threat['technique'][0]['subtechnique'][0]['name']

                        else:
                            subtechnique_id = "none"
                            subtechnique_name = "none"

                        filtered_object = {'tactic': tactic, 'technique_id':technique_id, "technique_name": technique_name, "subtechnique_id": subtechnique_id}
                        filtered_object_array.append(filtered_object)
                        alert_data[file] = filtered_object_array

print(alert_data)
```