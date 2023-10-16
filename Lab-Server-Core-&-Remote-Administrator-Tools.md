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
