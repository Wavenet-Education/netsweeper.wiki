# Netsweeper DNS service

Netsweeper now offers a DNS service, this service would work best on BYOD networks that you do not want to pass over the GRE tunnel, or networks where a VPN to Netsweeper is not possible.

## DNS Servers

DNS1: 185.222.115.104

DNS2: 185.222.115.105

DNS3: 185.222.115.98

The above servers should be pushed out via DHCP.

## Netsweeper Client Setup

The client setup is the same as setting up a standard client but the IP should not contain the context e.g. 1.2.3.4 and not 1.2.3.4@dfe-code

### DNS Notes

The DNS service over the VPN or with the onGuard client installed **WILL** double filter so the DNS should be set either the same as the admin/staff policies or less strict.