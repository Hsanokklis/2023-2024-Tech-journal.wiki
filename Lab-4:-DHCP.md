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

* execute command **sudo -i** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f1c5cc80-c822-4719-bd9e-f4160c3a8b53)

* open the dhcp config files in vim with command **vi /etc/dhcp/dhcpd.conf

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1b61712e-9097-4f6c-b09c-16ba3bf8be64)

_once in vim, press "i" to go to insert mode to be able to type_ 

## VIM helpful commands!  

https://www.computerhope.com/unix/uvi.htm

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

* ZZ 

will write the contents of the buffer into the file you editing 

* :q 

This will quit vi 

* i 

will allow you to start typing in vi 











