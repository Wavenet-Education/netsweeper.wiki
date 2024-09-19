# Service Account

Create an account for the Netsweeper user, this user account only need to be a member of “Domain Users” and should NOT be a “Domain Administrator”
First check the “Advanced Features” is enabled under the View menu in Active Directory.

![image](https://github.com/user-attachments/assets/02c407df-9659-4e4e-bb22-aa1ea5a0f5b4)

If needed create a new Organisational Unit for this user otherwise create this user account with other service accounts. 
Right click on the white space in the folder and select “New” -> “User”

![image](https://github.com/user-attachments/assets/12974401-611c-459a-9bf3-7f94bc0182fb)

Fill out the form naming the account to fit in with the schools’ naming conventions. Click “Next” when done.

![image](https://github.com/user-attachments/assets/bcdec52d-d14a-41a3-9f60-1249d67860d0)

Set a complex password and tick the “Password never expires” box, then click “Next”

![image](https://github.com/user-attachments/assets/532968e5-f02e-4843-bc92-ba1fc41b04dd)

On the next screen, click “Finish”

![image](https://github.com/user-attachments/assets/857835da-3b70-4771-ad8a-4b3ed20b41e3)

Once we have created the user either double click on the user account or right click and select “Properties”
When the screen loads you should the “Attribute Editor” tab, if not go back and make sure you enabled “Advanced Features” under the view menu. Select the “Attribute Editor” tab.

![image](https://github.com/user-attachments/assets/62abb983-e7cd-4899-8e51-4f20dde55995)

In the “Attribute Editor" tab scroll down and find the entry “distinguishedName” and click the “View” button. The value will look something like this: “CN=svc netsweeper,OU=Netsweeper,DC=domain,DC=local” make a note of this value Netsweeper requires this for the LDAP Sync.   

![image](https://github.com/user-attachments/assets/e5765246-f27a-4096-a5a4-72787e61bfee)

# Filtering Groups

The filtering groups should be created using the prefix nsw_

To create the filtering groups go to the “Organisational Unit” where you store Active Directory groups or create a new location.
Right click in the white space on the right and select “New” -> “Group”

![image](https://github.com/user-attachments/assets/d439e18b-9455-4db0-932d-66e9f40df02d)

The Group name should be set here with the prefix nsw_
So in the example below we have setup the filtering group for staff with the name nsw_staff

![image](https://github.com/user-attachments/assets/e0f39384-8309-45b5-8b2b-8a17566a087a)

Once the groups have been created add the required users to the group, groups can be nested in here but be careful making sure a user doesn’t end up being a member of multiple filtering groups.

# Group Policy

## Deploy SSL Certificate

Before anything we need to grab a copy of the SSL certificate for Netsweeper this can be downloaded from: 
[wavenet SSL](https://wavenetcloud.netsweeper.com/webadmin/tools/download_proxy_cert.php)


## Deploying the WAgent

## Deploying the nMonitor client

# Manual Installation

## Manually Installing the SSL Certificate

## Manually Installing the WAgent with a MST file

## Manually Installing the nMonitor client with a MST file