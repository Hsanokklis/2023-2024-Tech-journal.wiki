## Take snapshot of VMs before start of lab 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7b96b5b1-c211-4dc5-a47b-ed0fbb268a46)

Important Specs: 
MAC address of AD01: 00:50:56:a1:ad:5f
Admin Pw AD01: 4Hannelore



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



















