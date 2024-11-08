# Google Configuration

## ChromeOS

The Chrome extension that is required by the onGuard (Client Filter) is
“kdbgbpcphmnekmkhbcfmbdahceffhddn”

The below JSON should be amended and applied.
``` json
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

```