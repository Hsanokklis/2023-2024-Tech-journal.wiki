## Take snapshot of VMs before start of lab 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7b96b5b1-c211-4dc5-a47b-ed0fbb268a46)

Important Specs: 

MAC address of AD01: 00:50:56:a1:ad:5f

Admin Pw AD01: 4Hannelore

ad01 hostname: ad01-hannelore

DSRM pw: redacted (you know the pw)

Domain Admin pw: redacted (you know the pw)

Domain User pw: redacted (you know the pw) 




## Server 2019

**Find and edit the virtual machine properties for ad01 by adjusting the network adapter to you LAN**

* Go to VM Hardware --> edit 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ddafad0b-951e-4437-9ba0-7384bade8737)

* LAN is connected 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fc32284c-dfe9-448e-88c3-5ec1044edd31)
 
**Server 2019 has already been installed for you.  Start the VM and configure it as shown in the following steps!** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ae3bad1d-0190-42ad-b215-a38d022e8235)

> ### **Use default settings with the following exceptions**

> Product Key

> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/426e8b93-4510-4474-958e-8e3f02828bb5)

## Host and Network Configuration

**Find and start Server Manager from the start menu** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cca7c212-68dd-459b-9851-bbf12a99f660)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1c16f541-7bc8-4dd7-a41f-a7fc4fd78508)

* Go to the local Server 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6618dd6f-3af1-40df-ab88-007e095e154f)

_The Local Server Manager is probably the easiest way to begin the configuration changes_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/012a2405-3331-47da-a90c-4103f3ece178)


_Another way to change Ethernet adapter options for IPv4 properties is via the network icon on the bottom-right in the task bar._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9aa7151b-91bc-4ca7-b947-8169aefffe79)

**Do these steps in the Network Settings**

* Go to Network and Internet Settings 
* Change adapter options 
* Go to Ethernet0 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e69b87dd-5262-4b14-8cd6-16a62a6fd92b)

* Go to properties
* Go to IPv4 Settings 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d76d4771-cc3d-4ed7-8642-8ce92d00eaf2)

* Configure IPv4  

> IP Address:  10.0.5.5

> Netmask: 255.255.255.0

> Gateway 10.0.5.2 (Make sure fw01 is running).

> DNS 10.0.5.2

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cc23a862-0f84-44a9-a272-721aa07401c2)

**Turn on Networking Discovery option** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1ead1398-6dd1-4be7-b57f-95702f610835)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b6c8013a-c252-4317-a9e6-f4cec6f606c3)

_Server Manager after connecting to the internet_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/30155ced-c659-4a7c-b30f-8d4bf0fafdea)

### **Rename the PC** 

_I name it ad01-Hannelore_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a8168c75-0bae-4fc2-9c16-0e00fcf7942e)

## Check Networking

**Using a command or powershell prompt, double check that your hostname has been set and that you have external connectivity as shown below** 

* Check that host name has been changed with command "whoami" 
* Check network connectivity by pinging "google.com"

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/46765d1d-0dd7-4e88-9f55-240959722b80)

## Installing the ADDS Role

**Open Server Manager.  From the Manage menu, Select Add Roles and Features**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/769be8d9-aad0-40d6-a516-d713b69ad8da)

* In the Add Roles and Features Wizard and under "Server Roles" click "Active Directory Domain Services"

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cd345f11-c86a-41a5-9487-5479be98e3d8)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/120ae336-c916-4661-9ace-c9ca2126ee5b)

_Info about Active Directory_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f36d72b9-bdbf-4b2d-9413-b684a375db94)

* Choose the restart destination server option, and select yes on the confirmation dialog

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/531ef9c6-01cd-4497-bc90-727b5e613617) 

* Click install and wait for installation 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/99ed75a4-b6be-4e4b-a406-f01c125eacc7)

## Promotion 

**After installation, we need to configure our server(ad01) to be the primary domain controller for our domain (hannelore.local).  Select the link to Promote this server to a domain controller.  Make absolutely sure you have set the hostname before moving forward with promoting this system.**

* Successful Configuration and option to promote the server to domain controller

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3914e88b-632b-43b1-8407-6223066b98f0)

