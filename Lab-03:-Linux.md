### Linux Configuration 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/919d3cad-88a4-4b70-a680-201129e5dfdf)

### Networking DHCP 

* Take a snapshot of your DHCP box 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2ba1da2f-348e-444b-89ba-7c23c05ee5cc)

* Configure the network to your internal LAN segment

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bab45e89-22ae-4a6d-ac5f-c000a4ab6d94)

**Power on your DHCP box** 

* Sign in with username root and the default Champlain pw 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/de33bf78-ec1f-4ccc-81fe-befca6df96f7)

### Set the hostname and IP address on your DHCP box

I followed these instructions to do so: https://sites.google.com/a/champlain.edu/cncs-wiki/home/operating-systems/linux/network-configuration

**DHCP network settings:**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c3356a9a-d2a7-4428-a33f-8b9addb02c39)

* Check for DHCP IP address with "ifconfig" 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/89081369-21e7-47bd-bc0b-4ea90b3ff2db)

* Type in "nmtui" to get to the interface to configure the host/ip 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/add0ecb2-126e-4b50-9bc1-30ada96185f7)

* edit the connection 

* go to ens192 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7dbcfa70-b080-420e-819d-b058f236cdbd)

* change IPV4 config to Manual 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/23a03aa0-1dd0-4500-8942-f71c4a92485e)

* show the IPv4 config

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/343bc792-5afb-48ac-b254-08e4240995a9)

* Configure IPv4

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bc17fbb3-a83c-4619-b950-ce0be74fd600)

* Go to Set system hostname 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/175cfb12-3dcd-405b-9110-6ae8c7bcbd86)

* hostname set to dhcp01-hannelore

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fb14943b-ac75-4453-8c05-8bc507e3a283)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f71373b1-c10e-43a0-a9a8-1e199a12436b)

* restart the network with "systemctl restart network" 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/024e2f92-10be-4203-abad-f7c882b0485f)

* do ifconfig command to check that your Ip address has been configured 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7dd5dbe4-f53b-417a-b382-1f4fef5f7fb3)

### Add a privileged user 

* exit and then resign in 

* useradd hannelore 

* passwd hannelore 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/931b8c3b-6f61-4f13-9885-95b1196c01c5)

* type in password (4Hannelore) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/177545c9-b34c-4b31-a0ea-963b9cf60897)

* Figure out how to add a named user who is a member of the wheel group (Linux’s local admin group on Centos)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7fe06ab1-8ded-4942-b3d2-3f9723def2a6)

### Network Testing 

**Log in as your priviledged user** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b812e1b4-dd95-489d-a917-6a33fc138617)

* Ping google, the firewall and the dns server

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f94042b8-aaa7-4ab5-a55a-f2507f0f6cf7)

### DNS 

**Figure out how to add A and PTR records in the ad01 for your dhcp**

* Go to Server Manager --> DNS --> DNS Manager

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b8580927-a289-4323-a136-2b59f3108c68)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8383ca79-4a45-4264-9226-b186db61622b)

* Successful Creation of dhcp01 forward zone 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/70a3a2b9-071f-42cc-8b1f-bf9f4f589260)

* PTR record (the ptr record is automatically created when the A record is created) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2e5a4ad1-0304-4dab-8636-e16e420e2fd7)

**To test connectivity, ping the dhcp server from the workstation** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e1717316-c4fb-42d5-b403-fb92dfa71075)

### Remote Access from ad01

_Systems Administrators will typically manage linux systems remotely via SSH (Secure Shell).  An application called PuTTY was popular for this purpose and can still be optionally installed.  Fortunately, Windows 10 now ships with an SSH client and we’ll use this._

* Successfully SSH to dhcp01

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/568f74d0-e6dd-470f-a3c5-0b4b03761200)

### getting around and sudo 

*Test these commands!** 

* pwd (print working directory) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d66211d5-2af6-48c7-8cc1-f2f0bd4c834d)

* cd /home (to get to the home directory) 
* ls (to list the home directory contents)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b583b0e3-4024-4dcb-acea-69a8aefec138)

* cd .. to navigate up the directories 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/138f769d-46a2-4a00-9540-0b43e89cc266)

* ls -l (creates long lists of files and directories)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8716acb4-d36a-4b4a-86f0-ef744fc09609)

* man heir (Linux Programmer's Manual) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/38286952-917c-4cb3-b9da-381e7b4c1e85)

* cd ~ (goes to the home directory) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5e12b4c1-be97-4598-a6da-741b01a37e42)

* mkdir (make directory) 

* cd sys255 (go to that directory) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a549839c-f507-4bf3-b000-6521e74885e5)

* yum install -y tree (trying to install tree but don't have privileges)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ef816fd5-f811-4fdd-8ee9-f4281fd69804)

* sudo install -y tree (installing tree with the sudo command gives you root access)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/63dcf992-a1ed-4465-bdab-b4214d341e9c)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6ad34515-a4f9-42af-9df9-14c332377645)

* show the groups the user has been assigned to

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ed041f7b-edb4-489c-a896-46e11ff432b3)

* sudo -i (become the sudo user for an extended amount of time

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f0515281-f59c-4b94-9650-c09ec6137780)

### History 

* provide the first 10 commands in your SSH command history

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/71390d07-82d5-48e2-b9e5-7f7fb7cf7eab)

* do ls -la (or -a) for hidden files

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/91ff9d24-3599-4449-acbe-37f3e9998bf5)

* cat .bash_history (allows you to see your command history) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/69edfc65-dab1-40ed-bba0-5b9d2a0e755b)

What security implementations does the .bash_history file represent? 

When you view the .bash_history file, you are able to view that commands that have been executed for x amount of sessions. If a user from a previous session does not clear their .bash_history file an adversary might be able to view said commands and implement malicious code around what has been executed.

* Pro: allows you to view commands you might have used in previous sessions 
* Con: Adversaries can delete their commands by manually clearing the bash_history

what command is used to clear bash history? 

* rm ~/.bash_history



















































