# Introduction
Detailed here is the migration process and steps to migrate to the new Breeds solution introduced in version 1.12 of the Animal Shelter Starter Pack.

If you have installed Animal Shelter Starter Pack post November 16th 2022 for the first time you will automatically be using the new Breeds solution, therefore no action needs to be taken.  However, if you are upgrading from a previous version you will need to follow the steps outlined in this document to take advantage of the new Breeds solution

# Considerations
## Audience
You should have admin knowledge of Salesforce before attempting to step through this guide. If you are not an admin user of Salesforce and would like to implement this solution, complete the [[Data Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management)] module on Trailhead.

## Assumptions
This document assumes that you have an understanding of, and have been using the Animal Shelter Starter Pack.  If you do not have this understanding then please read the Implementation and Getting Started Guide before continuing.

### What if I don’t want to use the new Breeds Solution
Version 1.12 of Animal Shelter Starter Pack will ship with the new Breeds solution already enabled, and to take advantage of this new solution you will need to follow this guide to migrate your data, we highly recommend that you do adopt the new Breeds solution.

If you would like to maintain the ‘Legacy’ Breeds solution which is based on Global Dependent Picklists, then you can.  To do this you will need to Edit the following:

* Animal Page Layout - Remove the new Breed fields, and add the Legacy Breed fields
* Animal Compact Layout - Remove the new Breed fields, and add the Legacy Breed fields
* Animal Lightning Record Page - Remove the new Breed fields, and add the Legacy Breed fields
* Optionally remove the Breeds object from the Animal Shelter App