## SharePoint Framework Version
![version](https://img.shields.io/badge/version-1.11-green.svg)

## Overview

Adding a modern SharePoint site to Microsoft Teams as an app enables users to access all their site content without having to leave Teams. Example scenarios include:
* Add your Corporate intranet to Teams for easy discovery of news and content.
* Add the [Learning Pathways](https://aka.ms/learningpathways) solution to Teams to provide Microsoft 365 training to your users.
* Add the [New Employee Onboarding](https://docs.microsoft.com/en-us/sharepoint/provision-neo-hub) sites to Teams to empower new hires with the information they need to be successful.

Teams supresses the navigation when viewing a SharePoint site in Teams. While this behavior is desired in some scenarios (like the [Me Hub](https://aka.ms/me-hub)), there are others (like the examples previously mentioned) where users need the ability navigate within a site.  This solution addresses those scenarios by adding  the navigation back into a SharePoint site when it detects that it's running in Teams.  

### Features
* Url paramater that can specified to supress the navigation for those scenarios where you don't navigation. 
* If your site has both hub and site navigation, there will be a pivot that will let you select what navigation to view.

![Usage gif](assets/teams-spo-nav.gif)

## Parameters
The **mwx-nav** url parameter can be used to hide the navigation in Teams or show it in a SharePoint site not in Teams.  Specify a value of:
* **hide** to hide the navigation when the site is in Teams.  An example url would look like: https://contoso.sharepoint.com/sites/me?mwx-nav=hide
* **show** to show the navigation when the site is not in Teams.  An example url would look like: https://contoso.sharepoint.com/sites/me?mwx-nav=show