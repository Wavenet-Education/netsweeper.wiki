# EntraID

Setting up an [EntraID Sync](https://helpdesk.netsweeper.com/docs/8_2_Docs/8_2_Netsweeper_Docs/Content/Tools/Directory_Sync/Azure_Directory_Sync/Microsoft_Graph_Directory.htm?Highlight=entra)

>[!Warning]
>If you have conditional access you will need to allow the Netsweeper IP to bypass MFA

## EntraID Groups
For the EntraID Sync, we need to create some groups with a "nsw_" or similar unique prefix, the group should be a security group, the "Membership type" can be either "Assigned" or "Dynamic User" 

![EntraID Group](https://github.com/adambird79/netsweeper/blob/main/media/media/EntraID/group1.jpg)

# Intune

>[!NOTE]
>To prepare the applications for deployment you will need to download the [Microsoft-Win32-Content-Prep-Tool](https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool)

