![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f6a82356-c9b6-494e-9bf2-7be3110b7715)

### Objectives 

Install and configure Linux DHCP service on dhcp01.hannelore.local

***

### SSH from AD01 --> DHCP01 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/eb675d9c-8af6-4c14-9dd1-e4adcee428f2)

**Disable IE Enhanced Security Configuration**

* Go to Server manager 
* Go to local servers 
* make turn off IE Enhanced Security Config

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/57307b7d-4771-42f7-96b1-d6e64f3c5d7b)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f9f6373a-7279-447a-bd0b-019028f27e33)

_Chrome and Edge are not installed on the ad01 server, so if I wanted to download chrome I would have to get internet explorer set up which is in the program files for the C drive._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ddac5ffc-8ce7-4853-9f93-2b1ac8289e51)

**SSH to dhcp01 from ad01** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/925a087f-a2d7-44f1-b487-ca2ca6640a2a)

### Install DHCP services 

**Use the yum update manager to install DHCP with you elevated user** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c58aa58e-212e-4e0c-a42d-b9ddfcba25e4)

_Succesfully installed the DHCP package_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/87e5a99c-c952-4bb5-8338-9222d6f3be81)

### Configuring DHCP Services 

**execute command **sudo -i** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f1c5cc80-c822-4719-bd9e-f4160c3a8b53)

* open the dhcp config files in vim with command **vi /etc/dhcp/dhcpd.conf

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c1f401b3-244f-4ee0-98bf-fdcf866722d3)

_once in vim, press "i" to go to insert mode to be able to type_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a3a83d6b-9ce1-45f9-9409-914c288e43fb)

## VIM helpful commands!  

https://www.computerhope.com/unix/uvi.htm

https://www.cyberciti.biz/faq/how-do-i-save-changes-in-vim/

* vi filename or vim vim filename 

Goes into the file

* h --> left 
* j --> down 
* k --> up 
* l --> right 

* Esc 

Cancel any command you've started typing

* Return 

complete certain commands and execute them 

* Delete 

interrupts anything that the editor has been doing and brings you back to the default state of the editor

* :w 

will write the contents to save them

* :q 

This will quit vi 

* i 

will allow you to start typing in vi 

*** 

** Copy word for word the command below into Vim** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4e845eb7-0469-4bea-9afc-7e53ed792051)

_The copied commands_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/91b7e6d7-29ad-457a-9606-33ab9caebbda)

* Press esc and then use :w to write the commands

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/10f6c176-166b-4de4-a1ba-02881e1607eb)

* cat the file to make sure it actually saved the configurations

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f1906197-3df8-47f5-95e9-2e8bea8e1fa5)

### Start DHCP Services 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/14c7a201-fed4-4f9f-9919-b545d4070a39)

_Understanding the **systemd** command_ 

https://www.linux.com/training-tutorials/understanding-and-using-systemd/

* systemctl is how you stop, stop and status services 

**Start DHCP** 

* systemctl start dhcpd 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8f9ac141-22bd-47a6-beaa-23f06a59efc0)

**Check the DHCP status**

_the dhcp**D** means it’s a [Daemon](https://en.wikipedia.org/wiki/Daemon_(computing)), which is Linux speak for Service https://en.wikipedia.org/wiki/Daemon_(computing)_

* Use command systemctl status dhcpd

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/62b1293e-4aad-4ef2-9567-1a07303395e8)

### Enabling the service to start at boot 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/af9a2373-d8ed-4f8b-9a68-a00036cb902c)

* command systemctl enable dhcpd

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/eb4d1e98-b031-4e02-ae8d-5820388122e8)

### Configuring the Firewall to allow incoming DHCP requests

_The default configuration on CentOS is to enable the firewall and allow both ICMP and SSH requests in.  The DHCP server will not work until we enable the firewall.  We will be using **firewalld** and the **firewall-cmd** utility to make this happen.  The **“firewall-cmd --list-all”** option shows the default firewall that allows dhcpv6-client (not to be confused with dhcp server) and ssh.  We will add the dhcp service (as opposed to its ports)._

* Command firewall-cmd --list-all

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2b93b7a0-86da-4acd-a56f-0170ed0334dc)

_The --permanent flag is important.  If you fail to add this, the next time you reboot, your changes will be lost.  Make sure you reload the firewall to invoke the change.  List all the rules and make sure your dhcp service has been added._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/432fc1d7-93d6-4070-b374-6ebaf09a8a50)

* firewall-cmd --add-service=dhcp --permanent

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/07d1f9c3-4d48-41b5-95a1-41b8dc0d5455)

* firewall-cmd --reload

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/28e1611c-b713-44b5-96be-029c5d2992e9)

* firewall-cmd --list-all (you should see that there is an additional dhcp in the services section

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f9945827-5a5e-4653-8ba6-71ea0235bc21)

