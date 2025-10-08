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

Prepare the WAgent and nMonitor as you would for [Windows](https://github.com/Wavenet-Education/netsweeper/wiki/Windows#create-netsweeper-windows-agents)
>[!NOTE]
>highly recommend just editing the MSI and not creating the transform for ease

From a powershell or command window browse to the location you extracted the Microsoft-Win32-Content-Prep-Tool e.g.

``` text
cd C:\Microsoft-Win32-Content-Prep-Tool-1.8.6\
```
Once there you can run the command below changing the locations of the "Input Folder", "MSI" and "Output Folder"

``` powershell
IntuneWinAppUtil.exe -c c:\intune\input -s wagent.msi -o c:\intune\output
IntuneWinAppUtil.exe -c c:\intune\input -s nmonitor.msi -o c:\intune\output
```

The above requires the MSI in the folder "C:\Intune\Input" and will create the intunewinapp file in the folder "C:\Intune\Output"

