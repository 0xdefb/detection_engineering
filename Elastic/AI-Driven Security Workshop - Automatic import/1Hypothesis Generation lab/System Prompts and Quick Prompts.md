We can use System Prompts and Quick Prompts for repeatable context to pass to AI Assistant.

1.  From the Security Overview screen, open AI Assistant [![Screenshot 2024-10-10 at 12.37.50 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/02cc48b159d83e3cf9ccc9030ed01153/assets/Screenshot%202024-10-10%20at%2012.37.50%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/02cc48b159d83e3cf9ccc9030ed01153/assets/Screenshot%202024-10-10%20at%2012.37.50%E2%80%AFPM.png)
    
2.  Go into the AI Assistant Settings [![Screenshot 2024-10-10 at 12.38.29 PM.png](../../../../_resources/Screenshot_202024-10-10_20at_201-2.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/b54471f500da31d743b5d5a14884e525/assets/Screenshot%202024-10-10%20at%2012.38.29%E2%80%AFPM.png)
    
3.  Click on **System Prompts**
    
4.  Create a **System Prompt** called `Threat Hunt`
    
5.  Copy/Paste the following prompt into the **System Prompt** `You are a helpful, expert assistant in Threat Hunting who also answers questions about Elastic Security. You will work with me to produce material related to Threat Hunting. If you answer a question related to Elastic KQL, EQL,or ES|QL, it should be immediately usable within an Elastic Security timeline.` [![Screenshot 2024-10-10 at 12.41.32 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/aa4c6ee8fa31e6e5d48729a810bed450/assets/Screenshot%202024-10-10%20at%2012.41.32%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/aa4c6ee8fa31e6e5d48729a810bed450/assets/Screenshot%202024-10-10%20at%2012.41.32%E2%80%AFPM.png)
    
6.  Select **Quick Prompts** to add a new quick prompt `Threat Hunt - Hypothesis`
    
7.  Copy/Paste the Prompt into the quick prompt: `Assist me in initiating a threat hunt focused on identifying a living off the land attack using the 'certutil' application within our network, as highlighted in recent threat intelligence reports. Your task is to draft a detailed hypothesis in markdown format, which will serve as the foundation for our investigation. This hypothesis should consider known behaviors and tactics of threat actors. Make sure to use valid json newline characters.`
    
8.  Click `Save` [![Screenshot 2024-10-10 at 12.42.55 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/4470b74f661d179c8c325189b9d70a98/assets/Screenshot%202024-10-10%20at%2012.42.55%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/4470b74f661d179c8c325189b9d70a98/assets/Screenshot%202024-10-10%20at%2012.42.55%E2%80%AFPM.png)
    

We need to create a new conversation to track out Threat Hunt responses.

1.  Click `New Chat`
    
2.  Rename the conversation `Threat Hunt - Your_Initials - DD/MM/YYYY` [![Screenshot 2024-10-10 at 12.44.35 PM.png](../../../../_resources/Screenshot_202024-10-10_20at_201-3.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/f87576acd8d2fe723a20660e7c7060a6/assets/Screenshot%202024-10-10%20at%2012.44.35%E2%80%AFPM.png)
    
3.  Select the new **System Prompt** [![Feb-24-2025_at_10.49.27-image.png](../../../../_resources/Feb-24-2025_at_10.49.27-image.png)](https://play.instruqt.com/assets/tracks/chytaqbaoqka/3496c7a5e6ff4cdf284ea18909204c67/assets/Feb-24-2025_at_10.49.27-image.png)
    
4.  Select the **Quick Prompt** you just created and click the blue `Submit` button [![Screenshot 2024-10-10 at 12.45.52 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/fd18501617af4fdeeffa4e20eb6a1db9/assets/Screenshot%202024-10-10%20at%2012.45.52%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/fd18501617af4fdeeffa4e20eb6a1db9/assets/Screenshot%202024-10-10%20at%2012.45.52%E2%80%AFPM.png)
    
5.  Click ‘Copy to Clipboard’ and then click ‘Add to Existing Case’ [![Screenshot 2024-10-10 at 12.48.59 PM.png](https://play.instruqt.com/assets/tracks/irdupcue6jeo/e4a0e324ff1279ffa4487ad659056faf/assets/Screenshot%202024-10-10%20at%2012.48.59%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/irdupcue6jeo/e4a0e324ff1279ffa4487ad659056faf/assets/Screenshot%202024-10-10%20at%2012.48.59%E2%80%AFPM.png)