### Windows 10 DHCP Client

**As a privileged user, you will now re-configure networking on WKS01 to use dynamic addressing rather than static addresses**

_You can run any linux command on windows powershell_

* Go to Ethernet0 and to IPv4 settings 
* Select "Obtain an IP address automatically" for both sections

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c9e0ee3b-d280-4619-a9be-47d02e50fbee)

### Deliverable 1: Take a snapshot of the results of ipconfig /all.  Note the DHCP server of 10.0.5.3 should be there, your IP address should be the first IP address in the scope you set earlier.  Your domain name, netmask and gateway should also be set correctly.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f6dc0d2b-45ca-4799-89c4-7dcc8dd2ccf1)


### Deliverable 2.  Log back into dhcp01 and find the DHCP log associated with wks01's request for DHCP information.  Take a snapshot similar to the one below.  The IP address, the workstation name, the layer 2 address should all match between deliverables 1 and 2.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3e22df7b-cf4b-4a2a-91f4-e1afd4186cd2)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4e36cb90-ee39-4a08-ad41-21b52224cff5)

### Wireshark 

**Run a capture session against WKS01's Ethernet0 adapter.**

_As an administrative power user (-adm), release the current DHCP release and then renew it on WKS01.  Your objective: Capture the four DHCP messages between client and server._

*  release your current DHCP release using the following command **ipconfig /release**

* renew your configuration with **ipconfig /renew** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/104a3c3e-ec72-46b2-aeca-bd309cb42efd)

* ipconfig to see all the addresses

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e417702e-2dbc-419a-852b-452fbcd1a75b)

## Deliverable 3.  Provide a screenshot that shows the 4 Key DHCP Messages.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/351ae053-75c1-45f4-b342-2655356957b5)

## Deliverable 4. Figure out how to change the default lease time given to dhcp clients to 1 hour with a max lease time of four hours. Provide a screenshot displaying the new configuration, along with the shot confirming the change.

_The red marks the default lease time_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/526a56b6-474d-4229-a2db-7c2682419501)

_Reconfigured conf file with new lease set_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c077b727-ee62-4789-8775-65523493428b)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/93b24809-79c2-47a3-9419-b56d749b47c3)

_Source used: https://linuxhint.com/dhcp_server_centos8/_ 

_TROUBLESHOOTING: I had to do the command **systemctl restart dhcp** to get the lease times to actually apply. Then I had to go to my workstation and do ipconfig /release and ipconfig /renew to actually get the lease times to show up_ 


## Deliverable 5. Tech Journal Entry - Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.

**The DORA process** 

DHCP is used to get an IP address for the client from the server. DHCP does this with packet exchanges. This process is called the DORA process. 

* DHCP Discover 
* DHCP Offer 
* DHCP Request 
* DHCP ACCEPT 

Here is an example of the DORA process in wireshark 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/959dfe90-1a7d-4da0-80f4-316e248bff44)

**DHCP Renewal Process**

Once the DHCP lease is up the client will need to renew the lease. To do this the client has to send 2 DHCP frame to get the new IP address. 

* DHCP Request 

This will be the same as a normal DHCP request packet but the client IP address will have the clients current IP. The client can just renew its current address so it doesn't need to be assigned another one. 

* DHCP ACK 

This packet is an acknowledgement of the DHCP request

_Source used: https://linuxhint.com/explain-dhcp-using-wireshark/_

**DHCP(BOOTP) Statistics**

This information field gives information of the DHCP packets in your capture. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a5a8257b-926e-4827-b90e-ec4f7bbc24a9)

* ACK --> shows acknowledged requests send to the DHCP server
* Active Lease Query --> Requests on lease for a limited time period and expires after timeout
* Bulk Lease Query --> shows requests on lease for IP addresses that have been provided with an IP address for a certain time period in bulk 
* Decline --> declined requests 
* Discover --> Discover nearby configuration device to send request for IP address 
* Force Renew --> Used when a temp IP is about to expire but the session is still active. 
* Inform --> info about success, failure, timeout time etc. 
* Lease Active --> shows active requests acknowledged by the server 
* Lease Query Done --> shows queries that are completed
* Lease Query Status --> shows status of queries like done, unknown, unassigned etc. 
* Lease Unassigned --> shows unassigned queries
* Lease Unknown --> queries that do not reach the server
* Lease Query -->lists queries that interact with DHCP server
* NAK --> Negative Acknowledgement, shows queries that are not acknowledged
* Offer --> response to the discover query for providing IP addresses
* Release --> the temporary Ips are released once they are no longer needed in a session 
* Request --> used to make a request for a temporary IP address
* TLS --> Transport Layer Security, used in encrypting data sent over the internet. 

_Source used: https://www.geeksforgeeks.org/dhcp-bootp-statistics-in-wireshark/_















































