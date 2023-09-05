## Take snapshot of VMs before start of lab 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7b96b5b1-c211-4dc5-a47b-ed0fbb268a46)

Important Specs: 
MAC address of AD01: 00:50:56:a1:ad:5f
Admin Pw AD01: 4Hannelore
ad01 hostname: ad01-hannelore
DSRM pw: 262Lenne!greg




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





















 




























