The Steps to complete a Netsweeper installation are as follows (Steps 8
onwards can be completed by Wavenet site engineer):

1.  Check current firewall for compatibility (if not replacing) if not pass back to sales

2.  Check MDM is in place – if not pass back to sales

    1.  No MDM = no nMonitor for IOS / Chromebooks / Android

3.  Check for any complexity (Radius, BYOD, etc.)

    1.  This will add time to the project, will vary depending on what
        is needed

4.  Complete order form – specify on form type of VPN required (GRE /
    IPSEC)

    1.  FortiGate – GRE is preferred - [FortiGate Setup](https://github.com/Wavenet-Education/netsweeper/wiki/Firewalls#fortigate)

5.  Send to the Netsweeper account manager

6.  Complete network documentation / send onto customer to complete

7.  Wavenet can prep – day2

    1.  WAGent and nMonitor MSI / MST files - [Agent Config](https://github.com/Wavenet-Education/netsweeper/wiki/Windows#create-netsweeper-windows-agents)

    2.  Webadmin configuration

        1.  [Groups](https://github.com/Wavenet-Education/netsweeper/wiki/Netsweeper#groups)

        2.  [Policies](https://github.com/Wavenet-Education/netsweeper/wiki/Netsweeper#policies-1)

        3.  [Client Networks](https://github.com/Wavenet-Education/netsweeper/wiki/Netsweeper#clients)

        4.  [Agent configurations](https://github.com/Wavenet-Education/netsweeper/wiki/Netsweeper#agent)

8.  Windows / MDM deployments

    1.  SSL pushed (All devices) [Windows](https://github.com/Wavenet-Education/netsweeper/wiki/Windows#deploying-ssl-certificate), IOS and Android will depend on the MDM used

    2.  [Windows WAGent pushed](https://github.com/Wavenet-Education/netsweeper/wiki/Windows#deploying-wagent)

    3.  [Active Directory Groups](https://github.com/Wavenet-Education/netsweeper/wiki/Windows#create-filtering-groups)

    4.  Export of current filter lists

    5.  Import of current filter lists

9.  Build VPN configuration on Firewall when Netsweeper send this over

    1.  This is the only part we rely on Netsweeper for [FortiGate](https://github.com/Wavenet-Education/netsweeper/wiki/Firewalls#fortigate)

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