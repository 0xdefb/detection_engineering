### New SIEM Rule Query

Let's start creating a new Detection Rule. We’ll use AI Assistant to provide us the details based on our description of what observed behaviour we want to find. For this workshop, we'll be trying to detect Living off the Land Attacks that leverage `certutil.exe`.

Living off the land (LOTL) attacks leverage trusted system utilities like certutil to evade detection, commonly using it for downloading or decoding malicious files while blending in with legitimate activity.

1.  Go to `Rules` > `Detection Rules (SIEM)` [![Screenshot 2024-10-09 at 8.23.35 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/3373e4a915bd01a6c71d69224f26dae6/assets/Screenshot%202024-10-09%20at%208.23.35%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/3373e4a915bd01a6c71d69224f26dae6/assets/Screenshot%202024-10-09%20at%208.23.35%E2%80%AFPM.png)[![Screenshot 2024-10-09 at 8.24.09 PM.png](../../../../_resources/Screenshot_202024-10-09_20at_208.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/5837ec466cce97bede4894df617bebca/assets/Screenshot%202024-10-09%20at%208.24.09%E2%80%AFPM.png)
    
2.  Select `Create New Rule` [![Screenshot 2024-10-09 at 8.24.46 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/b63fab6bfcb7c9e2efb8a9e4d1405d92/assets/Screenshot%202024-10-09%20at%208.24.46%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/b63fab6bfcb7c9e2efb8a9e4d1405d92/assets/Screenshot%202024-10-09%20at%208.24.46%E2%80%AFPM.png)
    
3.  Click on the `Custom Query` rule type and Open `AI Assistant` from the top right corner of Kibana [![Screenshot 2024-10-09 at 8.25.28 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/ccf0a53de4895dc82a2ed6f817a8b24d/assets/Screenshot%202024-10-09%20at%208.25.28%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/ccf0a53de4895dc82a2ed6f817a8b24d/assets/Screenshot%202024-10-09%20at%208.25.28%E2%80%AFPM.png)
    
4.  Click on `New Chat` and then change the title to `Detection Rule - Initials` [![Screenshot 2024-10-09 at 8.27.45 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/047a2e4c8beccc1c8dcda9a9674d509c/assets/Screenshot%202024-10-09%20at%208.27.45%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/047a2e4c8beccc1c8dcda9a9674d509c/assets/Screenshot%202024-10-09%20at%208.27.45%E2%80%AFPM.png)
    

We need to setup the 'Knowledge Base' before we begin using the AI Assistant. Knowledge Base allows us to pass the context of our Open Alerts, Elastic Security Labs Blog Posts, and documentation for ES|QL so AI Asssitant can make use of it using the Retrieval Augmented Generation (RAG) Technique.

5.  Click the `Setup Knowledge Base` button and wait for it to finish.
    
6.  Open the Assistant Settings by clicking on the cog in the right corner [![Screenshot 2024-10-09 at 8.31.14 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/01b246976f0779b7693a1a86ea3cc542/assets/Screenshot%202024-10-09%20at%208.31.14%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/01b246976f0779b7693a1a86ea3cc542/assets/Screenshot%202024-10-09%20at%208.31.14%E2%80%AFPM.png)
    
7.  Create a new System Prompt called `Detections Authoring`
    
8.  Create a ‘Detections Authoring’ System Prompt: `You are a helpful, expert assistant in creating SIEM Detection Rules and who also answers questions about Elastic Security. You will work with me to produce queries for my new Detection Rule. If you answer a question related to Elastic KQL, EQL,or ES|QL, it should be immediately usable within Elastic.` [![Screenshot 2024-10-09 at 8.31.59 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/98a0275140700d1ed179f05abf45fd45/assets/Screenshot%202024-10-09%20at%208.31.59%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/98a0275140700d1ed179f05abf45fd45/assets/Screenshot%202024-10-09%20at%208.31.59%E2%80%AFPM.png)
    
9.  Leave the Settings window open.
    

### Quick Prompt - Query Generation

Quick Prompts are a useful way to repeatedly use the same AI Assistant prompts. Let's use a quick prompt to help us create our new detection query given this is a task we'll likely repeat in future.

10. Select `Quick Prompts` to add a new quick prompt `Detections - Query Generation`
    
11. Copy/Paste the following prompt into Assistant and click Save: `Assist me in creating a new SIEM Detection rule that identifies a living off the land attack using the 'certutil' application within our network. Your task is to give me the elastic KQL query based on known methods this type of attack utilizes, and use the Elastic Common Schema ECS for the field names.` [![Screenshot 2024-10-09 at 8.34.04 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/90ea5495551b87188cd5c3c3c122ea64/assets/Screenshot%202024-10-09%20at%208.34.04%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/90ea5495551b87188cd5c3c3c122ea64/assets/Screenshot%202024-10-09%20at%208.34.04%E2%80%AFPM.png)
    

> Note
> 
> For the sake of this workshop, the quick prompt is very specific to a certain attack method. You could write these to be more open and pass more specific details yourself.

12. Go back to your conversation you created and select the new System Prompt in the `Select Prompt` menu [![Screenshot 2024-10-09 at 8.38.05 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/17a6c689b0c61caf270332de2631b92b/assets/Screenshot%202024-10-09%20at%208.38.05%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/17a6c689b0c61caf270332de2631b92b/assets/Screenshot%202024-10-09%20at%208.38.05%E2%80%AFPM.png)
    
13. Select the new `Quick Prompt` for `Detection - Query Generation` and click the blue `Submit` button [![Oct-09-2024_at_20.39.31-image.png](../../../../_resources/Oct-09-2024_at_20.39.31-image.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/eef94dc1aa953db67b4c52f5d38e7eeb/assets/Oct-09-2024_at_20.39.31-image.png)
    
14. Copy the prompt response for the KQL query, close AI Assistant to go back to the `Create new rule` screen. Your response likely won't match the screenshot exactly, but you should get a code block with the `Copy to Clipboard` icon [![Screenshot 2024-10-09 at 8.42.37 PM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/3947dc589a88400d54f151c2fbb83f62/assets/Screenshot%202024-10-09%20at%208.42.37%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/3947dc589a88400d54f151c2fbb83f62/assets/Screenshot%202024-10-09%20at%208.42.37%E2%80%AFPM.png)
    
15. Leave the Index Patterns as is, and paste the KQL query into the `Custom query` bar and click `Continue` [![Screenshot 2024-10-10 at 9.12.15 AM.png](../../../../_resources/Screenshot_202024-10-10_20at_209.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/41b3191a47ef4294ef3e380556c04a3c/assets/Screenshot%202024-10-10%20at%209.12.15%E2%80%AFAM.png)
    

You've reached the end of this Exercise. Please wait for the rest of the attendees to finish before proceeding and let the instructor know you are done this Exercise.