**We are going to create a new forest.  Name this forest yourname.local, where yourname is your first name.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7aec8873-4b99-4e24-aa06-f4871fcfff8f)

* Enter a DSRM password 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0700de2e-f181-43be-bb52-8367f5f0a9c3)

## DNS Error

_Because we gave our environment a .local top level domain(TLD), an error is indicated during installation.  Valid top level domains are domains like .com, .gov, .edu, .net.  Because this is an internal domain, we will leave it as is.  The naming of local domains is the subject of many debates among systems administrators._

_This is the DNS error that comes up_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fd273834-929a-4495-9d29-9e71b6863f02)

* The NetBIOS name is HANNELORE

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c9c6740a-b15a-4eaa-91e5-e7dd1c2abe35)

* make sure prerequisite check pass successfully and then install

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8f84fabc-3e47-453c-bbef-2164a642e699)

* Successful Restart for Admin account

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/21e2daa7-5d95-4d25-85e0-05602da11010)

## DNS

_After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat.  Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c0a4827b-4d19-4483-878c-ef90447fb976)

## Adding a DNS Record

_The following commands run from ad01 show that we cannot access fw01 by name and only by IP address.  We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) can resolve the domain name fw01.yourname.local to 10.0.5.2._

* type in the hostname command 
* ping the firewall 10.0.5.2 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4252bc7c-b58e-4849-980e-8d4e444b87a8)

## DNS Manager 

**Find and open DNS Manager from the Server Manager/DNS/AD01 context menu**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9144d83b-06fe-452c-ad67-c0052a03d1ca)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6b85dcee-3c12-4e07-b4cd-36cfbe28655d)

* Find and expand the forward lookup zone for your new domain (hannelore.local)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f9c9a8a8-69c2-4969-92af-c0db9779b079)

* Select New host A

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/55e70c0a-d262-46ed-999b-f1be3aaaae11)

* Add an entry for fw01
* check "create associated pointer (PTR) record" 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f18818c3-e673-4e7e-a19d-951898661897)

_When your host is added, the capability to resolve a host by its hostname is enabled.  The reverse is not true.  We cannot get a hostname by IP address until we create a reverse lookup zone_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b3a6c3e1-2d22-4858-9407-f4e81e41e086)

## Reverse DNS
 
_Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  Use the defaults, and add a Network ID for 10.0.5._

* Make a New zone in Reverse lookup zones

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/516df69a-8433-49cc-af8b-9411fcae117d)

* Network ID 10.0.5.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0f59f31e-b23f-484f-9d5c-3546a764c9ef)

* Completed the creation of a zone for Reverse Lookup Zones 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d5ebfc8c-3a84-40d0-9e26-3c797821e0ad)

* Go to the Forward Lookup Zone for ad01-hannelore

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0b10cb1c-3e1d-46c2-a735-6f0f9c353c67)

* Go into the hannelore.local folder

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e4945655-6aa1-4e2d-9d93-31b3d7d8ff78)

* Go to properties for the firewall 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d4e08ad0-8163-4ad4-9b15-33a677f373f7)

* Make sure "Updated associated Pointer (PTR) record is checked

_You need to go in, unclick it, then click it again, and then press apply. then press okay. (a process for some reason?)_  

_This means that the forward A record will have an associated Reverse a record created along with it since now we have a reverse lookup zone made._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/07c20c54-753d-45f0-8b09-0640f6c2ad6b)

**The Reverse Lookup zones for fw01 and ad01 should now be visible Reverse Lookup Zones**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f3caaf39-c543-4f96-b9ee-35af55940397)

## Create Named Domain Users on ad01

_It is very easy to become confused between local accounts on either WKS1 and AD01 and domain accounts that are available on every system in the domain.  We are going to create a named domain administrator account as well as a named non-privileged user account._ 

* Go to AD DS 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8546e6aa-329c-418e-809c-b9153d58c378)

* Right click and go to Active Directory Users and Computers

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a2be48ff-2ff5-4148-a013-88c225feca71)

* go to the domains user folder

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/63e3d077-952a-4ec0-9e8b-c9baa051f011)

* Create a new user

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2b53e4bd-98af-4fe4-820d-1d7441b233dc)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e265f768-19ef-4c39-a2d0-a8f3a7ff94bd)

