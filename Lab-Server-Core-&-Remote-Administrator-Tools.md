### Objectives

* Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc).  

* Connect to the new server FS01 from AD02 using RSAT and add File Services.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9fd1362c-bc03-4e75-867a-5b7bcc98252c)


### FS01 Requirements

* hostname = FS01-hannelore
* Domain = hannelore.local ([FQDN](https://en.wikipedia.org/wiki/Fully_qualified_domain_name) = fs01-firstname.yourdomain.local)
* IP = 10.0.5.8
* Gateway & DNS IP’s
* Join the server to your AD domain, after new OS is configured as previous OS’s
* Connect to new server from ad02 using RSAT and add the File Services Role
* Create a security group

***

**Login Prompt** 

_You will be prompted to setup a username and password. This is the **Local Administrator** for this server (and not the AD Domain Admin, since it is not joined to your AD Domain yet). Note: be sure to document the userid and password you create._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/64dd8593-c8a4-4f4e-ad1c-eae332866e40)

_password is 4Hannelore for administrator_

**Go into server configuration with `sconfig`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f9da47f3-7788-492e-a351-edfeedcf4c4e)

_we want to change the computer name to fs01-hannelore_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/76366cc9-c1a5-4803-b47c-f01255e1f716)

_here is the changed name, the machine had to restart to apply the name change_

**Change the network settings** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c702dd18-634e-4976-bee0-bc2a52ee9af1)

* Select option 1 for the network adapter 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/19ebade4-5636-4164-a658-47eddef0ac7e)

**Change the DNS server to `10.0.5.6`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/950f70fc-55df-43a5-ae17-4cfbe89b8c77)

**Change the Static Ip, Default Gateway and Subnet mask**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/63afd50f-b42c-4d38-96cd-a01a2a175967)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ada0dd74-0561-46cb-adcc-f4d297e1e62a)

_This is the successfully changed network settings_ 

 ## reboot the server and then join your Active Directory Domain 

> reboot with option `13` in the sconfig menu 

_using sconfig's Domain/Workgroup option_











