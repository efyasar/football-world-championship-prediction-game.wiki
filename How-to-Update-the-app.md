We update the application solution package with an updated version when new features or bug fixes are ready to be released. The FWC22 Prediction Game solution package is an [unmanaged](https://learn.microsoft.com/en-us/power-platform/alm/solution-concepts-alm#managed-and-unmanaged-solutions) Power Platform solution.

If you have previously installed the application to your Dataverse for Teams environment, you can update the components of your application (apps, cloud flows, table, etc. ) by [re-importing the solution package](https://learn.microsoft.com/en-us/power-apps/teams/import-solution-in-teams) to the same environment.


**Important** : Unless otherwise stated, you will not experience data loss by updates (re-import). But if you **customized** the apps (design, colors, images, etc. components inside both apps) you will lose your customizations



**New Feature 1.0.0.11**

The feature of displaying the user's score breakdown according to matches and rounds has been added to the application.

Please review the [screenshot.](https://user-images.githubusercontent.com/832062/204390410-3974edf0-7fb2-4956-b5d6-80085842ec6b.png)

**BugFix 1.0.0.10**

[Issue 2 Days left to change your prediction: 269](https://github.com/efyasar/football-world-championship-prediction-game/issues/2)




**New Features 1.0.0.8**

- Miltilingual Support
- "Reset All Round Results" Feature for the Admin game
- Faster background calculation by optimizations
- Bugfix (sorting issue, calculation stucked issue)

Please apply these steps below to update your solution.

1. Download the [WC2022PredictionGameSolution.zip](https://github.com/efyasar/football-world-championship-prediction-game/blob/main/Deployment/WC2022PredictionGameSolution.zip) package
2. Open your Dataverse for Teams [**Power Apps**](https://learn.microsoft.com/en-us/power-apps/teams/how-to/enable-dataverse-sample-app) application
3. Find the **Admin Teams environment** that you installed your application previously.
4. Go to the **Build** tab and click **See All**
5. Click **Import Solution** and select the app solution package that you download
6. Wait for the solution **successfuly** imported
7. Open the **FWC Prediction Game** (the end user App)
8. Go to **Power Automate** tab and remove the **WC2022PredictionGameShareFavorite** cloud flow connection. Then find and re-add the **WC2022PredictionGameShareFavorite** cloud flow connection. **Save** your the application.
![](https://user-images.githubusercontent.com/832062/201551604-4e30d93c-c005-431f-9ae3-0dc9b0db3dc9.png)
9. Go to **Build** tab and select the **FWC Prediction Game** (the end user App). Click the **Details** and then **Versions**
![](https://user-images.githubusercontent.com/832062/201551521-cea0f794-b6e7-463a-9c40-b1ad586ecb17.png)
10. **Publish** the **FWC Prediction Game** (the end user App) last saved version. Updated is **completed**.