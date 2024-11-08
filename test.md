# Table of Contents

[Windows Configuration
[3](#windows-configuration)](#windows-configuration)

[Netsweeper Service Account
[3](#netsweeper-service-account)](#netsweeper-service-account)

[Create Filtering groups
[6](#create-filtering-groups)](#create-filtering-groups)

[Deploying SSL Certificate
[7](#deploying-ssl-certificate)](#deploying-ssl-certificate)

[Deploying SSL via Group Policy
[8](#deploying-ssl-via-group-policy)](#deploying-ssl-via-group-policy)

[Deploying SSL manually
[12](#deploying-ssl-manually)](#deploying-ssl-manually)

[Deploying WAgent [15](#deploying-wagent)](#deploying-wagent)

[Deploying WAgent Group Policy
[15](#deploying-wagent-group-policy)](#deploying-wagent-group-policy)

[Deploying WAgent (Manual Installation)
[20](#deploying-wagent-manual-installation)](#deploying-wagent-manual-installation)

[Deploying nMonitor [20](#deploying-nmonitor)](#deploying-nmonitor)

[Deploying nMonitor – Group Policy
[20](#deploying-nmonitor-group-policy)](#deploying-nmonitor-group-policy)

[nMonitor (Manual Installation)
[25](#nmonitor-manual-installation)](#nmonitor-manual-installation)

[Apple Configuration [26](#apple-configuration)](#apple-configuration)

[iPad (IOS) [26](#ipad-ios)](#ipad-ios)

[Microsoft Endpoint Manager (IOS)
[26](#microsoft-endpoint-manager-ios)](#microsoft-endpoint-manager-ios)

[Google Configuration
[30](#google-configuration)](#google-configuration)

[ChromeOS [30](#chromeos)](#chromeos)

[Firewall Setup [31](#firewall-setup)](#firewall-setup)

[GRE Tunnel Configuration
[31](#gre-tunnel-configuration)](#gre-tunnel-configuration)

[Staic Route [32](#staic-route)](#staic-route)

[Policy Route [32](#policy-route)](#policy-route)

[Firewall Policy [34](#firewall-policy)](#firewall-policy)

[Netsweeper [35](#netsweeper)](#netsweeper)

[Policies [35](#policies)](#policies)

[Groups [35](#groups)](#groups)

[Policies [36](#policies-1)](#policies-1)

[Clients [37](#clients)](#clients)

[Lists [37](#lists)](#lists)

[Accounts [39](#accounts)](#accounts)

[Accounts [39](#accounts-1)](#accounts-1)

[Tools [40](#tools)](#tools)

[Agent [40](#agent)](#agent)

[Client Filter Settings
[41](#client-filter-settings)](#client-filter-settings)

[Directory Sync [42](#directory-sync)](#directory-sync)

[Add Directory Sync [42](#add-directory-sync)](#add-directory-sync)

[Category Lookup [44](#category-lookup)](#category-lookup)

[Trace Request [44](#trace-request)](#trace-request)

[Reports [45](#reports)](#reports)

[Demand Reports [45](#demand-reports)](#demand-reports)

[Scheduled Reports [45](#scheduled-reports)](#scheduled-reports)

[Logs [47](#logs)](#logs)

[Request Logs [47](#request-logs)](#request-logs)

[Setup Flow [47](#setup-flow)](#setup-flow)

[Support [49](#support)](#support)

[Useful Netsweeper links
[49](#useful-netsweeper-links)](#useful-netsweeper-links)

# Windows Configuration

## Netsweeper Service Account

Create an account for the Netsweeper user, this user account only need
to be a member of “Domain Users” and should **NOT** be a “Domain
Administrator”

First check the “Advanced Features” is enabled under the View menu in
Active Directory.

<img src="https://github.com/adambird79/netsweeper/blob/main/https://github.com/adambird79/netsweeper/blob/main/media/media/image1.png"
style="width:4.6569in;height:2.75038in"
alt="A screenshot of a computer Description automatically generated" />

If needed create a new Organisational Unit for this user otherwise
create this user account with other service accounts.

Right click on the white space in the folder and select “New” -\> “User”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image2.png"
style="width:3.17717in;height:2.3622in"
alt="A screenshot of a computer program Description automatically generated" />

Fill out the form naming the account to fit in with the schools’ naming
conventions. Click “Next” when done.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image3.png"
style="width:3.63386in;height:3.14961in"
alt="A screenshot of a computer Description automatically generated" />

Set a complex password and tick the “Password never expires” box, then
click “Next”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image4.png"
style="width:3.61811in;height:3.14961in"
alt="A screenshot of a computer Description automatically generated" />

On the next screen, click “Finish”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image5.png"
style="width:3.63386in;height:3.14961in"
alt="A screenshot of a computer Description automatically generated" />

Once we have created the user either double click on the user account or
right click and select “Properties”

When the screen loads you should the “Attribute Editor” tab, if not go
back and make sure you enabled “Advanced Features” under the view menu.
Select the “Attribute Editor” tab.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image6.png"
style="width:3.50787in;height:4.72441in" />

In the “Attribute Editor" tab scroll down and find the entry
“distinguishedName” and click the “View” button. The value will look
something like this: “*CN=svc
netsweeper,OU=Netsweeper,DC=domain,DC=local”* make a note of this value
Netsweeper requires this for the LDAP Sync.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image7.png"
style="width:4.36519in;height:5.77164in"
alt="A screenshot of a computer program Description automatically generated" />

## Create Filtering groups

To create the filtering groups go to the “Organisational Unit” where you
store Active Directory groups or create a new location.

Right click in the white space on the right and select “New” -\> “Group”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image8.png"
style="width:3.29134in;height:2.3622in"
alt="A screenshot of a computer program Description automatically generated" />

The Group name should be set here with the prefix **nsw\_**

So in the example below we have setup the filtering group for staff with
the name **nsw_staff**

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image9.png"
style="width:4.56314in;height:3.93805in"
alt="A screenshot of a group Description automatically generated" />

Once the groups have been created add the required users to the group,
groups can be nested in here but be careful making sure a user doesn’t
end up being a member of multiple filtering groups.

## Deploying SSL Certificate

Before anything we need to grab a copy of the SSL certificate for
Netsweeper this can be downloaded from:

<https://wavenetcloud.netsweeper.com/webadmin/tools/download_proxy_cert.php>

### Deploying SSL via Group Policy

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image10.png"
style="width:4.13599in;height:1.8961in"
alt="A screenshot of a computer login Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image11.png"
style="width:3.53174in;height:4.18808in"
alt="A screenshot of a computer Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image12.png"
style="width:6.26806in;height:4.44792in" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image13.png"
style="width:5.00394in;height:3.93701in"
alt="A screenshot of a certificate Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image14.png"
style="width:4.06693in;height:3.93701in"
alt="A screenshot of a computer Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image15.png"
style="width:5.5315in;height:3.93701in" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image16.png"
style="width:4.11024in;height:3.93701in"
alt="A screenshot of a computer Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image17.png"
style="width:4.12598in;height:3.93701in"
alt="A screenshot of a computer Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image18.png"
style="width:4.09449in;height:3.93701in"
alt="A screenshot of a certificate Description automatically generated" />

### Deploying SSL manually

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image19.png"
style="width:3.77953in;height:2.75591in"
alt="A screenshot of a computer error Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image20.png"
style="width:3.07087in;height:3.93701in" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image21.png"
style="width:4.05906in;height:3.93701in" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image22.png"
style="width:4.0748in;height:3.93701in" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image23.png"
style="width:4.03543in;height:3.93701in"
alt="A screenshot of a computer Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image24.png"
style="width:4.04331in;height:3.93701in"
alt="A screenshot of a certificate Description automatically generated" />

## Deploying WAgent

The WAgent can be installed prior to going live with the filtering
system.

### Deploying WAgent Group Policy

In group policy management create a new group policy, setting the name
to fit in with the schools group policy naming conventions.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image25.png"
style="width:6.26806in;height:4.03264in" />

In this example we call the group policy “Software Deployment”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image26.png"
style="width:4.0839in;height:1.91693in"
alt="A screenshot of a computer Description automatically generated" />

Once created location the group policy and right click on this and
select “Edit”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image27.png"
style="width:4.02139in;height:3.9693in" />

Once this opens browse to “Computer Configuration” -\> “Policies” -\>
“Software Settings” -\> “Software installation”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image28.png"
style="width:6.26806in;height:2.33958in"
alt="A screenshot of a computer Description automatically generated" />

Right click on the white space and select “New” -\> “Package”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image29.png"
style="width:3.39631in;height:2.5316in"
alt="A screenshot of a computer Description automatically generated" />

Here browse to the UNC path of the share where the software is stored.
In the below example we browse to the location
[\\DC01\Software](file:///\\DC01\Software) and select the MSI package
named “Netsweeper Workstation Agent - 4.40.54.54-windows.msi” and click
“Open”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image30.png"
style="width:6.26806in;height:4.44306in"
alt="A screenshot of a computer Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image31.png"
style="width:3.62551in;height:2.54202in"
alt="A screenshot of a software Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image32.png"
style="width:4.13542in;height:4.6875in" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image33.png"
style="width:6.26806in;height:4.38889in"
alt="A screenshot of a computer Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image34.png"
style="width:4.15683in;height:4.71941in"
alt="A screenshot of a computer Description automatically generated" />

### Deploying WAgent (Manual Installation)

open a command prompt with Administrator privileges, this must be
**CMD** and not Powershell.

The command we need to run to install the software is (change the
TRANSFORMS=… part to match the MST for the school):

msiexec /i "wagent.msi" /qn TRANSFORMS="123-4567 wagent transform
filemst.mst"

## Deploying nMonitor

nMonitor is the software required for the filtering with onGuard, this
should be deployed when ready to “Go Live”

### Deploying nMonitor – Group Policy

In group policy management create a new group policy, setting the name
to fit in with the schools group policy naming conventions.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image25.png"
style="width:6.26806in;height:4.03264in" />

In this example we call the group policy “Software Deployment”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image26.png"
style="width:4.0839in;height:1.91693in"
alt="A screenshot of a computer Description automatically generated" />

Once created location the group policy and right click on this and
select “Edit”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image27.png"
style="width:4.02139in;height:3.9693in" />

Once this opens browse to “Computer Configuration” -\> “Policies” -\>
“Software Settings” -\> “Software installation”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image28.png"
style="width:6.26806in;height:2.33958in"
alt="A screenshot of a computer Description automatically generated" />

Right click on the white space and select “New” -\> “Package”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image29.png"
style="width:3.39631in;height:2.5316in"
alt="A screenshot of a computer Description automatically generated" />

Here browse to the UNC path of the share where the software is stored.
In the below example we browse to the location
[\\DC01\Software](file:///\\DC01\Software) and select the MSI package
named “nMonitor Client – 11.60.54.1 win64.msi” and click “Open”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image35.png"
style="width:6.26806in;height:4.67361in"
alt="A screenshot of a computer Description automatically generated" />

Once this has been selected, and clicked “Open” the next screen we need
to change the default option from “Assigned” to “**Advanced**”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image31.png"
style="width:3.62551in;height:2.54202in"
alt="A screenshot of a software Description automatically generated" />

When the option has been set to “Advanced” click Ok. Then select the tab
“Modifications” on the screen that loads.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image36.png"
style="width:4.07292in;height:4.67708in" />

On the “Modifications” screen click “Add” and you should see the MST
file, assuming you have stored this in the same location as the MSI
installation file.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image37.png"
style="width:4.13542in;height:4.75in" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image38.png"
style="width:5.26772in;height:3.93701in"
alt="A screenshot of a computer Description automatically generated" />

Once the MST is selected, click Ok.

On the next screen, click OK again and this is now configured.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image39.png"
style="width:3.43701in;height:3.93701in"
alt="A screenshot of a computer program Description automatically generated" />

## 

### nMonitor (Manual Installation)

open a command prompt with Administrator privileges, this must be
**CMD** and not Powershell.

The command we need to run to install the software is (change the
TRANSFORMS=… part to match the MST for the school):

msiexec /i "nMonitor Client - 11.60.54.1 win64.msi" /qn
TRANSFORMS="123-4567 nMonitor transform filemst.mst"

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image40.png"
style="width:6.26806in;height:1.71111in"
alt="A computer screen with text on it Description automatically generated" />

Once this is installed you will see the below icon in the system tray

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image41.png"
style="width:0.40631in;height:0.30213in" />

# Apple Configuration

## iPad (IOS)

Where onGuard is sold to cover IOS devices we need to have a MDM
in-place, without a MDM onGuard (nMonitor) is not possible.

The nMonitor app should be purchased from the MDM (this is free).
nMonitor is a replacement browser and to ensure monitoring is effective
any other browsers should be disabled via the MDM

Where a MDM is not in-place we can only install the SSL certificate and
enable filtering on the devices, note this would be a manual process
adding time to the project.

\<?xml version="1.0" encoding="UTF-8"?\>

\<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd"\>

\<plist version="1.0"\>

\<dict\>

    \<key\>configedit\</key\>

    \<string\>-p filter.wavenetcloud.netsweeper.com:3431 -y
josephs_spirit -f 958209 -n %Name% -d 343-2006 -g nsw_pupil\</string\>

\</dict\>

\</plist\>

Where we have used %Name% this is a variable defined by the MDM, and
will vary between different MDM solutions.

## Microsoft Endpoint Manager (IOS)

To setup Microsoft Endpoint Manager for you will need to have the client
filter plist files prepared already.

Login to: <https://intune.microsoft.com>

Then go to “Apps” -\> “iOS/iPadOS”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image42.png"
style="width:3.40157in;height:3.93701in" />

Then click “+ Add” and then on the new blade select the drop down and
“iOS store app” once selected click “Select”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image43.png"
style="width:6.26806in;height:2.56111in" />

On this next screen select “Search the App Store”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image44.png"
style="width:3.9445in;height:1.86955in"
alt="A screenshot of a computer Description automatically generated" />

Search for “Netsweeper” this returns the fewest results

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image45.png"
style="width:6.26806in;height:1.60208in"
alt="A screenshot of a computer Description automatically generated" />

Once selected you will the following screen

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image46.png"
style="width:3.05906in;height:3.93701in"
alt="A screenshot of a computer Description automatically generated" />

Click “Next” and the assign to the groups / devices that should be
receiving the app. Then on the next screen click “Create”.

Once the App is created, we need to push the configuration out to the
App. To do this we need to create a configuration policy in “App
Configuration Policies”.

Still under “Apps” click the “App configuration policies" then click the
“+ Add” and select "Managed Devices.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image47.png"
style="width:5.38976in;height:3.93701in" />

On this next page we need to complete the following:

Name – Should be something identifiable (e.g. IOS – Netsweeper Client
Filter – Pupil)

Platform: iOS/iPadOS

Targeted app: click “Select app” and find the “Netsweeper Client Filter”
in the list

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image48.png"
style="width:6.26806in;height:3.80208in" />

The next screen we need to import the plist settings, for “Configuration
settings format” I select “Enter XML data”, now in the box at the bottom
we need to enter the XML from the plist, inTune only accepts the XML
between the tags \<dict\> and \</dict\> as below:

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image49.png"
style="width:4.57087in;height:3.93701in"
alt="A screenshot of a computer Description automatically generated" />

Click “Next” and assign to the required groups and the under “Review +
Create” click “Create”

# Google Configuration

## ChromeOS

The Chrome extension that is required by the onGuard (Client Filter) is
“kdbgbpcphmnekmkhbcfmbdahceffhddn”

The below JSON should be amended and applied.

{

    "policyserver":

    {

        "Value": "filter.wavenetcloud.netsweeper.com:3431"

    },

    "makeopts":

    {

        "Value": "-y josephs_spirit -f 923649 -g nsw_pupil -d 343-2006
-t 987"

    },

    "whitelist":

    {

    "Value": \["stylesheet://, 1","script://, 1","image://, 1","font://,
1","object://, 1","ping://, 1","csp_report://, 1","media://,
1","websocket://, 1","other://, 1","filesystem:, 1"\]

    }

}

# Firewall Setup

The preference for moving traffic to Netsweeper is via a GRE tunnel
assuming the Firewall supports this, if not we have the option of using
IPSEC

The downsides to IPSEC are the overhead of encrypting the data, setting
a FortiGate up to route all traffic via the IPSEC will cut off remote
connections making the IPSEC only possible if you are onsite.

We need to advise Netsweeper which type of tunnel we are using when
onboarding the customer, though this can be changed later, changing an
active tunnel will mean disrupting the filterring.

The below is for specifically for FortiGate firewalls but the theory can
be applied to other brands, Meraki firewalls have been shown to not work

## GRE Tunnel Configuration

This is done via the CLI and cannot be completed via the GUI, the
details below are a guide and the highlighted items are the items that
change from site to site.

*config system gre-tunnel*

*edit "toNetsweeper"*

*set interface "<span class="mark">wan</span>"*

*set remote-gw 185.222.115.98*

*set local-gw <span class="mark">81.138.21.53</span>*

*next*

*end*

*config system interface*

*edit "toNetsweeper"*

*set vdom "root"*

*set ip <span class="mark">172.16.0.73 255.255.255.255</span>*

*set allowaccess ping*

*set type tunnel*

*set remote-ip <span class="mark">172.16.0.74 255.255.255.252</span>*

*set snmp-index 12*

*set interface "<span class="mark">wan</span>"*

*next*

*end*

## Staic Route

Create a static route for 0.0.0.0/0 with the interface set to the
“toNetsweeper” interface.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image50.png"
style="width:5.18822in;height:2.417in" />

## Policy Route

We need to create policy routes on the FortiGate for the following:

TCP/UDP 443

TCP/UDP 80

This can be either completed via the CLI or GUI, the code is below
(required changes are highlighted):

edit 0

set input-device "lan"

set srcaddr "Lan"

set dstaddr "all"

set protocol 6

set start-port 443

set end-port 443

set gateway <span class="mark">172.16.0.74</span>

set output-device "toNetsweeper"

next

edit 0

set input-device "lan"

set srcaddr "Lan"

set dstaddr "all"

set protocol 17

set start-port 443

set end-port 443

set gateway <span class="mark">172.16.0.74</span>

set output-device "toNetsweeper"

next

edit 0

set input-device "lan"

set srcaddr "Lan"

set dstaddr "all"

set protocol 6

set start-port 80

set end-port 80

set gateway <span class="mark">172.16.0.74</span>

set output-device "toNetsweeper"

next

edit 0

set input-device "lan"

set srcaddr "Lan"

set dstaddr "all"

set protocol 6

set start-port 3431

set end-port 3432

set gateway <span class="mark">123.123.123.123</span>

set output-device "wan"

next

end

Here is the GUI setup, this shows TCP 443 for the others change the
Protocol and Destination Ports

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image51.png"
style="width:2.59016in;height:4.21928in"
alt="A screenshot of a computer Description automatically generated" />

## Firewall Policy

We need at least 2 policies creating, the first is to disable QUIC
TCP/UDP 80 & 443 this should really already be implemented. The second
rule is to allow HTTP(S) traffic from LAN to “toNetsweeper” with NAT
disabled.

My preference for this rule would be to split this out per VLAN so
egress traffic can be monitored per VLAN

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image52.png"
style="width:3.76423in;height:4.06869in"
alt="A screenshot of a computer Description automatically generated" />

Where onGuard is used we need to create a policy for TCP port 3431 &
3432 from the LAN to WAN with a destination address of either the FQDN
“filter.wavenetcloud.netsweeper.com” or to the IP “185.222.115.98” this
will ensure that no other proxy can get outbound traffic on these ports.

For completeness a deny should be inserted for any HTTP(S) from LAN to
WAN so in the event of a VPN failure web traffic stops.

# Netsweeper

URL for Netsweeper Hosted is:
<https://wavenetcloud.netsweeper.com/webadmin/common>

The Hosted version of Netsweeper doesn’t always require the AD Sync
setting up, AD Sync should only be used when there is an level of
complexity to the deployment (such as BYOD, Radius).

If a customer has been onboarded already then we shouldn’t have too much
to configure here.

## Policies 

### Groups

In Policies -\> groups if the groups haven’t been created or we need
additional groups and this is a basic school setup then click the “+”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image53.png"
style="width:5.29921in;height:3.14961in"
alt="A screenshot of a computer Description automatically generated" />

On the group creation screen, we need to enter the group name, notice
here we are appending the group name with the DFE code. We put the
school name in the description to aid searching.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image54.png"
style="width:6.26806in;height:1.60417in"
alt="A screenshot of a computer Description automatically generated" />

Once you have pressed submit the following screen will load.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image55.png"
style="width:6.26806in;height:2.35347in"
alt="A screenshot of a computer Description automatically generated" />

### Policies

### Clients

“Policies” -\> “Clients” this is the local networks used by the schools
click the “+” to add a new network

Group – this should be the pupil groups

Client Type – set this to “Network Subnet”

Client Settings:

Client Name – name@dfe-code e.g. wireless@123-4567

IP Address or Range – This should be the Network Address e.g. 10.1.2.0

Subnet Mask: this should be the subnet mask for the network e.g.
255.255.255.0

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image56.png"
style="width:6.26806in;height:4.07569in"
alt="A screenshot of a computer Description automatically generated" />

### Lists

In lists we can create 2 kinds of list “Local” and “Shared” lists, I
would recommend creating “Shared” lists as these can be re-used for
other Policy Groups

To Create a list click the “+”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image57.png"
style="width:6.26806in;height:3.92917in"
alt="A screenshot of a computer Description automatically generated" />

On this next screen we need to name the list this should be either the
trust name or DFE code and usage such as “allow” or “deny” e.g.
“123-4567 – allow” so we can identify where lists are used or controlled
by. Comments is not required but can be helpful in identifying how the
list is used.

List assignments this can be left blank but **Don’t tick “System Wide
List” or “Filter Bypass List”**

Restrictions this forces the list to be a particular type e.g an allow
list this can be left blank and the list used for multiple purposes.
Though usually we would tick “allow”, “deny” etc.

The “Add Sysop” should be used to add any other people to view or manage
the list.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image58.png"
style="width:6.26806in;height:3.13403in"
alt="A screenshot of a computer Description automatically generated" />

## Accounts

### Accounts

To create a user account for the end users go to “Accounts” -\>
“Accounts” and click the “+” on the next screen select “Advanced”

Login Name – needs to be the email address of the user

First name:

Last name:

Email Address – this should be the users email address

Organization – This should be the school name

Account Password – this should be complex and no longer than 15
characters

Classification – should be “Sysop”

Account Template – this will vary depending on the site but generally
this would be any of the “Customer” prefixed group.

Change password on login – tick this box

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image59.png"
style="width:6.26806in;height:4.86667in"
alt="A screenshot of a computer Description automatically generated" />

Once the user is created you can then go back in and select the “Groups”
tab and assign to any groups the user should see.

## Tools

### Agent

General Settings:

Under “Tools” -\> “Agent” click the “+”

Configuration Name - this should be the schools DFE Code

Comments – should be the school name

Client Settings:

Cleanup All Expired IP Addresses - should be ticked

Expire Clients on Logout – should be ticked

Max Login Sessions – this should be set to 5 or 10 but never unlimited

Append to User Name – this should be the schools DFE Code e.g. 123-4567

Group Settings:

Append to Group – should be the schools DFE Code e.g. 123-4567

Client Default Groups – should be pupil group e.g. nsw_pupil@123-4567

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image60.png"
style="width:6.26806in;height:4.14514in"
alt="A screenshot of a computer Description automatically generated" />

### Client Filter Settings

Client Filters are used for the onGuard monitoring, setting these up as
per the below:

1.  Click on the “+” at the top of the page  
    <img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image61.png"
    style="width:3.81303in;height:2.09404in"
    alt="A screenshot of a computer Description automatically generated" />

2.  On the next screen, we need to complete the following:

    1.  Name

    2.  Restrict to Platform – if this is the first Client Filter for a
        school then leave as “All Platforms” if not then set as required

    3.  Description – make sure this has the School name and DFE as a
        minimum

3.  Click Submit and then go into Settings, we don’t have much to change
    in here

    1.  “Liger First Time Login Redirect” this should be set to “RUS No
        Profile”

    2.  “Local Network Detection Network” this should be set to (where
        123.123.123.123 is the schools external IP address):  
        0.0.0.0 rus  
        123.123.123.123 allow

    3.  “nMonitor Config” should be set to the value:  
        --webadmin=https://wavenetcloud.netsweeper.com/webadmin/ --log=0
        --ocr_disabled=0 --ocr_image_compare_disabled=0
        --ocr_matched_category_compare=0 --ocr_disable_words_compare=0
        --ocr_disable_input_compare=0 --ocr_timeout_recapture=5
        --keylog_disabled=0 --keylog_buffer_size=1024
        --keylog_timeout_send=1 --keylog_timeout_clear=30
        --image_quality=50 --image_target_width=0
        --image_target_height=0 --tray_disabled=0 --tray_menu_disabled=0

    4.  “nFilter Exceptions” should be set as “NS Exceptions – Windows”
        and “NS Exceptions – Decrypt List”

4.  Click on Submit

#### Client Filter – remote upgrade

The client filter can be remotely upgraded if the option is set to allow
this (we have set this option on all current deployments)

If the Client filter at the bottom of the setting you will see “nUpdate
Config”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image62.png"
style="width:6.26806in;height:0.24931in" />

The current update config to upgrade to latest GA version (v12.50.55.55)
is:

--enabled=1
--url=https://upgradecf.netsweeper.com/clientfilter/netsweeper/untested/Netsweeper%20Client%20Filter%20-%2012.50.55.55%20win64.json
--log=3

### Directory Sync

The directory sync on the Hosted Netsweeper should only be used in more
complex deployments such as sites that use EntraID, Google or where
something like Radius is used on-site for BYOD authentication

### Add Directory Sync

To add a Directory Sync go to “Tools” -\> “Directory Sync” and client
the “+”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image63.png"
style="width:2.62083in;height:2.88125in" />

On the next screen complete the “Search Base Name” usually we use the
DFE code and school name and tick the “Enable Directory Sync Service”
checkbox and click submit, this then puts you back at the Directory Sync
main page, search for the newly created Directory Sync and click the
“Search Base” to edit.

On this page we need to select the Directory Type, this is usually
“Windows Active Directory”, the “Connection String” should be the
account DistinguishedName, “Password” is the account password and
“Search Base” should be the location of the groups, this can be set as
the root of the domain. Next we set the Append Group and Append Client
these are both to be the school DFE Code, “Clone from Template” can be
set to a template usually we opt for “Wavenet Template”. The “Managers”
only needs completing when a 3<sup>rd</sup> party will be managing.

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image64.png"
style="width:6.26806in;height:4.28681in"
alt="A screenshot of a computer Description automatically generated" />

Servers is Domain Controller, when you click Add server enter the IP of
the server this will mostly be the external IP of the customer with a
port forward, but in some cases this will be the internal address
depending how we present to Netsweeper, once the IP is entered you can
click “Test Connection” and test the link  
<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image65.png"
style="width:2.23515in;height:1.37187in"
alt="A screenshot of a computer Description automatically generated" /><img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image66.png"
style="width:1.91175in;height:1.39967in"
alt="A screenshot of a computer Description automatically generated" />

The Prefix should be set to “nsw\_” this is to identify the filtering
groups we created in Active Directory.

To Force a Sync with Active Directory click “Sync Options” at the top
right and then click “Run a Complete SYNC”

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image67.png"
style="width:6.26806in;height:1.79653in"
alt="A screenshot of a computer Description automatically generated" />

### Category Lookup

The Category Lookup can be used to identify which categories a site
belongs to

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image68.png"
style="width:6.26806in;height:2.45625in"
alt="A screenshot of a computer Description automatically generated" />

### Trace Request

The Trace Request screen allows us to trace a URL through the Netsweeper
system, the following shows the options, we need to complete any one of
“Client Name”, Client IP Address”, “Group Name” or “Policy Name” in the
top half and then “URL” or “Destination IP Address" in the second half.

The “Show all Steps” should also be selected to show all the steps taken

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image69.png"
style="width:6.26806in;height:3.55208in"
alt="A screenshot of a computer Description automatically generated" />

This is an example of a completed trace request showing all the steps
for the site 888.com

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image70.png"
style="width:6.26806in;height:3.20972in"
alt="A screenshot of a computer Description automatically generated" />

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image71.png"
style="width:6.26806in;height:4.20278in"
alt="A screenshot of a computer Description automatically generated" />

## Reports

Both Demand and Scheduled reports are the same setup procedure

### Demand Reports

Demand reports are for one off reports e.g. running a report for a
user’s activity.

### Scheduled Reports

Scheduled reports run according to the schedule and the interval can be
as the screenshot:

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image72.png"
style="width:1.3231in;height:2.36491in"
alt="A screenshot of a computer Description automatically generated" />

A scheduled report should be configured to not send if there is no data,
so if a report runs every 5 mintues then the recipient would only get a
new report when there is data within the report.

For new customers the report “Template - Daily Safeguarding report
(Pupils and Staff)” should be cloned and named accordingly.

Once named the click “Add Filter” and then usually we would apply this
to policy groups

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image73.png"
style="width:6.26042in;height:2.90625in" />

Then the “Delivery Options” should be setup

<img src="https://github.com/adambird79/netsweeper/blob/main/media/media/image74.png"
style="width:6.26806in;height:2.23264in"
alt="A screenshot of a computer Description automatically generated" />

Once completed click the “Save Report” button

# Logs

## Request Logs

This is possibly the best troubleshooting feature we have access to
where the traffic can be monitored, you will only see the logs for the
groups / Networks you have permissions for.

# Setup Flow

The Steps to complete a Netsweeper installation are as follows (Steps 8
onwards can be completed by Wavenet site engineer):

1.  Check current firewall for compatibility (if not replacing) if not
    pass back to sales

2.  Check MDM is in place – if not pass back to sales

    1.  No MDM = no nMonitor for IOS / Chromebooks / Android

3.  Check for any complexity (Radius, BYOD, etc.)

    1.  This will add time to the project, will vary depending on what
        is needed

4.  Complete order form – specify on form type of VPN required (GRE /
    IPSEC)

    1.  FortiGate – GRE is preferred

5.  Send to Nick Levey at Netsweeper –

    1.  Officially I think this is 10 days

6.  Complete network documentation / send onto customer to complete

7.  Wavenet can prep – day2

    1.  WAGent and nMonitor MSI / MST files

    2.  Webadmin configuration

        1.  Groups

        2.  Policies

        3.  Client Networks

        4.  Agent configurations

8.  Windows / MDM deployments

    1.  SSL pushed (All devices)

    2.  Windows WAGent pushed

    3.  Active Directory Groups

    <!-- -->

    1.  Export of current filter lists

    2.  Import of current filter lists

9.  Build VPN configuration on Firewall when Netsweeper send this over

    1.  This is the only part we rely on Netsweeper for

10. Schedule resource + on-site engineer

11. Installation of new line / Firewall if needed and test VPN

12. Switch school over

13. Deployed nMonitor to required devices

    1.  Not all schools want this on all devices

14. Testing

15. School to complete onGuard contact form

    1.  Send this to Nick Levey for service activation

16. Arrange onGuard training for school with Netsweeper

17. Project Sign-off

The setup flow for Netsweeper from start to finish should look like
this:

![](https://github.com/adambird79/netsweeper/blob/main/media/media/image75.emf)

![](https://github.com/adambird79/netsweeper/blob/main/media/media/image76.emf)

# Support

Any issues that cannot be resolved by the Wavenet helpdesk should be
logged via email to <support@netsweeper.com> they can also be called on
the following UK number [08000465808](tel://08000465808/) an email
ticket is preferrable as the UK phone is 10am to 5pm, but emails are
picked up out of hours by the various global support teams.

# Useful Netsweeper links

Netsweeper instance status

<https://netsweeper.statuspage.io/>

Netswepeer – Getting Starter

<https://helpdesk.netsweeper.com/docs/8_2_Docs/8_2_Getting_Started/Content/Getting_Started/8_2_Getting_Started.htm>

WAgent – release notes and downloads (Note EA are Early Access and
should only be used when recommended by Netsweeeper support)

<https://helpdesk.netsweeper.com/docs/8_2_Docs/8_2_Netsweeper_Docs/Content/Release_Notes/WAGENT_Release_Notes/Contents__Wagent_Release_Notes.htm>

Windows Active Directory Directory Sync

<https://helpdesk.netsweeper.com/docs/8_2_Docs/8_2_Netsweeper_Docs/Content/Tools/Directory_Sync/Directory_Sync_Configuration/Configuration_DirSync.htm>

AzureAD Directory Sync

<https://helpdesk.netsweeper.com/docs/8_2_Docs/8_2_Netsweeper_Docs/Content/Tools/Directory_Sync/Azure_Directory_Sync/Azure_Directory_Sync.htm>

Microsoft Graph Directory Sync

<https://helpdesk.netsweeper.com/docs/8_2_Docs/8_2_Netsweeper_Docs/Content/Tools/Directory_Sync/Azure_Directory_Sync/Microsoft_Graph_Directory.htm>

Client Filter – ConfigEdit Setting

<https://helpdesk.netsweeper.com/docs/8_2_Docs/8_2_Netsweeper_Docs/Content/Client_Filter/Configedit/ConFigEdit_Settings.htm>

Introduction to onGuard

<https://support.netsweeper.com/hc/en-us/articles/8862783623956-Introduction-to-onGuard>

Known issues

<https://support.netsweeper.com/hc/en-us/categories/4508723311380-Troubleshooting-Netsweeper>
