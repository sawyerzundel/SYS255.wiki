## Firewall Configurations with PfSense Console
First, firewall's network adapter 1 (EM0) should be wired to the WAN, with its network adapter 2 (EM1) to the LAN. Make sure that the MAC addresses listed on VSphere match those displayed in the firewall's console. The name server should be set to the default LAN gateway (10.0.5.2). No IPv6, DHCP, or HTTP GUI should be enabled. By going to 10.0.5.2 on the browser on a workstation, the firewall's GUI can be entered. Here, the following configurations can be set:

Hostname: fw1-sawyerzundel, Domain: sawyerzundel.local, Primary DNS: 8.8.8.8, Disable block private networks from entering via WAN


## Active Directory Setup
Through Server Manager on ad01, set the IP address to 10.0.5.5/24, the gateway to 10.0.5.2, and the DNS to 10.0.5.2, enabling the discoverable option when prompted. The computer name should be set to ad01-sawyer. On the Add Roles and Features wizard, enable Active Directory Domain Services. To promote it, create a new forest under Deployment Configuration, named sawyer.local. Then, from the DNS manager, register a new host named fw01-sawyer, with the FQDN fw01-sawyer.sawyer.local. and the IP address 10.0.5.2. The PTR record should be updated. Next, create a reverse lookup zone for the network ID 10.0.5. On fw01's properties box, uncheck update PTR, apply changes, re-check the box, and re-apply the changes. Through "Active Directories Users and Computers", create two new users: sawyer.zundel-adm (who will be added to the Domain Admins group) and the normal user sawyer.zundel. 

Finally, to join wks01 to the domain, its DNS must be set to 10.0.5.5. It can be joined to the domain under Control Panel > System and Security > System > System Properties > Computer Name/Domain Changes. Use the domain admin username and password. After restarting it, wks01 should be joined to the domain. 

