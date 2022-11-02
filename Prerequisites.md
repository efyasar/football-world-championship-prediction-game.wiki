## Prerequisites
### License Requirements

The app is a " **Dataverse for Teams**" solution and uses cloud storage off related Teams environment. This new Dataverse feature is powered by **Power Platform** enhancement in **Teams** that provide enterprise datastores with rich data types to Microsoft 365 users and is now included in **Microsoft 365 and Office 365 licenses**.

Users can reach the app with TEAMs client or web application; a proper Microsoft 365 and Office 365 licenses should be assigned to users to reach Microsoft TEAMs.

### Security Gorup

The end-user app can be broad distribution within Dataverse for Teams. With broad distribution apps, you can take an app that was built within a Teams team and share it with other users of your company who's not a member of related team.

You need to create or choose a **security enabled**** Microsoft 365 group **or** Azure Active Directory** security group to share with, so group members install and use your app. All targeted users for the Football World Championship 2022 Prediction Game App should be members of this security group.

| **Important Note:**
- You can share an app to a **single security group**.
- If you want to share the app to a Microsoft 365 group, it must be [**security enabled**](https://docs.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app#share-an-app-with-microsoft-365-groups).
- The security group's membership type must be  **Assigned**. More information: [**Group membership types in Azure Active Directory**](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/active-directory-groups-create-azure-portal#membership-types)
- Your **Power Apps administrator** may have applied the limit to the maximum size of the security group. By default, this limit is **10,000 members**. More information: [**List tenant settings (preview) - powerPlatform.teamsIntegration.shareWithColleaguesUserLimit**](https://docs.microsoft.com/en-us/power-platform/admin/list-tenantsettings), [**Set-TenantSettings**](https://docs.microsoft.com/en-us/powershell/module/microsoft.powerapps.administration.powershell/set-tenantsettings)

 |
| --- |

### Enable Custom Apps, Power Apps, Power Platform for Microsoft Teams

Check your [org-wide app settings](https://docs.microsoft.com/en-us/microsoftteams/custom-app-overview) for custom apps _(The Football World Championship 2022 Prediction Game will be deployed as custom app_) and your [permission policies](https://docs.microsoft.com/en-us/microsoftteams/teams-app-permission-policies) to allow Power Apps and Power Automate.

### Teams for Admins and End-Users

The Football World Championship 2022 Prediction Game App solution package should be imported to the Teams specific Power Platform environment. A Microsoft Teams team required to enable this environment. The app solution package contains 2 canvas apps, (an admin app, and an end-user app) tables, flows and connections references. All solution components will be deployed to this admin team environment in the next deployment steps. The admin app will be published to the prediction game Admin Teams team.

#### Create Game Admins Team (Required)

Create a **private** Microsoft Teams team for game admins. The game admins manage and configure the Football World Championship 2022 Prediction Game and solution components. Do not add end-users (target game users of the app) as members to this team, only game admins should be a member or owner of this team.

#### End-Users Team (Optional)

End-users can share their favorite team of the Football World Championship Tournament and can join the conversations in selected Microsoft Teams channel. You can create a Microsoft Teams team or choose a team from existing Microsoft Teams for the Football World Championship 2022 Prediction Game fun conversations, otherwise " **Share My Favorite Team**" feature **will be disabled** by design.

| **Note:**
- You can create a **public** Microsoft Teams team for end-users (targeted game users). Everyone in the organization can see the public teams and join without approval from the team owner (up to 10,000 members). End-users should join the public team first for using the "Share My Favorite Team" feature of the app and to contribute teams' conversations. If you prefer to create a public team for users, you need inform your targeted game users to join this team before using the app.
- You can also create a **private** Microsoft Teams team for end-users, but you need to add your targeted users to private team as member or ask users to send join request to team owners.
- If you plan to create an **org-wide** team (not recommended) please [check the limitations](https://docs.microsoft.com/en-us/microsoftteams/create-an-org-wide-team) first.
- For using the " **Share Your Favorite Team**" feature of the app, user must be the member of the selected team and also should have rights to post message to selected Teams channel.
 |
| --- |


