_Use configured dhcp01 for all commands and screenshots_ 

### **List five common Linux directories and briefly state their purpose** 

1. / (the root directory)

All files and directories in Linux are located under the root which is represented by /. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/90c99373-b168-4093-b566-36595c0b1e3c)

_rm -rf / joke: asking your system to forcefully and recursively delete the contents of the root directory_ 
 
1. /bin (binaries) 

Contains the executable files for shell commands such as cd, cp etc. Programs are in binary format within this directory. 

1. /dev (device files) 

This directory contain special files relating to devices. These files are virtual and not physically on the disk. 

1. /etc (configuration files) 

This directory contains core configuration files of the system. These files are using mostly by the admin/services. Examples would be the password file and networking files. 

1. /home (user personal data

This directory contains personal directories of the user. 

_Resources used:_

_https://linuxhandbook.com/linux-directory-structure/_

_http://osr600doc.sco.com/en/FD_files/dirC.dev.html_

### **Which command would you use to change directories to /etc/sysconfig/network-scripts/? Provide a screenshot of the command and a listing of the contents of that directory.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/12ccb35a-6721-4baa-bda3-07d8594baf6c)

_I first navigated to the root directory, using cd.. and then I used cd to get to the correct directory and ls to list out the contents of network-scripts_ 

### Figure out how to create a directory called "assignment" within your /home/hannelore/sys255 directory.  What command would you use to copy the /etc/hosts file to your new directory?  Provide a screenshot of the tree command executed from your home directory.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2563bdcd-f94f-4b3a-9f77-17895a783787)

_I used the **cd** command to get into my sys255 directory. Then I used the **mkdir** command to make the directory assignment._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3811a67b-10ab-4938-8495-7b1f1171e77b)

_I used the command **cp** (which stands for copy) to copy the hosts file into my assignment directory. I then used the **cd** command to go to my assignment directory and check that the hosts file was successfully copied to the directory._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b957102e-9299-4187-8058-2b287fc06cf7)

_Using the **tree** command you can see there are 2 directories and 1 file within my home directory._











