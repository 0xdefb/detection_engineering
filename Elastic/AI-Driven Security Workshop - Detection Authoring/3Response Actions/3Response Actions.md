Our Detection Rule should have an action when it fires. We can use Assistant to define one

1.  You should have the `Rule Actions` section opened after defining the Rule Details.
    
2.  Click `AI Assistant` to open our latest conversation [![Screenshot 2024-10-10 at 10.48.40 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/55486392a603d6eeb9e87e22d97df375/assets/Screenshot%202024-10-10%20at%2010.48.40%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/55486392a603d6eeb9e87e22d97df375/assets/Screenshot%202024-10-10%20at%2010.48.40%E2%80%AFAM.png)
    
3.  Click on the `Settings` cog [![Screenshot 2024-10-10 at 10.50.08 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/d1dfb581b0d456fb19690fc7c8aae18a/assets/Screenshot%202024-10-10%20at%2010.50.08%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/d1dfb581b0d456fb19690fc7c8aae18a/assets/Screenshot%202024-10-10%20at%2010.50.08%E2%80%AFAM.png)
    
4.  Select “Quick Prompts” to add a new quick prompt “Detections - Response Actions” [![Screenshot 2024-10-10 at 10.51.42 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/72348e12b9d2dc7ef7e0ae95904ebc98/assets/Screenshot%202024-10-10%20at%2010.51.42%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/72348e12b9d2dc7ef7e0ae95904ebc98/assets/Screenshot%202024-10-10%20at%2010.51.42%E2%80%AFAM.png)
    
5.  Copy/paste the following prompt into the `Quick Prompt`: `Help me create a Kibana Alert Rule Action that uses the Rule action variables in my alert response. Include variables for the date, rule.name, kibana.alert.reason, the context.title and the context.hits` [![Screenshot 2024-10-10 at 10.52.01 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/38b5c22e5a3f4819a8a40bf0456036f2/assets/Screenshot%202024-10-10%20at%2010.52.01%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/38b5c22e5a3f4819a8a40bf0456036f2/assets/Screenshot%202024-10-10%20at%2010.52.01%E2%80%AFAM.png)
    
6.  Click `Save`
    
7.  In our `Detection Rule` conversation, select the new `Detections - Response Actions` quick prompt and click the blue `Submit` button [![Screenshot 2024-10-10 at 10.53.46 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/2880d0c0273cdbb29cb489a7c4d66073/assets/Screenshot%202024-10-10%20at%2010.53.46%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/2880d0c0273cdbb29cb489a7c4d66073/assets/Screenshot%202024-10-10%20at%2010.53.46%E2%80%AFAM.png)
    
8.  Copy the code block from AI Assistant to the clipboard with the `Copy to Clipboard` button [![Screenshot 2024-10-10 at 10.55.48 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/72f318f31db1ccddd76f66c85f858f39/assets/Screenshot%202024-10-10%20at%2010.55.48%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/72f318f31db1ccddd76f66c85f858f39/assets/Screenshot%202024-10-10%20at%2010.55.48%E2%80%AFAM.png)
    
9.  Close AI Assistant
    
10. Back in the `Rule actions` screen, select the `Server log` action type. For the purpose of this workshop, we'll just use a connector that allows us to enter the response. In reality we'd use a connector such as `Email`, `Slack`, `Webhook`, etc. [![Screenshot 2024-10-10 at 11.02.59 AM.png](../../../../_resources/Screenshot_202024-10-10_20at_201.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/79e81a780c2f35949f53dcd0c0d6acbe/assets/Screenshot%202024-10-10%20at%2011.02.59%E2%80%AFAM.png)
    
11. Set the Connector name to `Alert Response - Your_Initials` and click `Save` [![Screenshot 2024-10-10 at 11.03.24 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/81d92762264856f4575c8def7d7efbd7/assets/Screenshot%202024-10-10%20at%2011.03.24%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/81d92762264856f4575c8def7d7efbd7/assets/Screenshot%202024-10-10%20at%2011.03.24%E2%80%AFAM.png)
    
12. Paste the Assistant Response into the `Message` field and click `Create & enable rule` [![Screenshot 2024-10-10 at 11.05.53 AM.png](https://play.instruqt.com/assets/tracks/fuavljfz2xap/3bf015bc4eccf2c70a11cf1d0c7d6b39/assets/Screenshot%202024-10-10%20at%2011.05.53%E2%80%AFAM.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/3bf015bc4eccf2c70a11cf1d0c7d6b39/assets/Screenshot%202024-10-10%20at%2011.05.53%E2%80%AFAM.png)
    

And with that, we’ve now used AI to help us form our response action with relevant data for the notifications. [![Oct-10-2024_at_11.07.37-image.png](../../../../_resources/Oct-10-2024_at_11.07.37-image.png)](https://play.instruqt.com/assets/tracks/fuavljfz2xap/d18a300c167b6e935188763f0ad067ea/assets/Oct-10-2024_at_11.07.37-image.png)

You've reached the end of this portion of the workshop. Please click `Next` and wait for your Instructor.