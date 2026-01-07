Let's use AI Assistant to aid us in crafting a new SIEM Detection Rule so we can raise alerts if this type of threat is detected in our environment in future.

### New SIEM Rule Query

1.  From our Threat Hunt case, copy a query to add to the Detection Rule from our last exercise. AI Assistant may have provided several options, go with the one that suits best. [![Screenshot 2024-10-10 at 1.50.05 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/de6c1fd4401b3646c4e7d8dac72011e2/assets/Screenshot%202024-10-10%20at%201.50.05%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/de6c1fd4401b3646c4e7d8dac72011e2/assets/Screenshot%202024-10-10%20at%201.50.05%E2%80%AFPM.png)
    
2.  Go to `Rules` > `Detection Rules (SIEM)` [![Screenshot 2024-10-10 at 1.50.58 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/949a54f06145c9dbab2a0ee6b54e9fd3/assets/Screenshot%202024-10-10%20at%201.50.58%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/949a54f06145c9dbab2a0ee6b54e9fd3/assets/Screenshot%202024-10-10%20at%201.50.58%E2%80%AFPM.png)
    
3.  Select `Create New Rule` [![Screenshot 2024-10-09 at 8.24.46 PM.png](../../../../_resources/Screenshot_202024-10-09_20at_208-1.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/b63fab6bfcb7c9e2efb8a9e4d1405d92/assets/Screenshot%202024-10-09%20at%208.24.46%E2%80%AFPM.png)
    
4.  Click on the `Custom Query` rule type [![Screenshot 2024-10-10 at 1.53.51 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/288c12ae54243c07d5a1bfa182a7ef9a/assets/Screenshot%202024-10-10%20at%201.53.51%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/288c12ae54243c07d5a1bfa182a7ef9a/assets/Screenshot%202024-10-10%20at%201.53.51%E2%80%AFPM.png)
    
5.  Paste the query from the Case into the `Custom query` bar of the new rule.
    
6.  Click `Continue` further down the page [![Screenshot 2024-10-10 at 1.54.25 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/d539b15a699fbf9bc5542a29db5a685a/assets/Screenshot%202024-10-10%20at%201.54.25%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/d539b15a699fbf9bc5542a29db5a685a/assets/Screenshot%202024-10-10%20at%201.54.25%E2%80%AFPM.png)
    
7.  Give the Rule a name based on your threat hunt hypothesis
    
8.  Reopen `AI Assistant` [![Screenshot 2024-10-10 at 1.58.12 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/a8b78dfffc33302e83be4136c027a274/assets/Screenshot%202024-10-10%20at%201.58.12%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/a8b78dfffc33302e83be4136c027a274/assets/Screenshot%202024-10-10%20at%201.58.12%E2%80%AFPM.png)
    
9.  Our `Threat Hunt` conversation should open
    
10. Copy/Paste this prompt to help you fill out additional details: `Based on the insights gained from our recent threat hunt, I need to create a new SIEM detection rule. Please assist by drafting a description for the rule, and investigation guide that includes triage steps for detected alerts, outlines potential false positives, and maps the rule to the appropriate MITRE ATT&CK tactics and techniques. Also, include any relevant reference links for further investigation`
    

### Rule Details

Detection Rules are more than just a scheduled query or search for malicious activity. Well written detection rules come with a clear description, information on what to do when the rule triggers, and aligns to known frameworks.

AI Assistant can help us write this content for us so we can add it to our new SIEM rule.

1.  In the AI Assistant response, click `Copy to clipboard` [![Screenshot 2024-10-10 at 2.02.19 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/b9311b342884f91d3b506a01d9d40066/assets/Screenshot%202024-10-10%20at%202.02.19%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/b9311b342884f91d3b506a01d9d40066/assets/Screenshot%202024-10-10%20at%202.02.19%E2%80%AFPM.png)
    
2.  Close AI Assistant and paste the response into the `Description` field. Field is expandable. [![Screenshot 2024-10-10 at 2.03.30 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/5463cdfdbe17cb8668fc4b08974d2aa3/assets/Screenshot%202024-10-10%20at%202.03.30%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/5463cdfdbe17cb8668fc4b08974d2aa3/assets/Screenshot%202024-10-10%20at%202.03.30%E2%80%AFPM.png)
    
3.  Copy/Paste the relevant rule details from the Assistant response into the various sections
    
4.  Expand `Advanced settings` to find the Investigation Guide, Reference URLs, False Positive Examples, MITRE ATT&CK threats. Severity, Risk scores, tags, etc can be whatever you like. [![Screenshot 2024-10-10 at 10.44.59 AM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/556601c6ba04860ae90525ad687fd703/assets/Screenshot%202024-10-10%20at%2010.44.59%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/556601c6ba04860ae90525ad687fd703/assets/Screenshot%202024-10-10%20at%2010.44.59%E2%80%AFAM.png)
    

Whilst some tweaking or editing may be needed, having all these details provided to us so we just have to copy and paste rather than format and craft ourselves is a real time saver.

5.  Schedule can be left as default and click `Continue`

Our Detection Rule should have an action when it fires. We can use Assistant to define one

1.  You should have the `Rule Actions` section opened after defining the Rule Details.
    
2.  Click `AI Assistant` to open our latest conversation [![Screenshot 2024-10-10 at 10.48.40 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/55486392a603d6eeb9e87e22d97df375/assets/Screenshot%202024-10-10%20at%2010.48.40%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/55486392a603d6eeb9e87e22d97df375/assets/Screenshot%202024-10-10%20at%2010.48.40%E2%80%AFAM.png)
    
3.  Copy/paste the following prompt into the converation: `Help me create a Kibana Alert Rule Action that uses the Rule action variables in my alert response. Include variables for the date, rule.name, kibana.alert.reason, the context.title and the context.hits` [![Screenshot 2024-10-10 at 2.08.15 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/fe5c62d701f084842cd4d848f3f026a6/assets/Screenshot%202024-10-10%20at%202.08.15%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/fe5c62d701f084842cd4d848f3f026a6/assets/Screenshot%202024-10-10%20at%202.08.15%E2%80%AFPM.png)
    
4.  Click `Submit`
    
5.  Copy the code block from AI Assistant to the clipboard with the `Copy to Clipboard` button [![Screenshot 2024-10-10 at 10.55.48 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/72f318f31db1ccddd76f66c85f858f39/assets/Screenshot%202024-10-10%20at%2010.55.48%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/72f318f31db1ccddd76f66c85f858f39/assets/Screenshot%202024-10-10%20at%2010.55.48%E2%80%AFAM.png)
    
6.  Close AI Assistant
    
7.  Back in the `Rule actions` screen, select the `Server log` action type. For the purpose of this workshop, we'll just use a connector that allows us to enter the response. In reality we'd use a connector such as `Email`, `Slack`, `Webhook`, etc. [![Screenshot 2024-10-10 at 11.02.59 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/79e81a780c2f35949f53dcd0c0d6acbe/assets/Screenshot%202024-10-10%20at%2011.02.59%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/79e81a780c2f35949f53dcd0c0d6acbe/assets/Screenshot%202024-10-10%20at%2011.02.59%E2%80%AFAM.png)
    
8.  Set the Connector name to `Alert Response - Your_Initials` and click `Save` [![Screenshot 2024-10-10 at 11.03.24 AM.png](../../../../_resources/Screenshot_202024-10-10_20at_201-7.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/81d92762264856f4575c8def7d7efbd7/assets/Screenshot%202024-10-10%20at%2011.03.24%E2%80%AFAM.png)
    
9.  Paste the Assistant Response into the `Message` field and click `Create & enable rule` [![Screenshot 2024-10-10 at 2.10.37 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/39e55f39df1c5b2ab24256f709de75c1/assets/Screenshot%202024-10-10%20at%202.10.37%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/39e55f39df1c5b2ab24256f709de75c1/assets/Screenshot%202024-10-10%20at%202.10.37%E2%80%AFPM.png)
    

And with that, we’ve now used AI to help us form our response action with relevant data for the notifications. [![Screenshot 2024-10-10 at 2.11.06 PM.png](../../../../_resources/Screenshot_202024-10-10_20at_202.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/10fc4aedb8904b5f9a6cf47b969ba230/assets/Screenshot%202024-10-10%20at%202.11.06%E2%80%AFPM.png)

You've reached the end of this portion of the workshop. Please click `Next` and wait for your Instructor.