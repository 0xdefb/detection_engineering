Welcome to this module, where we tackle one of the biggest challenges in security: quickly and accurately integrating diverse data sources into your SIEM. Many organizations face difficulties with custom applications that lack ready-made integrations, leading to manual, time-consuming processes, potential errors, and delays in detecting threats.

With Elastic Security’s new AI-assisted Auto Import feature, we’ve simplified this process. Let's go through how it works using a custom finance application called Swift Crypto. What used to take hours of manual setup by engineers can now be done in minutes.

1.  From the Elastic Security `Get Started` page, select `Create new integration` [![Screenshot 2024-10-10 at 5.21.32 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/ba9b0658e0253b6fe7f6909f9c774018/assets/Screenshot%202024-10-10%20at%205.21.32%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/ba9b0658e0253b6fe7f6909f9c774018/assets/Screenshot%202024-10-10%20at%205.21.32%E2%80%AFPM.png)
    
2.  Select `Create Integration` [![Screenshot 2024-10-10 at 5.22.58 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/03d2c43d625c80273c79dc826f6b3d74/assets/Screenshot%202024-10-10%20at%205.22.58%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/03d2c43d625c80273c79dc826f6b3d74/assets/Screenshot%202024-10-10%20at%205.22.58%E2%80%AFPM.png)
    
3.  Select the `Anthropic Claude` model and click `Next` [![Screenshot 2024-10-10 at 5.27.11 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/385088408666c9aac8397a94d95fbb9e/assets/Screenshot%202024-10-10%20at%205.27.11%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/385088408666c9aac8397a94d95fbb9e/assets/Screenshot%202024-10-10%20at%205.27.11%E2%80%AFPM.png)
    
4.  Add the details of this integation e.g. SwiftCrypto. A logo and other files for this module can be found at the following link: [Automatic Import Files](https://drive.google.com/file/d/1MpWXts_e1scFgV4O-0EgvDirXm6S0iHm/view?usp=drive_link) [![Screenshot 2024-10-10 at 5.30.12 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/d9b36896d0a5e4b081d505f0e258a8d4/assets/Screenshot%202024-10-10%20at%205.30.12%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/d9b36896d0a5e4b081d505f0e258a8d4/assets/Screenshot%202024-10-10%20at%205.30.12%E2%80%AFPM.png)
    
5.  Provide details for the `Integration package name`, `Data stream title`, `Data stream description`, `Data stream name`. The `Data collection method` can be `File Stream` [![Screenshot 2024-10-10 at 5.32.24 PM.png](../../../_resources/Screenshot_202024-10-10_20at_205.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/c0b0ec6406ed32ace356129e813a599e/assets/Screenshot%202024-10-10%20at%205.32.24%E2%80%AFPM.png)
    
6.  Click on the `Drag and drop a file or Browse files.` box [![Screenshot 2024-10-10 at 5.33.14 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/edc44143888ba2f0a902f901f67daf4d/assets/Screenshot%202024-10-10%20at%205.33.14%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/edc44143888ba2f0a902f901f67daf4d/assets/Screenshot%202024-10-10%20at%205.33.14%E2%80%AFPM.png)
    
7.  Use the sample log file from the [Automatic Import Files](https://drive.google.com/file/d/1MpWXts_e1scFgV4O-0EgvDirXm6S0iHm/view?usp=drive_link) [![Screenshot 2024-10-10 at 5.34.09 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/fcf1ec7a86d095310fc97a08b1baa7b8/assets/Screenshot%202024-10-10%20at%205.34.09%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/fcf1ec7a86d095310fc97a08b1baa7b8/assets/Screenshot%202024-10-10%20at%205.34.09%E2%80%AFPM.png)
    
8.  Click `Analyze logs`
    
9.  Automatic Import will begin to analyze the sample logs [![Screenshot 2024-10-10 at 5.34.51 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/09ba9f795fc7d94f53f486e3e71239ee/assets/Screenshot%202024-10-10%20at%205.34.51%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/09ba9f795fc7d94f53f486e3e71239ee/assets/Screenshot%202024-10-10%20at%205.34.51%E2%80%AFPM.png)
    

Once Automatic Import has performed its analysis, you will be presented with a `Review results` screen. Within seconds, our AI has created a complete ingest pipeline featuring over 300 lines of JSON configuration. This pipeline takes care of field mappings, normalizes the data, and guarantees compatibility with the Elastic Common Schema. As a result, your security team can concentrate on analysis rather than the complexities of data integration.

10. Click `Edit pipeline` to see some of the ingest pipeline configuration that has been created.
    
11. Finally, click `Add to Elastic` [![Screenshot 2024-10-10 at 5.39.02 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/b536467bd4497706521e4fd07fb9360e/assets/Screenshot%202024-10-10%20at%205.39.02%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/b536467bd4497706521e4fd07fb9360e/assets/Screenshot%202024-10-10%20at%205.39.02%E2%80%AFPM.png)
    

You should be presented with tthe `Success` screen [![Screenshot 2024-10-10 at 5.39.45 PM.png](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/99474518cd63038f76c41293fa3e58ce/assets/Screenshot%202024-10-10%20at%205.39.45%E2%80%AFPM.png)](https://play.instruqt.com/assets/tracks/wpfmbdjkmvzt/99474518cd63038f76c41293fa3e58ce/assets/Screenshot%202024-10-10%20at%205.39.45%E2%80%AFPM.png)

From here we could either add this integration to an Elastic Agent, or view additional details. You can also export the integration to use on other Elastic deployments or share with other Teams.

You've reached the end of this portion of the workshop. Please click `Next` and wait for your Instructor.