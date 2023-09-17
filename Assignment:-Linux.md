_Use configured dhcp01 for all commands and screenshots_ 

### **1: List five common Linux directories and briefly state their purpose** 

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

### **2. Which command would you use to change directories to /etc/sysconfig/network-scripts/? Provide a screenshot of the command and a listing of the contents of that directory.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/12ccb35a-6721-4baa-bda3-07d8594baf6c)

_I first navigated to the root directory, using cd.. and then I used cd to get to the correct directory and ls to list out the contents of network-scripts_ 

### 3. Figure out how to create a directory called "assignment" within your /home/hannelore/sys255 directory.  What command would you use to copy the /etc/hosts file to your new directory?  Provide a screenshot of the tree command executed from your home directory.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2563bdcd-f94f-4b3a-9f77-17895a783787)

_I used the **cd** command to get into my sys255 directory. Then I used the **mkdir** command to make the directory assignment._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3811a67b-10ab-4938-8495-7b1f1171e77b)

_I used the command **cp** (which stands for copy) to copy the hosts file into my assignment directory. I then used the **cd** command to go to my assignment directory and check that the hosts file was successfully copied to the directory._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b957102e-9299-4187-8058-2b287fc06cf7)

_Using the **tree** command you can see there are 2 directories and 1 file within my home directory._

### 4. What are the two major text editors used in Linux? Provide a screenshot of ~/sys255/assignment/hosts in each of these editors. 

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

### 5. Which file contains a list of user accounts in Linux? Use the cat command to provide a screenshot of the contents of this file. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9f7c72e5-c2ea-4f5d-bfbc-fdf814121df4)

_You can see information about local users in the passwd file within the /etc directory._

_Sources used:_

_https://phoenixnap.com/kb/how-to-list-users-linux#:~:text=Linux%20stores%20information%20about%20local,directory%2C%20and%20the%20login%20shell._

### 6. Which file command would you use to create a user account name champlain and set its password. 

_Adding the user_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4424c101-674e-473d-baa6-6da56b3b6f6f)

_user has been successful added_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/72fc6ecf-159d-4db3-b486-dbe4732bc9a3)

_TROUBLESHOOTING: After creating my champlain user I was not able to access it since I am not the owner of the root. I tried using the sudo command but that did not work. I also tried another command I found in a forum but that didn't work either. Then I ended up using **sudo su** and that put me into root and I was able to access the directory._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/95cd64ec-8f47-487e-a1fd-81c5fdec4567)

_updating the password for the champlain directory to "champlain_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5576f7d0-64da-4b42-812c-cdf159257d3c)

_Sources used:_ 

_https://linuxize.com/post/how-to-create-users-in-linux-using-the-useradd-command/_ 
_https://www.cyberciti.biz/faq/linux-set-change-password-how-to/_


### 7: Which command is used to search for words or files as a pipe ("|") after a command (example: command : ______ search).  Provide a screenshot where you search the concatenated (cat) output of the file from #5 for your username.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/80986b15-2800-421d-97cd-6289cacc8ca4)

_I used the **grep** command to serach within the passwd file_


_Sources used:_ 

_https://phoenixnap.com/kb/grep-multiple-strings#:~:text=The%20basic%20grep%20syntax%20when,before%20pipe%20%7C%20for%20regular%20expressions._

_https://stackoverflow.com/questions/16961084/linux-shell-commands-cat-and-grep_


### 8: In your own words, please list out the process for setting a static IP address on CentOS Linux (you did this in the lab and it is documented in the video and the wiki links) Provide a link to your tech journal article.

**Here are the steps for setting up a static IP address on CentOS Linux:**

* Get to the Network manager text user interface by typing in nmtui 
* Edit the connection 
* Change the IPv4 address to manual 
* Set the IPv4 address, gateway, DNS server and search domains 
* Set the hostname of the system (if you so chose to) 
* Exit the program and restart the system 
* Check that configurations were applies with ifconfig command 

 

### 9: What is a shell in Linux?

A shell is a program that takes commands from the keyboard and gives them to the OS to perform. The program called bash acts as the shell on most Linux systems. 

_source used:_ 

_https://linuxcommand.org/lc3_lts0010.php_ 

### 10: What is the difference between su and sudo -i?

**sudo** is to run one command as root, but if you do **sudo -i** then you're asking for a session so you can run more than one command as root

**su** is to (s)witch (u)sers, defaulting to root if you don't specify and it always spawns a session which would let you run more than one command if you want to 


### 11: You know parts of the command and you want to acacomplish something, yet need to know more about the command and what options there are first. Where can you look in Linux to find additional information about a specific command? Provide a screenshot where you find more information about the “tree” command. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0670d2f9-63d9-4906-a282-61a2f2deba61)

_you can find more information about a command using the command manual. You can get to this by typing in **man** followed by the command you want to learn more about. In this case we are looking at the command manual page for the command **tree**._ 

### 12. What command would you use (be specific) to find out who is logged into the computer right now.  Provide a screenshot.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e2bb1349-aa10-4407-908b-261ff52e98c4)

_The who command can be used to see who is logged into the computer!_ 

_source used:_ 

_ https://linuxhandbook.com/linux-logged-in-users/#:~:text=Check%20who%20is%20logged%20in%20with%20who%20command,-Who%20command%20is&text=Just%20type%20who%20and%20it,to%20your%20Linux%20system%20currently.&text=You%20can%20also%20see%20the,of%20the%20logged%20on%20user._ 






































