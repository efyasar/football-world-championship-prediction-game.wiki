# Deployment Guide

This step-by-step guide lets you deploy the World Cup 2022 Prediction App to your selected Teams Environment. Please follow and complete the pre-requisites step first and then start to deployment of the app.

## Prerequisites

Follow the steps below in this section to be ready to continue deployment guide and deployment of the app.

- Global Administrator and Teams Service Administrator rights
- License Requirements
- Security Group for End-Users (targeted game users)
- Enable Custom Apps, Power Apps, Power Platform for Microsoft Teams
- Create Admin (required) and End-User (optional) teams

#### Limitations

- Maximum end-users (game users) limit 60,000 per teams' environment. It is possible to create multiple admin team and deploy the app solution to multiple teams environment.
- Top 1000 users are listed in Leaderboard screen.
- By default, the security group size limit is 10,000 members.

### License Requirements

The app is a " **Dataverse for Teams**" solution and uses cloud storage off related Teams environment. This new Dataverse feature is powered by **Power Platform** enhancement in **Teams** that provide enterprise datastores with rich data types to Microsoft 365 users and is now included in **Microsoft 365 and Office 365 licenses**.

Users can reach the app with TEAMs client or web application; a proper Microsoft 365 and Office 365 licenses should be assigned to users to reach Microsoft TEAMs.

### Security Gorup

The end-user app can be broad distribution within Dataverse for Teams. With broad distribution apps, you can take an app that was built within a Teams team and share it with other users of your company who's not a member of related team.

You need to create or choose a **security enabled**** Microsoft 365 group **or** Azure Active Directory** security group to share with, so group members install and use your app. All targeted users for the World Cup Prediction Game App should be members of this security group.

