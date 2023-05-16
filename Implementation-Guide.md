# Setup & Considerations
## Audience
This guide is intended for users who have an advanced knowledge of Salesforce.  If you are not an advanced user of Salesforce and would like to implement this solution, we suggest completing the [Advanced Admin](https://trailhead.salesforce.com/content/learn/trails/force_com_admin_advanced) trail on Trailhead. 

## Required Editions and User Permissions
General information on [how to install a package](https://help.salesforce.com/articleView?id=distribution_installing_packages.htm&type=5) can also be found in Salesforce Help.

Available in: Lightning Experience Only
Available in: Enterprise, Unlimited, and Developer Editions

User Permissions Needed: 

To install packages:
* Download AppExchange Packages

To configure installed packages
* Customise Application

To process and manage Animal records
* Edit on the following Standard Objects: Accounts, Contacts
* Edit on all objects deployed in Animal Shelter Starter Package

## Install Animal Shelter Starter
Be sure to evaluate and test the Animal Shelter Starter app in a sandbox environment first to ensure compatibility with any managed packages or custom code you already have. 

Also ensure that this is evaluated against the larger technology roadmap, Salesforce data model, and the environment management strategy. 

1. Visit the Animal Shelter Starter AppExchange page.
1. Click on the Get it Now button.
1. Login to the correct Salesforce org which you want to install the app.
1. Set permissions for All Users or Administrators if you are testing.
1. Click Install. The installation may take a while. Check your email for confirmation that the installation was successful. 
1. Once you have received the notification that Animal Shelter Starter has been installed, login to the Salesforce org and check that the Animal Shelter Starter is now listed in the App Launcher.
1. Success! You can now start testing/using the app.

## Quick Start Checklist
Once you have installed Animal Shelter Starter, follow this checklist to confirm correct configuration.  All of these actions are done in Setup 

* Enable Path
* Update Page Layout assignments on the Animal Action Object
* Update Page Layout assignments on the Location Object
* Update Page Layout assignments on the Contact Object (optional)
* Load Breeds Data (See Breeds Migration document)
* Review and check Flows
* Review and check Custom Settings



