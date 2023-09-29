## Systems 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f362c97d-ae2c-4667-be89-2501de04b7a3)

### fw01

pfsense, router, firewall , upstream DNS for `ad01` and any non-AD machines in LAN 

> IP Address: 10.0.5.2

### ad01

Windows Server 2019, Active Domain(AD) controller and DNS server for it's machines

> * IP Address: 10.0.5.5
> * 
> * 

### dhcp01 

CentOS, dhcp server

> IP Address: 10.0.5.3

### wks01 

Windows, workstation on `ad01` AD domain

> * LAN IP Address: 10.0.5.100/24
> * WAN IP Address: 10.0.17.115/24
> *
> * 

## Reconstruction Plan 

pfSense is first, follow lab 1.
ad01 is next, follow lab 2, and join wks01 to domain.
Set up dhcp01 user as per lab 3, don't bother with account creation/shell demos if not required.
Follow lab 4 to enable DHCP server on dhcp01, and set workstation to be a DHCP client.
Secure SSHD on dhcp01.
Follow lab 5 for security policies (if required?).


1. Configure Firewall on fw01
1. Configure the network on wks01
1. Make configuration changes to the ado1 system desktop through Server 2019
1. Add the forward and reverse lookup zones for ad01 and fw01
1. Create a named users on ad01, and add one of them to the admin group
1. Join wks01 to yourname.local
1. Configure the networking on dhcp01
1. Access dhcp01 remotely through PuTTY on ad01
1. Configure DHCP services
1. Configure the firewall to allow incoming DHCP requests
1. Ensure wks01 can connect to the DHCP server
1. Create an Organizational Unit, and additional OU's/users/groups in that
1. Create a Group, User, or Computer policy






