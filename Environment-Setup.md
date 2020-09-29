## Firewall Configurations with PfSense Console
First, firewall's network adapter 1 (EM0) should be wired to the WAN, with its network adapter 2 (EM1) to the LAN. Make sure that the MAC addresses listed on VSphere match those displayed in the firewall's console. The name server should be set to the default LAN gateway (10.0.5.2). No IPv6, DHCP, or HTTP GUI should be enabled. By going to 10.0.5.2 on the browser on a workstation, the firewall's GUI can be entered. Here, the following configurations can be set:

Hostname: fw1-sawyerzundel, Domain: sawyer.local, Primary DNS: 8.8.8.8, Disable block private networks from entering via WAN


## Active Directory Setup
Through Server Manager on ad01, set the IP address to 10.0.5.5/24, the gateway to 10.0.5.2, and the DNS to 10.0.5.2, enabling the discoverable option when prompted. The computer name should be set to ad01-sawyer. On the Add Roles and Features wizard, enable Active Directory Domain Services. To promote it, create a new forest under Deployment Configuration, named sawyer.local. Then, from the DNS manager, register a new host named fw01-sawyer, with the FQDN fw01-sawyer.sawyer.local. and the IP address 10.0.5.2. The PTR record should be updated. Next, create a reverse lookup zone for the network ID 10.0.5. On fw01's properties box, uncheck update PTR, apply changes, re-check the box, and re-apply the changes. Through "Active Directories Users and Computers", create two new users: sawyer.zundel-adm (who will be added to the Domain Admins group) and the normal user sawyer.zundel. 

Finally, to join wks01 to the domain, its DNS must be set to 10.0.5.5. It can be joined to the domain under Control Panel > System and Security > System > System Properties > Computer Name/Domain Changes. Use the domain admin username and password. After restarting it, wks01 should be joined to the domain. 


## Linux Configuration
On dhcp01 (a CentOS 7 system), edit the file /etc/sysconfig/network-scripts/ifcfg-ens192 to include the following information in addition to what's already there:\ 
BOOTPROTO=none\
IPADDR=10.0.5.3\
PREFIX=24\
GATEWAY=10.0.5.2\
DNS1=10.0.5.5\
DOMAIN=sawyer.local\
Next, reset the network with `systemctl restart network` and then use the command `hostnamectl set-hostname dhcp01-sawyer` to set the hostname. To add a new user to the system, use the commands `useradd sawyer-loc` and `passwd sawyer-loc`. Then, use `usermod -aG wheel sawyer-loc` to turn this into a privileged user. An A and PTR record can be made by registering a new host in the DNS manager named dhcp01-sawyer and with the IP address 10.0.5.3. At this point, dhcp01-sawyer should be able to ping the other systems on the domain using their hostnames. 


## DHCP Configuration
On ad01, disable Internet Explorer Enhanced Security Configuration and use PuTTY to connect to dhcp01. From here, install DHCP with the command `sudo yum install dhcp` Then, edit the config file at /etc/dhcp/dhcp.conf to include the following:\

default-lease-time 3600p\
max-lease-time 14400;\
subnet 10.0.5.0 netmask 255.255.255.0 {\
     option routers 10.0.5.2;\
     option subnet-mask 255.255.255.0;\
     option domain-name "sawyer.local";\
     option domain-name-servers 10.0.5.5;\
     range 10.0.5.100 10.0.5.150;\

Then, use the command `systemctl start dhcpd` to start the dhcp service, and `systemctl enable dhcpd` to enable it on boot. To allow incoming DHCP requests through the firewall, use `firewall-cmd --add-service=dhcp --permanent` and `firewall-cmd --reload`\

After this, on wks01, change the TCP/IPv4 properties to obtain an IP address and DNS server automatically.

## Blocking SSH access from root
To further secure the system, SSH access to the root account can be blocked by editing the file /etc/ssh/sshd_config. Find the line saying `PermitRootLogin`, and make sure that it says `PermitRootLogin no`, with no # before it (which would make it a comment). Afterwards, since this is a CentOS system, the SSH service must be restarted with the command `systemctl restart sshd`. 