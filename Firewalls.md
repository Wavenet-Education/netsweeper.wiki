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

# FortiGate

The below is for specifically for FortiGate firewalls but the theory can
be applied to other brands, Meraki firewalls have been shown to not work

## GRE Tunnel Configuration

This is done via the CLI and cannot be completed via the GUI, the
details below are a guide and the highlighted items are the items that
change from site to site.

''' bash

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

''' 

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


