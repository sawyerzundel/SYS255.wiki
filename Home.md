Welcome to the SYS255 wiki!

# Environment Setup
## Firewall Configurations with PfSense Console
First, firewall's network adapter 1 (EM0) should be wired to the WAN, with its network adapter 2 (EM1) to the LAN. Make sure that the MAC addresses listed on VSphere match those displayed in the firewall's console. The name server should be set to the default LAN gateway (10.0.5.2). No IPv6, DHCP, or HTTP GUI should be enabled. By going to 10.0.5.2 on the browser on a workstation, the firewall's GUI can be entered. Here, the following configurations can be set:

Hostname: fw1-sawyerzundel,
Domain: sawyerzundel.local,
Primary DNS: 8.8.8.8,
Disable block private networks from entering via WAN