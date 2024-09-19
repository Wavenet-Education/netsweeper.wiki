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


![image](https://github.com/user-attachments/assets/f2772aca-057c-4ce0-939c-25ae8c96f479)

![image](https://github.com/user-attachments/assets/17b4cab2-3411-4a2c-b5a8-a988c8dad37c)

![image](https://github.com/user-attachments/assets/545ec2f5-ffd7-44a0-a246-94607715149c)

![image](https://github.com/user-attachments/assets/9c4879e8-b17a-4e3a-ab55-098104e52a6b)

![image](https://github.com/user-attachments/assets/7a7e6a80-b18e-4fe7-ae20-9f37038a19ab)

![image](https://github.com/user-attachments/assets/a04fb58d-8d68-4d73-a2d9-46deb23c90f4)

![image](https://github.com/user-attachments/assets/5d19f890-affd-4b31-8203-e9c8ce9627ad)

![image](https://github.com/user-attachments/assets/4f1774b1-9b2d-47fb-bc04-5b50894ca940)

![image](https://github.com/user-attachments/assets/11dba5ac-b43c-4afa-b015-58d2cec72b34)



## Deploying the WAgent

## Deploying the nMonitor client

# Manual Installation

## Manually Installing the SSL Certificate

Before anything we need to grab a copy of the SSL certificate for Netsweeper this can be downloaded from: 
[wavenet SSL](https://wavenetcloud.netsweeper.com/webadmin/tools/download_proxy_cert.php)

![image](https://github.com/user-attachments/assets/0293b795-43d1-438e-bc83-02cf126ebd7d)

![image](https://github.com/user-attachments/assets/0d244dc4-aeb3-4658-b1e2-3562c157bdf7)

![image](https://github.com/user-attachments/assets/611c7775-929c-4c2c-9239-fd004b91a63d)

![image](https://github.com/user-attachments/assets/409d3688-fdf4-424a-ba7a-f880094ea6be)

![image](https://github.com/user-attachments/assets/85bf5496-047c-408d-a66d-55ffc26d9227)

![image](https://github.com/user-attachments/assets/edba6d84-aafe-4696-9f42-41c9346b9936)


## Manually Installing the WAgent with a MST file

open a command prompt with Administrator privileges, this must be CMD and not Powershell.
The command we need to run to install the software is (change the TRANSFORMS=… part to match the MST for the school): 
msiexec /i "wagent.msi" /qn TRANSFORMS="123-4567 wagent transform filemst.mst"


## Manually Installing the nMonitor client with a MST file

open a command prompt with Administrator privileges, this must be CMD and not Powershell.
The command we need to run to install the software is (change the TRANSFORMS=… part to match the MST for the school): 
msiexec /i "nMonitor Client - 11.60.54.1 win64.msi" /qn TRANSFORMS="123-4567 nMonitor transform filemst.mst"

![image](https://github.com/user-attachments/assets/bb755e25-3a1f-4a35-a5d0-ab683feed470)

Once this is installed you will see the below icon in the system tray

![image](https://github.com/user-attachments/assets/dd51d5ad-177d-445d-ab1a-f4dd745c5b08)


