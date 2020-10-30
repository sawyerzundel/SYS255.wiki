After DHCP02 was removed, I installed DHCP services on FS01. This can be done with the following steps:
1. On Server Manager, add the role DHCP Server to FS01 and the feature DHCP Server Tools to AD02. 
2. Go through the confirmation page, authorizing the DHCP server using the admin credentials. 
3. Open the DHCP management console on AD02. Create a new scope on FS01 and then go through the configuration wizard with the following information:\
Starting IP Address: 10.0.5.150\
Ending IP Address: 10.0.5.175\
Lease Length: 30 Minutes\
Default Gateway: 10.0.5.2\
DNS Server: 10.0.5.6
4. With this configured, go to WKS02 and set it to automatically obtain its address and DNS server in its TCP/IC properties. 
5. On WKS02, type `ipconfig /release` and then `ipconfig renew`