| **Important Note:**
- You can share an app to a **single security group**.
- If you want to share the app to a Microsoft 365 group, it must be [**security enabled**](https://docs.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app#share-an-app-with-microsoft-365-groups).
- The security group's membership type must be  **Assigned**. More information: [**Group membership types in Azure Active Directory**](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/active-directory-groups-create-azure-portal#membership-types)
- Your **Power Apps administrator** may have applied the limit to the maximum size of the security group. By default, this limit is **10,000 members**. More information: [**List tenant settings (preview) - powerPlatform.teamsIntegration.shareWithColleaguesUserLimit**](https://docs.microsoft.com/en-us/power-platform/admin/list-tenantsettings), [**Set-TenantSettings**](https://docs.microsoft.com/en-us/powershell/module/microsoft.powerapps.administration.powershell/set-tenantsettings)

 |
| --- |

### Enable Custom Apps, Power Apps, Power Platform for Microsoft Teams

Check your [org-wide app settings](https://docs.microsoft.com/en-us/microsoftteams/custom-app-overview) for custom apps _(The World Cup Prediction Game will be deployed as custom app_) and your [permission policies](https://docs.microsoft.com/en-us/microsoftteams/teams-app-permission-policies) to allow Power Apps and Power Automate.

### Teams for Admins and End-Users

The World Cup Prediction App solution package should be imported to the Teams specific Power Platform environment. A Microsoft Teams team required to enable this environment. The app solution package contains 2 canvas apps, (an admin app, and an end-user app) tables, flows and connections references. All solution components will be deployed to this admin team environment in the next deployment steps. The admin app will be published to the World Cup Admin Teams team.

#### Create Game Admins Team (Required)

Create a **private** Microsoft Teams team for game admins. The game admins manage and configure the World Cup 2022 Prediction Game and solution components. Do not add end-users (target game users of the app) as members to this team, only game admins should be a member or owner of this team.

#### End-Users Team (Optional)

End-users can share their favorite team of the World Cup Tournament and can join the conversations in selected Microsoft Teams channel. You can create a Microsoft Teams team or choose a team from existing Microsoft Teams for the World Cup Prediction Game fun conversations, otherwise " **Share My Favorite Team**" feature **will be disabled** by design.

| **Note:**
- You can create a **public** Microsoft Teams team for end-users (targeted game users). Everyone in the organization can see the public teams and join without approval from the team owner (up to 10,000 members). End-users should join the public team first for using the "Share My Favorite Team" feature of the app and to contribute teams' conversations. If you prefer to create a public team for users, you need inform your targeted game users to join this team before using the app.
- You can also create a **private** Microsoft Teams team for end-users, but you need to add your targeted users to private team as member or ask users to send join request to team owners.
- If you plan to create an **org-wide** team (not recommended) please [check the limitations](https://docs.microsoft.com/en-us/microsoftteams/create-an-org-wide-team) first.
- For using the " **Share Your Favorite Team**" feature of the app, user must be the member of the selected team and also should have rights to post message to selected Teams channel.
 |
| --- |

## Deployment Steps

Please fallow the step-by-step guide to deploy World Cup 2022 Prediction Game App. Approximate deployment time ~30 min.

### Provision of a Power Platform Environment

1. Go to your Microsoft Teams client or web application. Select " **Apps**" or from the left-pane, select **...** (ellipsis). Search for " **Power Apps**" then click the " **Power Apps**" app.

![](RackMultipart20220926-1-maih8f_html_d4407fb224700562.png) ![](RackMultipart20220926-1-maih8f_html_dae85e705472792.png)

![](RackMultipart20220926-1-maih8f_html_3dce2dd3f0358233.png)

1. Click " **Add**".

![](RackMultipart20220926-1-maih8f_html_de3e184dc0f88ba.png)

1. Click " **Start Now**"

![](RackMultipart20220926-1-maih8f_html_36fcded917f3456f.png)

1. Search for your admins team that you created at [pre-requisites](#_Create_Game_Admins) steps. Then click " **Create**" after selecting the game admins team.

![](RackMultipart20220926-1-maih8f_html_8e9a6778073ae6a7.png)

![](RackMultipart20220926-1-maih8f_html_a1c565afcfeaf6b0.png)

1. You will be redirected to " **Create an app**" page. You can close this window. Teams will notify you when everything's ready. Teams will be provisioning a Power Platform environment for admin team, and it takes 5-10 minutes to complete.

![](RackMultipart20220926-1-maih8f_html_e855bef0b516360e.png)

1. Give a name like " **DummyApp**" and " **Save**". Creating a dummy app **required to** browse apps and import solution page.

![](RackMultipart20220926-1-maih8f_html_206445902b8a294e.png)

1. Click " **Build**" on Power Apps Ribbon

![](RackMultipart20220926-1-maih8f_html_7034f7f78d393147.png)

1. Make sure you select your **admin teams' environment** on the left side menu, then click " **See all**".

![](RackMultipart20220926-1-maih8f_html_6487fdd3b0c45264.png)

1. You can continue with import solution package steps in next chapter.

![Picture 24](RackMultipart20220926-1-maih8f_html_378fc11c7eb812a5.gif)

### Download and Import Solution Package

1. Download the " **WC22PredictionGameSolution.zip**" solution package from [here](https://aka.ms/worldcup2022predictiongame).
2. If you close you power apps that enabled in previous chapter, then go to your Teams client or web application. Find Power Apps app (enabled in previous chapter) then click " **Build**". Select your **environment** (admin team) and then click " **See all**" link. Click " **Import Solution**" under Import dropdown.

![](RackMultipart20220926-1-maih8f_html_30ea5d6ba20fc77a.png)

1. Browse and select " **WC22PredictionGameSolution.zip**" package then click " **Next**".

![](RackMultipart20220926-1-maih8f_html_e8281e9ba8191e36.jpg)

1. Make sure that all components are selected and then Click " **Next**".

![](RackMultipart20220926-1-maih8f_html_752af06cc24e843e.png)

1. Two **connection reference** required to continue to import solution. Select Microsoft Teams connection dropdown and click " **New Connection**". It will redirect you to the new Connection page.

![](RackMultipart20220926-1-maih8f_html_78b56d8abc7913c9.png)

1. Click " **Create**" on the new connection page then **login** with your account in login pop-up. You can **go back to Teams Power Apps** import screen after connection reference created.

![](RackMultipart20220926-1-maih8f_html_9fcbd667f8bf3f29.png)

![](RackMultipart20220926-1-maih8f_html_294e2f251429472f.png)

![](RackMultipart20220926-1-maih8f_html_b1352e1690712c5.png)

1. Click " **Refresh**" on Apply Changes pop-up.

![](RackMultipart20220926-1-maih8f_html_e5c674e3e1b23da7.png)

1. Apply previous steps (5th, 6th and 7th ) to create new " **Microsoft Dataverse**" connection reference.

![](RackMultipart20220926-1-maih8f_html_e2300b3183541ab.png)

![](RackMultipart20220926-1-maih8f_html_2e17df27658a9e78.png)

![](RackMultipart20220926-1-maih8f_html_a4c7187ca283541c.png)

1. Continue with " **Import**" after all required connections created.

![](RackMultipart20220926-1-maih8f_html_83018497e4ebe8f7.png)

1. **Wait** for importing process **completed** successfully.

![](RackMultipart20220926-1-maih8f_html_33a681b9a9efffc0.png)

![](RackMultipart20220926-1-maih8f_html_71e32048f69bc971.png)

1. Click the " **Build**" tab and select your **environment** (the admin teams' environment) then click " **See All**". All solution package components will be listed on " **See All**" page.

![](RackMultipart20220926-1-maih8f_html_ec5fd2d1f0a63583.png)

![](RackMultipart20220926-1-maih8f_html_c01fca66935c757c.jpg)

### Publish The Game Admin App to the Admin Team

1. If you close you power apps, then go to your Teams client or web application. Find Power Apps app "…" (elipsis) and open. Then click "Build" tab. Select your environment (admin team) and then click " **See all**" link. Click the " **WC22 Prediction Game – Admin App**" app. (or you can **select** the app then click the **Edit** button)

![](RackMultipart20220926-1-maih8f_html_87fd35e1aba1424a.jpg)

![](RackMultipart20220926-1-maih8f_html_9c30fa24e62615e2.jpg)

1. Sign in with your account and then Click " **Allow**".

![](RackMultipart20220926-1-maih8f_html_9ac7f0777378b343.png)

Important : Please wait for all screens loaded, all loading operations completed (loading "dots" … must be disappeared on the top of the app editor)

![](RackMultipart20220926-1-maih8f_html_c2337057dece138e.png)

![](RackMultipart20220926-1-maih8f_html_67d643071ca3e168.jpg)

1. Click "Publish to Teams" after all loading operations are completed.

![](RackMultipart20220926-1-maih8f_html_b0c2e6ac1fbca197.png)

1. Select " **Next**" (_You can also edit App details before clicking the Next_)

![](RackMultipart20220926-1-maih8f_html_48446bd1fa93dcc8.png)

1. Click " **+**" plus icon on the selected **Channel** and then click " **Save and close**"

![](RackMultipart20220926-1-maih8f_html_9ab610a572698e4c.png)

![](RackMultipart20220926-1-maih8f_html_2db6dc6e308e699e.png)

1. Go to your " **Teams**" and select the game admins team. Click **the Admin App** tab and check the app is loaded successfully.

![](RackMultipart20220926-1-maih8f_html_b94f49a7f768f187.png)

### Enable "Share My Favorite Team"

"Share My Favorite" feature is disabled by default. You need select a Teams Channel for conversation to activate this feature.

1. Go to your " **Teams**" and select the game admins team. Click **the Admin App** tab and then click " **Select Channel for Conversations**".

![](RackMultipart20220926-1-maih8f_html_86fe206c585891e6.png)

1. Browse the teams and **select a team** first to select a channel for **conversations**.

![](RackMultipart20220926-1-maih8f_html_98b90c1c8115c394.png)

1. Click " **Select Channel**" for complete the " **Share My Favorite Team**" feature enablement.

![](RackMultipart20220926-1-maih8f_html_2c76265310dba0f7.png)

![](RackMultipart20220926-1-maih8f_html_74ffc9046ff6f98e.png)

If you would like to **disable** sharing feature, go to " **Select Channel for Conversations**" and then click the " **Disable Sharing**" button.

![](RackMultipart20220926-1-maih8f_html_fc576734aa58b4b8.png)

### Set Table Permissions

By default, the **Colleagues with access role** has **no access** to the data inside any of the custom tables you built using Dataverse for Teams. You need to change the default access permissions for game users outside of your admin team to access this data.

The World Cup Prediction Game has 4 tables included in the solution package.

| **Table Name** | **Collegues with access Permissions** |
| --- | --- |
| **GamerUsers** | Collaborate |
| **Matches** | Collaborate |
| **Properties** | Reference |
| **WCTeams** | Reference |

Follow the next step to configure permission settings for each table.

#### GameUsers Table Permissions

1. If you close you power apps, then go to your Teams client or web application. Find Power Apps app "…" (elipsis) and open. Then click "Build" tab. Select your environment (admin team) and then click " **See all**" link. Click the " **Tables**" on left menu.

![](RackMultipart20220926-1-maih8f_html_dad32b7e36a5ff8c.png)

![](RackMultipart20220926-1-maih8f_html_bd36d19e4c5ea1b2.png)

1. Select **GameUsers** table and click " **Manage permissions**".

![](RackMultipart20220926-1-maih8f_html_6c5c95e46537e767.png)

1. Make sure you select " **Colleagues with access**" from left menu and then select " **Collaborate**" and **Save**.

![](RackMultipart20220926-1-maih8f_html_8c2d6599fbd9b320.png)

#### Matches Table Permissions

1. Repeat steps in "[GameUsers Table Permissions](#_GameUsers_Table_Permissions)" section and give " **Collaborate**" permission to " **Colleagues with access**" for **Matches** Table.

![](RackMultipart20220926-1-maih8f_html_8f8fb4c504f9f388.png)

#### Properties Table Permissions

1. Repeat steps in "[GameUsers Table Permissions](#_GameUsers_Table_Permissions)" section and give " **Reference**" permission to " **Colleagues with access**" for **Properties** Table.

![](RackMultipart20220926-1-maih8f_html_148e791b2da2dcd5.png)

#### WCTeams Table Permissions

1. Repeat steps in "[GameUsers Table Permissions](#_GameUsers_Table_Permissions)" and give " **Reference**" permission to " **Colleagues with access**" for **WCTeams** Table.

![](RackMultipart20220926-1-maih8f_html_4a4a015f0f80f5cb.png)

### Configure and Share the World Cup Prediction Game

#### Configure the World Cup Prediction Game

1. If you close you power apps, then go to your Teams client or web application. Find Power Apps app "…" (elipsis) and open. Then click " **Build**" tab. Select your **environment** (admin team) and then click " **See all**" link. Click the " **World Cup 2022 Prediction Game**" app. (or you can select the app then click the Edit button)

![](RackMultipart20220926-1-maih8f_html_e928f4a6ae54fd1e.png)

1. Sign-in with your account and click " **Allow**"

![](RackMultipart20220926-1-maih8f_html_4497eb99ee6c3784.png)

Important : Please wait for all screens loaded, all loading operations completed (loading "dots" … must be disappeared on the top of the app editor)

![](RackMultipart20220926-1-maih8f_html_99ca0aeb03226f88.png)

1. Click the " **Power Automate**" icon on the left pane.

![](RackMultipart20220926-1-maih8f_html_c1d9c3a37b7c6c40.png)

1. Find " **WC22PredictionGameShareFavorite**" connection and then click the "…" (elipsis). Select " **Remove from app**" from the menu.

![](RackMultipart20220926-1-maih8f_html_9810a9299db4d6ba.png)

1. Click " **Add Flow**" and then Select the " **WC22PredictionGameShareFavorite**" connection from pop-up menu. Make sure you successfully re-added the connection.

![](RackMultipart20220926-1-maih8f_html_2e0b4ac7552c18d5.png)

![](RackMultipart20220926-1-maih8f_html_9a0ec3c50317ac9e.png)

1. Make sure you saved your app then go back to " **Builds**" menu.

![](RackMultipart20220926-1-maih8f_html_5fe9fe5812141eb2.png)

1. Select the " **World Cup 2022 Prediction Game**" app and click the "…" (elipsis). Click " **Details**" from the pop-up menu.

![](RackMultipart20220926-1-maih8f_html_333b563eae172c96.png)

1. You need to **publish** your last saved version of the app. Click the " **Versions**" tab and click the "…" (elipsis) of your last saved version of the app (not Lived) then click " **Publish this version**".

![](RackMultipart20220926-1-maih8f_html_a242bfe771273ac4.png)

1. Click " **Publish This Version**" and then make sure your last saved version is published ( **Live** )

![](RackMultipart20220926-1-maih8f_html_d2fa9576df8ed5b3.png)

![](RackMultipart20220926-1-maih8f_html_8a1defc9dbb0129c.png)

#### Share World Cup Prediction Game App with Colleagues

1. If you close you power apps, then go to your Teams client or web application. Find Power Apps app "…" (elipsis) and open. Then click " **Build**" tab. Select your environment (admin team) and then click " **See all**" link. Click " **Share with colleagues**".

![](RackMultipart20220926-1-maih8f_html_33cea30d6922da2f.png)

1. Search and select the **Security Group** that you prepared in [pre-requisites](#_Security_Gorup) chapter.

![](RackMultipart20220926-1-maih8f_html_936a5b588b0176ff.png)

1. Select the " **World Cup 2022 Prediction Game**" app and set " **on**" to " **colleague ca use**" then " **Save**".

![](RackMultipart20220926-1-maih8f_html_cb845260e695d7d1.png)

![](RackMultipart20220926-1-maih8f_html_85ce417154c5fd65.png)

**Additional Step** : You can validate the **table permission** settings that mentioned in "[Set Table Permissions](#_GameUsers_Table_Permissions)" chapter after sharing the app with colleagues.

![](RackMultipart20220926-1-maih8f_html_26dfdb3ab34f713e.png)

![](RackMultipart20220926-1-maih8f_html_c99466a96cccfa5d.png)

![](RackMultipart20220926-1-maih8f_html_76020f38dc591e70.png)

![](RackMultipart20220926-1-maih8f_html_22c256ad31464855.png)

### Distribute World Cup Prediction Game App

The World Cup 2022 Prediction Game App will be ready for use after "[Share World Cup Prediction Game App with Colleagues](#_Share_World_Cup)" steps. Your targeted users can browse the Teams App Store and find the app under " **Built with Power Platform**" section.

![](RackMultipart20220926-1-maih8f_html_4f220cf4a6f3ab45.png)

They can add the app as a personal app and then start the enjoy!

![](RackMultipart20220926-1-maih8f_html_65fb6444a864a371.png)

![](RackMultipart20220926-1-maih8f_html_45350418efe31afd.png)

![](RackMultipart20220926-1-maih8f_html_2b88f8f77259d510.png)

You can also **distribute** the app with **Teams App Setup Policies**. As an admin, you can use app setup policies to install and pin apps.

You need to **download** the World Cup Prediction Game App package from the teams environment first and then you can **install** the app though **Teams Admin Center**.

#### Download the World Cup Prediction Game App Package

1. If you close you power apps, then go to your Teams client or web application. Find Power Apps app "…" (elipsis) and open. Then click "Build" tab. Select your environment (admin team) and then click "See all" link. Select the " **World Cup 2022 Prediction Game**" app then click "Add to Teams".

![](RackMultipart20220926-1-maih8f_html_e89234a88138d9d3.png)

1. Click the "Download app" then save the " **World Cup 2022 Prediction Game.zip**" package.

![](RackMultipart20220926-1-maih8f_html_71dbeec0e0d54114.png)

#### Install App from Teams Admin Center

**Teams Service Administrator** or **Global Administrator** role required to install the app through the Teams Admin Center and edit or create the policies.

1. Go to your **Teams Admin Center** ([https://admin.teams.microsoft.com/](https://admin.teams.microsoft.com/)) and click the " **Manage apps**", then click " **Upload New App**".

![](RackMultipart20220926-1-maih8f_html_1323042fe28aaf02.png)

1. Browse and select " **World Cup 2022 Prediction Game.zip**" app package then " **Upload**"

![](RackMultipart20220926-1-maih8f_html_ad8302c48dbd1b48.png)

| **Important Note:**
- Check your organizations' Teams App Permissions policies to allow custom apps.
- You can use existing permission policies, or you can create a new custom app permission policy for targeted users
- Check "[Manage app permission policies in Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/teams-app-permission-policies)" for details.
- After you edit the global policy or assign a policy, it may take 24 hours for changes to take effect.
 |
| --- |

#### Distribute App with Teams App Setup Policies

You can use app setup policies to **install** and **pin apps**. Pinning helps promote adoption of relevant apps in your organization.

- **Pin apps:**  App setup policies let you choose apps to pin, set the order the apps show up for your users in the Teams app bar or the compose message area. Admins can also control whether the end-users can pin their own apps or not. See [Pin apps](https://docs.microsoft.com/en-us/microsoftteams/teams-app-setup-policies#pin-apps).
- **Install apps:**  App setup policies let you install the allowed apps on behalf of users.

![](RackMultipart20220926-1-maih8f_html_f696fdc8333b94ce.png)

| **Important Note:**
- You can use existing app setup policies, or you can create a new custom app setup policy for targeted users
- After you edit the global policy or assign a policy, it may take 24 hours for changes to take effect.
- Check "[Manage app setup policies in Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/teams-app-setup-policies)" for details.
 |
| --- |