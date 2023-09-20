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

* 




















