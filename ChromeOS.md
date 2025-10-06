# Google Configuration

## ChromeOS SSL Certificate

![ChromeOS SSL](https://github.com/adambird79/netsweeper/blob/main/media/media/google_admin/SSL1.jpg)



## ChromeOS Wagent

The ChromeOS Netsweeper wagent is: **"gehcmbonedocjpdjfemeklocmmpedmoj"** [Chrome Wagent Store Page](https://chromewebstore.google.com/detail/netsweeper-workstation-ag/gehcmbonedocjpdjfemeklocmmpedmoj)

The below JSPN should be amended and applied

``` JSON
{
  "NS_WAGENT_ARGS": {
    "Value": "-w wavenetcloud.netsweeper.com -d nsagent-login.netsweeper.com -g {LOGIN_GUID} -L {LOGOUT_GUID} -i -l -v"
  },
  "NS_WAGENT_SOFTWARENAME": {
    "Value": "Netsweeper Workstation Agent"
  }
}
```

## ChromeOS Client Filter

The Chrome extension that is required by the onGuard (Client Filter) is: **“kdbgbpcphmnekmkhbcfmbdahceffhddn”** [Chrome Client Filter Store Page](https://chromewebstore.google.com/detail/netsweeper-client-filter/kdbgbpcphmnekmkhbcfmbdahceffhddn)

The below JSON should be amended and applied.
``` JSON
{
   "policyserver": {
      "Value": "filter.wavenetcloud.netsweeper.com:3431"
   },
   "makeopts": {
      "Value": "-y {BRAND} -f 923649 -g {nsw_group} -d {DFE-Code} -t 987"
   },
   "whitelist": {
      "Value": [
         "stylesheet://, 1",
         "script://, 1",
         "image://, 1",
         "font://, 1",
         "object://, 1",
         "ping://, 1",
         "csp_report://, 1",
         "media://, 1",
         "websocket://, 1",
         "other://, 1",
         "filesystem:, 1"
      ]
   }
}
```