Now we want to start working through these alerts and capturing what we find as we progress. Starting with the first alert `Unusual Authentication Time for User`

1.  From Timeline, open the Alert Details by clicking the dual sided arrow [![Sep-20-2024_at_14.45.32-image.png](../../../_resources/Sep-20-2024_at_14.45.32-image.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/142f4d9a880247433cb4579493d4b9f7/assets/Sep-20-2024_at_14.45.32-image.png)
    
2.  Click the `Chat` icon under `AI Assistant` [![Screenshot 2024-09-20 at 2.45.45 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/50f56e5bce5bbf0ed20df1cacff860e2/assets/Screenshot%202024-09-20%20at%202.45.45%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/50f56e5bce5bbf0ed20df1cacff860e2/assets/Screenshot%202024-09-20%20at%202.45.45%E2%80%AFPM.png)
    

3.Select `New chat` and name your conversation e.g. `Alert Summary - Initials - DD/MM/YYYY`. The Alert context should already be added to the Chat [![Screenshot 2024-09-20 at 2.47.34 PM.png](../../../_resources/Screenshot_202024-09-20_20at_202.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/198def0960e75b31cbf4a5a8278253f4/assets/Screenshot%202024-09-20%20at%202.47.34%E2%80%AFPM.png)

4.  Expand the `Alert (from summary)` ,select `Edit` and filter for `user` fields [![Screenshot 2024-09-20 at 2.48.12 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/729210c182fed0cc9dc7a9fd614d8991/assets/Screenshot%202024-09-20%20at%202.48.12%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/729210c182fed0cc9dc7a9fd614d8991/assets/Screenshot%202024-09-20%20at%202.48.12%E2%80%AFPM.png)
    
5.  Toggle `user.notice_given` and `user.job_title` to allowed [![Screenshot 2024-09-20 at 2.49.02 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/a7c6f292cdd02e84f792c0839977cf61/assets/Screenshot%202024-09-20%20at%202.49.02%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/a7c6f292cdd02e84f792c0839977cf61/assets/Screenshot%202024-09-20%20at%202.49.02%E2%80%AFPM.png)
    

Elastic Security comes with **Quick Prompts** that are useful to SOC Analysts just getting started with AI for Security.

6.  Select the `Alert Summarization` quick prompt and hit `Submit message` button [![Screenshot 2024-09-20 at 2.49.50 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/87aa8035a58a3dd6ac001b40e9bee64a/assets/Screenshot%202024-09-20%20at%202.49.50%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/87aa8035a58a3dd6ac001b40e9bee64a/assets/Screenshot%202024-09-20%20at%202.49.50%E2%80%AFPM.png)

What has the Assistant provided in terms of useful information about this Alert ? Anything we should be concerned with ? It seems like our suspicious user may be up to no good. Lets start tracking our findings in our Timeline.

Once the AI response has completed, we can add this to our Timeline Notes to track our triage steps and findings as we go without needing to generate this information ourselves.

8.  Copy the prompt response with the `Copy to Clipboard` link [![Screenshot 2024-09-20 at 2.55.24 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/192eb4e5bdcc4e5e431afade31ad58bb/assets/Screenshot%202024-09-20%20at%202.55.24%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/192eb4e5bdcc4e5e431afade31ad58bb/assets/Screenshot%202024-09-20%20at%202.55.24%E2%80%AFPM.png)
    
9.  Once copied, close the AI Assistant window and Alert Details. Then click the 'Note' icon on the Alert. [![Screenshot 2024-09-20 at 2.57.07 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/bf7d33fca58cad4c29a41f249721ca4d/assets/Screenshot%202024-09-20%20at%202.57.07%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/bf7d33fca58cad4c29a41f249721ca4d/assets/Screenshot%202024-09-20%20at%202.57.07%E2%80%AFPM.png)
    
10. Paste the AI Assistant response in the Notes field. [![Screenshot 2024-09-20 at 2.58.22 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/e050c38ee3aa06837e08ada4b7af3e57/assets/Screenshot%202024-09-20%20at%202.58.22%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/e050c38ee3aa06837e08ada4b7af3e57/assets/Screenshot%202024-09-20%20at%202.58.22%E2%80%AFPM.png)
    

Now that we're tracking our findings, we should save our Timeline to not lose progress.

11. Click `Save` on the Timeline in the right corner [![Screenshot 2024-09-20 at 3.00.06 PM.png](../../../_resources/Screenshot_202024-09-20_20at_203-2.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/3826057abc2c7e3be7bbdc962f54d47e/assets/Screenshot%202024-09-20%20at%203.00.06%E2%80%AFPM.png)
    
12. Name your Timeline and give it a meaningful description [![Sep-20-2024_at_15.01.12-image.png](../../../_resources/Sep-20-2024_at_15.01.12-image.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/bfbba6b429c9c4b441856c307cab8c4d/assets/Sep-20-2024_at_15.01.12-image.png)
    
    Now we want to start working through these alerts and capturing what we find as we progress. Starting with the first alert `Unusual Authentication Time for User`
    
    1.  From Timeline, open the Alert Details by clicking the dual sided arrow [![Sep-20-2024_at_14.45.32-image.png](../../../_resources/Sep-20-2024_at_14.45.32-image-1.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/142f4d9a880247433cb4579493d4b9f7/assets/Sep-20-2024_at_14.45.32-image.png)
        
    2.  Click the `Chat` icon under `AI Assistant` [![Screenshot 2024-09-20 at 2.45.45 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/50f56e5bce5bbf0ed20df1cacff860e2/assets/Screenshot%202024-09-20%20at%202.45.45%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/50f56e5bce5bbf0ed20df1cacff860e2/assets/Screenshot%202024-09-20%20at%202.45.45%E2%80%AFPM.png)
        
    
    3.Select `New chat` and name your conversation e.g. `Alert Summary - Initials - DD/MM/YYYY`. The Alert context should already be added to the Chat [![Screenshot 2024-09-20 at 2.47.34 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/198def0960e75b31cbf4a5a8278253f4/assets/Screenshot%202024-09-20%20at%202.47.34%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/198def0960e75b31cbf4a5a8278253f4/assets/Screenshot%202024-09-20%20at%202.47.34%E2%80%AFPM.png)
    
    4.  Expand the `Alert (from summary)` ,select `Edit` and filter for `user` fields [![Screenshot 2024-09-20 at 2.48.12 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/729210c182fed0cc9dc7a9fd614d8991/assets/Screenshot%202024-09-20%20at%202.48.12%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/729210c182fed0cc9dc7a9fd614d8991/assets/Screenshot%202024-09-20%20at%202.48.12%E2%80%AFPM.png)
        
    5.  Toggle `user.notice_given` and `user.job_title` to allowed [![Screenshot 2024-09-20 at 2.49.02 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/a7c6f292cdd02e84f792c0839977cf61/assets/Screenshot%202024-09-20%20at%202.49.02%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/a7c6f292cdd02e84f792c0839977cf61/assets/Screenshot%202024-09-20%20at%202.49.02%E2%80%AFPM.png)
        
    
    Elastic Security comes with **Quick Prompts** that are useful to SOC Analysts just getting started with AI for Security.
    
    6.  Select the `Alert Summarization` quick prompt and hit `Submit message` button [![Screenshot 2024-09-20 at 2.49.50 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/87aa8035a58a3dd6ac001b40e9bee64a/assets/Screenshot%202024-09-20%20at%202.49.50%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/87aa8035a58a3dd6ac001b40e9bee64a/assets/Screenshot%202024-09-20%20at%202.49.50%E2%80%AFPM.png)
    
    What has the Assistant provided in terms of useful information about this Alert ? Anything we should be concerned with ? It seems like our suspicious user may be up to no good. Lets start tracking our findings in our Timeline.
    
    Once the AI response has completed, we can add this to our Timeline Notes to track our triage steps and findings as we go without needing to generate this information ourselves.
    
    8.  Copy the prompt response with the `Copy to Clipboard` link [![Screenshot 2024-09-20 at 2.55.24 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/192eb4e5bdcc4e5e431afade31ad58bb/assets/Screenshot%202024-09-20%20at%202.55.24%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/192eb4e5bdcc4e5e431afade31ad58bb/assets/Screenshot%202024-09-20%20at%202.55.24%E2%80%AFPM.png)
        
    9.  Once copied, close the AI Assistant window and Alert Details. Then click the 'Note' icon on the Alert. [![Screenshot 2024-09-20 at 2.57.07 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/bf7d33fca58cad4c29a41f249721ca4d/assets/Screenshot%202024-09-20%20at%202.57.07%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/bf7d33fca58cad4c29a41f249721ca4d/assets/Screenshot%202024-09-20%20at%202.57.07%E2%80%AFPM.png)
        
    10. Paste the AI Assistant response in the Notes field. [![Screenshot 2024-09-20 at 2.58.22 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/e050c38ee3aa06837e08ada4b7af3e57/assets/Screenshot%202024-09-20%20at%202.58.22%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/e050c38ee3aa06837e08ada4b7af3e57/assets/Screenshot%202024-09-20%20at%202.58.22%E2%80%AFPM.png)
        
    
    Now that we're tracking our findings, we should save our Timeline to not lose progress.
    
    11. Click `Save` on the Timeline in the right corner [![Screenshot 2024-09-20 at 3.00.06 PM.png](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/3826057abc2c7e3be7bbdc962f54d47e/assets/Screenshot%202024-09-20%20at%203.00.06%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/3826057abc2c7e3be7bbdc962f54d47e/assets/Screenshot%202024-09-20%20at%203.00.06%E2%80%AFPM.png)
        
    12. Name your Timeline and give it a meaningful description [![Sep-20-2024_at_15.01.12-image.png](../../../_resources/Sep-20-2024_at_15.01.12-image-1.png)](https://play.instruqt.com/assets/tracks/hem9hyhvcmva/bfbba6b429c9c4b441856c307cab8c4d/assets/Sep-20-2024_at_15.01.12-image.png)