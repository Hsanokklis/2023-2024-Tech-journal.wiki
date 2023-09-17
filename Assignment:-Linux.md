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

### What are the two major text editors used in Linux? Provide a screenshot of ~/sys255/assignment/hosts in each of these editors. 

* The 2 major text editors in Linux are Command-line text editors and GUI text editors.

The 2 most command command line editors are Vim and Nano 

**Examples of Command-Line text editors are:**

* Vi 
* nano 
* pico 

**Examples of GUI text editors are:**

* gedit (for Gnome) 
* Kwrite 


**This is Vim:** 

_using the vi or vim command will open the hosts file in the vim CLI editor_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/005cc8b2-a93a-4fbb-9c1c-1b3752f3022b)

_Within the VIM editor_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/12f04758-5c99-43b3-afef-977b06c06b30)

_TROUBLESHOOTING: the file was not showing anything within it when I ran the vi sys255/assignment/hosts command. This was because I was in the /home directory and not the /home/hannelore directory. The /hannelore directory contains all the files of the user ie me. The /home directory is one step above that so it didn't show the files because I was missing the /hannelore directory. If I was in the /home directory and then did /hannelore/sys255/assignment/hosts command it would have worked._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0dae2adf-648c-4b20-86c9-da02d28b806e)

**Helpful hints:**
 
* ~ refers to the user directory, so instead of the /home directory it refers to /home/hannelore.  

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6f3bc0d2-2beb-49a2-b1e4-890e09ae3081)

* to escape from the VIM text editor, type in :q 

**Nano Text Editor** 

Install nano using:  

* sudo yum install nano

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d40a06e2-a7e6-4fda-a38b-52dbcdd0f173)

_It happened to be already installed_ 

_The hosts file displayed in nano!_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fc540f36-4297-4fad-8af8-5c7cee4ca3f4)

**Helpful Hint**

* To exit nano press ctrl X 



































