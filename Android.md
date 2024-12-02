# Limitations

Android devices require a connection to [www.google.com](https://www.google.com) to verify internet connectivity, so an Android device going through Netsweeper will report that it has no internet connection

The Netsweeper workaround is to add a new CNAME record on your local DNS server for your [local Google domain(s)](https://www.google.com/supported_domains) that points to forcesafesearch.google.com

Ideally any Android devices would need to be on a separate VLAN due to not inspecting the Google traffic.

# Client Filter

The Netsweeper Clinet Filter is a browseer replacementm. To install the client filter on an Android device this needs to enrolled into a MDM solution, otherwise this would provide filtering only

## Intune Configuration

*This guide assumes Android devices are already enrolled and a Managed Google Play has been linked*

Ensure the device is enrolled with "Corporate-owned, fully managed user device", if the device is enrolled with Kiosk enrollment we will not be able to return the username. 

In "APPS" -> "Android" click teh "+ Add", and select the "App Type" "Managed Google Play app" in the Google Play screen search for "Netsweeper" and select the "Netsweeper Client Filter" app

![netsweeper google Play](https://github.com/adambird79/netsweeper/blob/main/media/media/netsweeper-android-cf.jpg)

# Client Filter **VPN**

To install the client filter VPN on an Android device you will need to share the Google organisation ID with Wavenet support to request this application is shared to the managed Google Play account.