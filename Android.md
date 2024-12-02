# Limitations

Android devices require a connection to [www.google.com](https://www.google.com) to verify internet connectivity, so an Android device going through Netsweeper will report that it has no internet connection

The Netsweeper workaround is to add a new CNAME record on your local DNS server for your [local Google domain(s)](https://www.google.com/supported_domains) that points to forcesafesearch.google.com

Ideally any Android devices would need to be on a separate VLAN due to not inspecting the Google traffic.

# Client Filter

To install the client filter on an Android device this would need to enrolled into a MDM solution, otherwise this would provide filtering only

# Client Filter **VPN**

To install the client filter VPN on an Android device you will need to share the Google organisation ID with Wavenet support to request this application is shared to the managed Google Play account.