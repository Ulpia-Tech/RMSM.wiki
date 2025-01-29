You can upload a total of 3 files into the app: L3, Metadata security config, and custom tenant roles.

![image](https://github.com/user-attachments/assets/382cbae6-91b1-4b87-a893-f391178a5420)

## Upload When Starting the App

When you first start the app you have to select either an L3 or a Metadata security config file to start the app. The files with the roles are optional. After you select a file to be loaded into the app it will be saved and shown as selected the next time you open the upload menu.

## Upload After the App is Started

After the app is started and some data is loaded you can select and upload any one of the files. The files selected previously are shown in the menu.
- If you chose “Test the app“ no file will be shown as selected when you open the menu.
- If you decide to change either the L3 or the Metadata Security config files the changes you made to the configuration will be lost.

## Loading of L3 and Metadata Security Config

If you chose to load both an L3 file and a Metadata Security config file at the same time the app will aggregate the data from them and show it as one configuration. The attributes from the L3 that are not present in the configuration will be loaded with all actions forbidden for all roles. If an attribute is in the Metadata Security config, but not in the L3 file it will be marked with a warning.

![image](https://github.com/user-attachments/assets/b721da13-18c6-43d6-a341-67e6d5fc6e2a)

## Loading of Role Files

The app accepts two Role files - one with the system roles and one with the custom roles of the tenant. Both of them can be uploaded independently of the other. Once either of the files is loaded into the app the menu for adding a new role for the config will only allow the user to select from the roles found in the files. If a role exists in the config but is not found in one of the role files it will be marked with a warning.

![image](https://github.com/user-attachments/assets/cf381300-9d8c-44bc-9e85-53146b3ac652)

For more information on how to quickly update your permissions with ease, check the section on modifying the configuration in this document.