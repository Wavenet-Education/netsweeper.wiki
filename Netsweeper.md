# Logging on to Netsweeper 

browse to: https://wavenetcloud.netsweeper.com/webadmin/start

![Logon to Netsweeper](https://github.com/adambird79/netsweeper/blob/main/media/media/login.gif)

If you don't have a logon account contact the helpdesk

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

# SSL

The SSL Certifcate should be downloaded from: [SSL Proxy Certificate](https://wavenetcloud.netsweeper.com/webadmin/tools/download_proxy_cert.php)

![SSLCert](https://github.com/adambird79/netsweeper/blob/main/media/media/SSL-cert.jpg)

# onGuard - Portal

When accessing the onGuard portal this is done via the same URL as the Netsweeper webadmin, if the user has access the will see this under "Tools" -> "onGuard"

![onGuard Portal](https://github.com/adambird79/netsweeper/blob/main/media/media/onguard3.jpg)

Once logged in to the portal your screen will see the below dashboard

![onGuard Portal](https://github.com/adambird79/netsweeper/blob/main/media/media/onguard4.jpg)

The List option allows you to see the alerts for the date set at the top right of the page.

![onGuard Portal](https://github.com/adambird79/netsweeper/blob/main/media/media/onguard5.jpg)

If you want to export entries these can only be exported one at a time. The status of the event can also be changed here from "Open" to "Dismissed" or "Escalate" you cannot resolve the event without going into it.

Once in the event you will see the screenshot, any text detected and the event details which will contain information such as the date/time and username

![onGuard Portal](https://github.com/adambird79/netsweeper/blob/main/media/media/onguard6.jpg)

# onGuard - nMonitor

onGuard works on layer 7 of the OSI, so is application level filtering, keep this in mind when fault finding. 

## Settings

The Settings page shows all the settings imported via the MST file, and can also be used to build and export the settings, the top section sets the:
Network Settings:
* Policy Server - filter.wavenetcloud.netsweeper.com:3431
* Company/Brand
Filtering Flags
* Fail Closed - ticked
* Enable HTTPS Filtering - ticked
* AV/VPN Compatability Mode - ticked
Other options are usually unticked

Under the Domain/User/Group Settings these can be changed as per the requirements of the deployment, making any changes here will change the "Flags" value above. 

the "Command Preview" builds part of the configuration used in the MST file. 

"Export Registry" exports the registry keys for the configuration, applying via the registry will take override any settings made via the Netsweeper portal.

"Export PLIST" exports the OSX configuration

"Save" any changes need to be saved. If you have used the registry method for configuration these settings will be lost as the registry settings will re-apply.

![onGuard Settings](https://github.com/adambird79/netsweeper/blob/main/media/media/onguard1.jpg)

## Filtering Exceptions

## Request Logs

The "Request Logs" can be used to diagnose application / web requests that aren't working as expected. 

![onGuard request logs](https://github.com/adambird79/netsweeper/raw/main/media/media/onguard2.jpg)

## Diagnostics

The Diagnostics tab is sometimes needed by Netsweeper support this will run some tests that the support team require

``` txt


Running diagnostics...

PROFILES:
	----
	User: System
	System: Yes
	Info: masterAccount=-,clientName=-,dugClientName=-
	----
	User: user
	System: No
	Info: masterAccount=user@workgroup,clientName=user@workgroup,dugClientName=user@workgroup
	----
	User: System/Services - Last Active Desktop User
	System: No
	Info: masterAccount=user@workgroup,clientName=user@workgroup,dugClientName=user@workgroup

USER:
	ERROR: UPN User Name Fail Error Code: -1
	ERROR UPN Domain Failed: -1
	SAM Account User: user
	SAM Account Domain: workgroup
	Filtered User Name: user@workgroup
	Filtered Domain Name: workgroup
	Filtered Group Type: Fixed
	Filtered Group Name: wavenet-test@workgroup
	Group Name Cache: wavenet-test

CONFIGURATION:
	policy server address: filter.wavenetcloud.netsweeper.com:3431
	policy server port: 3431
	brand: wavenet

SETTINGS:
	Flags: 923649
	Fail Close
	Appending domain to user name enabled

NETWORK TEST:
	Network works perfectly

POLICY SERVER TEST:
	Policy requests sent
	Policy responses ready
	Policy server test request response: OK
	Policy server config request response: OK

WEBADMIN:
	URL: https://dp1wavenetcloud.netsweeper.com/webadmin/ruslogin/?brand=wavenet

VERSION
	client filter version: 12.60.55.55

CERT:
-----BEGIN CERTIFICATE-----
MIIFajCCA1KgAwIBAgIBATANBgkqhkiG9w0BAQsFADAwMQswCQYDVQQGEwJDQTEh
MB8GA1UEAwwYcHJveHkud3d3Lm5ldHN3ZWVwZXIuY29tMB4XDTI0MTExMzE0MDg1
MVoXDTQ0MTEwODE0MDg1MVowMDELMAkGA1UEBhMCQ0ExITAfBgNVBAMMGHByb3h5
Lnd3dy5uZXRzd2VlcGVyLmNvbTCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCCAgoC
ggIBANWLTd8w2arWDFlxAFQrDOwYPK6/de3Va84k0dXfWuwZmSLMr0vvxPtBra2+
MPZ/FO3LMeSalfcMupkMV3WZByHR4H7rw7k89qcYm7wBOyo0EcfaCG6Z8pOkYpw5
Vegz5ux0Z95KN+6drb9TU5Z3QMfoEhI9uJa0nSs+De2O31ArGh929Xt8MtS3b+iu
ryCmTYuuNEKPwkbWw5jI88eQGD5b6087WbzviJry9ievFAj0zqy9pSH9L/2swRS4
QmHXxB49C0wMj+tIXSKRaD7EQd3uegdWIhUk12Im5jGI313mlZjnxyb8mxDAgX8l
wph76RUEIQQbumZC5Yz2qcJXx7z0QrD5dlPf6+LcKFhmRe+K0qM5FypnPAeLpyVx
hMC7n98iaoyKSza6r2LNHxf7gC1YMxjKb+Vk0ReQumQuUFDrK4usv9mXPw1kyPra
MkE6Dfgd78og13dJHYjaq3lmDdl9Gs98/CEfTfoJOHNsp3e3hHTBDEIDutHjA/3i
HACGFkPhGHorpqHACGrwppd2JszLgOvg9t7+NQLGTqFolxqwQceLpL0XQeNO6tdF
rbFNkN1jNcAS9hJ/mTykGe5kziefBVnWA5/VZMEABOWJVzy3KvbDbO6kv9Xhg5iU
c7j+Mx7kSwfYPUTv0jsyt2BIFBnYKud+Ou3kFS6V/F9v08mfAgMBAAGjgY4wgYsw
DwYDVR0TAQH/BAUwAwEB/zAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFKpYH9Nn
xJR3ufeQA+9YdPhAFHAUMBEGCWCGSAGG+EIBAQQEAwICBDA2BglghkgBhvhCAQ0E
KRYnTmV0c3dlZXBlciBDbGllbnQgRmlsdGVyIFJvb3QgQXV0aG9yaXR5MA0GCSqG
SIb3DQEBCwUAA4ICAQBSoRqJv8c0S/gEZxZn6DwjX+Ibx5pCfXNdnr37OKDNpIoW
03VqgD3mfuOLrmQa508UNYUQr6G+LByFVEvrZdrjTgx9vN4ZmKFYRji5GjlIeudw
/e9ilXnp9qWEh4SQ262f+ed0UbwP3WqSsDg55MzOSWe44sA6Y6MsuP7en7f3iMIq
KC+3ro7Zftwy9bW7Us1G/+yUXSP583Da9lCYC/ursjTDN3AUoJI72aLLFBW85FCT
+xkiVqyPblLcgwJJWMgGa4FS4cM0ZiAwvr+e2xwPaAAyuZQilN2p+J5jwubr7HyD
IFa/vUpcHDaw+VdliY3ojFo2YnoJ6GfC7IdicvVJD7ikhRJLrcI5MZGvYPJy6PT8
zViBBicm9fxu5nUj3ppH/GTTQ3yghbNucQ0C41gnvy6m0uhDmJ8JiJH4MThiJU3S
95U3u5qpPD3Trb1/WHLg2pbWmMKPf3A/ueZIccGHeAFKW5xBQP9aiiWOgYgXtZZF
qvk4LHyuxPPb47rgfxa1WcefNYqeM2cNttVJvs0HkO0zA3YmrFHLrfctnYhb7kCW
nEoar8njdUSIDcwLtuOWNE70GxnZJhk1U8dLiU+Rins2iJNruDBB58EfImRzdPcB
R+Cslv8MurkoE3wwvMn4vu2TX9UbnxGfR9VBLF3WLafs7CBVbATmMYK/bTx6Sw==
-----END CERTIFICATE-----

```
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