_This user (first.lastname-adm) will be a Domain Administrator and will have a distinct suffix (ADM) to show this._

* Click next, and make a password. UNCHECK "user must change password at next logon"

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3bc3251d-30ab-4bb2-97d1-c47e908ce783)

* Confirm credentials are correct 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d1d6d181-83ed-438e-abc9-a3729f49bfa2)

* Go into Users, right click on the new Domain Admin and press add to group 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0eb376a4-6dce-4d85-aeed-ca8a879a7102)

* Add to the Domain Admins group

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/94624f8b-8d86-4398-927a-851e9c761e6f)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/726c2d1f-5286-4837-959c-5070808a2719)

**Create another account that is non-privileged** 

_Repeat the same steps but without adding it to the domain admin group_ 

_notice that the name does not have -adm at the end of it_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2d131658-bfdd-48fa-bcbb-8efe6cfd4967)

* Confirm credentials are correct
 
_I couldn't use my full name again so I used Han San for my full name_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4ec9fe74-ce22-4f19-9327-bd8a538c36c7)

**You should now see your Domain admin account and Normal User account** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/378d4ce9-15cf-4bf7-b36a-1a934d08bf8c)

## Preparing wks01 to join yourname.local

* Set wks01's DNS to 10.0.5.5 (ad01's address)

_ since our DNS has those 2 new A and PTR records created earlier_ 

* Go to Control Panel, Ethernet0, IPv4 config and set DNS 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6e6fa494-d775-470a-b4b1-1a3ea8ed941c)

**Now we can attempt to ping a hostname. You should now be able to do a reverse lookup to fw01's RTR record using nslookup.** 

_You cannot ping by the unqualified "fw01" hostname because we are not a domain joined system yet nor do we have a DNS suffix configured for yourname.local on wks01._

* Command hostname 

* Command whoami 

* command ping fw01-hannelore

* command nslookup 10.0.5.2 (firewall)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c106d873-0f5d-41b9-8e66-bfe76408a3c8)

* command nslookup fw01-hannelore.hannelore.local 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1e1e465f-aafa-4d82-91e9-d63a896ca481)

* command ping fw01-hannelore.hannelore.local

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c0c04623-b1ab-481c-bb67-5d0ae7b870c6)

* ping the domain - ping hannelore.local 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c0f60c6a-f176-47f7-a8d4-a4fa058aa8c5)

## Joining WKS01 to your new domain

**Make sure the PC is renamed, mine is wks01-HanneloreSanokklis** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3f8d06f4-01a6-4e7e-923d-8ffda2a6d56c)

* Go to control panel --> System and Security ---> System --> System Properties ---> Change

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4cf22aae-1436-459a-87b8-a53faae4aa52)

* make the computer a member of the hannelore Domain 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/53b6fbd5-6053-4eb7-890e-62daf4f1b84d)

**If everything went well then you should be prompted for your domain admin credentials** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/10eb8bd4-3ace-4be4-a1e1-f00ef35d32f5)

### HUZZAH! You are in the Hannelore Domain  

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3066b673-e70f-4970-bb50-d55c7ecba4b9)

## Deliverables! 

### Deliverable 1: Show that WK01 has successfully been added to the AD on the AD01 server. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/26de91cd-6db0-4dc0-ad44-48fda772ad16)

### Deliverable 2: On AD01, select the two new users you have added and provide a screenshot.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fa3d881c-4879-4f7f-be68-0dfa049cae9a)

### Deliverable 3: From powershell or a command prompt on WKS01, provide the results of the following commands in one screenshot:

* nslookup 10.0.5.2 (this will perform a reverse dns query)

* nslookup fw01-yourname (this will query by host name)

* nslookup yourname.local (this will find the domain's DNS server)

* whoami (this will show that you are logged in as DOMAIN/User

* Hostname (this will show the name of your workstation)

_Firstly make sure you log onto your Wk01 using your non-admin domain credentials which are hannelore.sanokklis@hannelore.local_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f16865d7-a8cb-40d2-972d-7ce41948b1a2)

* Here are all the commands

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/86a9b08e-d226-4449-88ac-36539bcc4937)
 











































































 




























