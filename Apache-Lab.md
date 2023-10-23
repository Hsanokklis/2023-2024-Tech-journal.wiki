### Objectives: 

* Setup `web01` 
* Install httpd 
* Configure httpd 
* Join `web01` to AD domain 

### `web01` 

* IP: `10.0.5.4`
* Hostname: `web01-hannelore`
* Named sudo user 


*** 

> ### Pre-Lab Stuff 
> 
> # MAKE SURE ITS CONNECTED TO LAN
> 
> **Make sure DHCP is active and running**
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e4325e6-064b-4228-afae-7c43c2f91583)
> 
> 


### SSH Security 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c889c9c7-dc0a-44cd-ac2e-865a18468016)


**Disable remote root ssh access within the PermitRootLogin no flag in  `/etc/ssh/sshd_config` file.**

> use the command `sudo nano /etc/ssh/sshd_config` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/790f16ff-eeab-4c2f-b52a-b71c342e7f2d)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/83b7ea0f-f2e0-4f15-b101-199b08d766ae)

_changed **PermitRootLogin** flag to no_

> Ctrl + O writes the file 
> 
> Ctrl + X to escape from nano 

**Restart sshd** 

> use commands: 
> * `systemctl restart sshd`
> * `systemctl status sshd`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1fcd18ab-f533-4440-818b-b97bafaeb11f)

### add user hannelore and make a password 

> `useradd hannelore` 
>
> `passwd hannelore`
> 
> _I also changed the root password to 4Hannelore_ 

### change the hostname and IP in `nmtui` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06f22a90-1bc3-4c05-ba21-4c6e0b3c1d90)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5ba6ce2f-25c7-4474-ae5b-1f40a08ae7b3)

### Configure the IP settings in `nmtui` 

> The IP address of a server should not change (thus we configure the IP settings manually instead of with DHCP)

> Make sure to reboot the system so the settings get applied with the command `reboot`

> Make sure that the netmask is `/24`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e1627b0-dbcf-46dc-89d2-13591f127ce3)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d9e972d8-c026-40b7-95bb-a5727d3dfab5)

> TROUBLESHOOTING: My network settings were not applying, turns out I was manually putting in IP address, but it was still configured to "automatic" configuration so DHCP was still assigning it an addresses which overrode my manual configuration
>
> This command disconnects the ens192 connection --->  `ifdown ens192` and `ifup ens192` 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/245c773c-35af-4ea9-8bdc-afc2cadd87d2)


### Add `web01-hannelore` to DNS manager 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/eb56d704-f3f6-4dfa-9e39-c97f2956cd51)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/aaa427ab-1139-4955-8770-1678b23b4e96)


** SSH to `web01-hannelore`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7371142c-02c2-4ee1-828b-4d47c54ab44e)


## Deliverable 1.  Using PuTTY or SSH from AD02 to Web01, provide a screenshot that shows the following: 

* Your console login as a named sudo user and your elevation to root.  The hostname should already be set.  _This implies that wks01 has network connectivity, you have downloaded PuTTY (you may need to work your way around the DHCP outage), and that you have properly configured DNS for web01._

* nslookup to 10.0.5.4, grepping the hostname to target results.

* ping to champlain.edu, grepping the string ‘packet’ to target results.

> TROUBLESHOOTING: The user hannelore was not in the sudo group so I could not sudo the command. 
> 
> To fix this I did the command `usermod -aG wheel hannelore` signed in as root to make hannelore part of the sudoers group
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/84236deb-0006-499f-8910-00f537e2451e)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1de52cf4-4c6a-4a3f-b093-babc3478e9e7)

### Running Apache 

**Using yum, install the httpd package.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/15258c6d-590c-48d7-8cf1-354ab8c7aef9)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/11215b61-e65f-43fb-b559-efb78fcff642)

_The installed package_ 

**Add ports 80/tcp & 443/tcp or HTTP and HTTPS defined services to your firewall permanently.**

> I used this for reference: firewall-cmd --zone=public --add-port=25/tcp --permanent
> 
> https://www.tutorialspoint.com/how-to-add-user-to-sudoers-amp-add-user-to-sudo-group-on-centos-7

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6eb0bd78-1597-42e3-af17-d13e91a9270d)

_successful addition of ports 80 and 443_

## Deliverable 2.  Provide the output of firewall-cmd --list-all

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/20020da0-cb5f-4f05-9338-07c3ddd984b6)

**use `systemctl` to enable and start httpd** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5ac18d26-0510-4ba2-9270-70be82ce39b9)

## Deliverable 3.  Provide a screenshot showing wks browsing to web01 by hostname

> I had to type in `http://web01-hannelore` to get it to search 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ed7df9e7-8c65-44d4-b780-fad2df5f8046)

**Look at the admin message on the webpage**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/62b9ebf4-d74a-4ac2-86a8-f1c95275eb10)

**remove the `welcome.conf` file**

> Path ---> /etc/httpd/conf.d/welcome.conf
> 
> When I typed in the path on its own from the home directory it gave me a message saying "permission denied". This is because I don't have execute permissions for the "welcome.conf" file since its not an executable file. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/20bf0f1e-db79-433f-b03b-963672408990)

> When the console prompts "remove regular file "welcome.conf" I had to type in _yes_ to get the file to be actually deleted 

**add a new file to /var/www/html/ called index.html**

> This is where I will be making a webpage!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3b23fa33-3d76-405c-ace7-bf4d87c3ee1b)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/576aac17-4e4a-4761-81dc-dc0b117b46c5)

>SIDE QUEST: 
> 
> Instead of uploading the image I wanted in my webpage to my or something to be able to get the source addresses, the steps below added the image to the `html` directory so that I could just use the image path in my html instead. 
>
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b8a0e434-19f7-4754-b853-de01d83c289f)
> 
> In windows powershell (on my `wks02-hannelore` box) I typed in these commands
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fb4265bf-1ab1-4a85-a3d0-0c9b63a47ba4)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2b23b9e8-8ae2-4f1a-b4fa-d55b03e5d7bc)
> 
> 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/65e4f654-0c0d-4eb6-9e29-d3e0406116ef)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a8ff31c0-a94a-4017-90ce-0da61b8b035b)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/511093ec-2b05-4be2-83e2-98b122739622)

> ~setencforce 0` turns off SE Linux so that we could view the file (this technically made the box less secure since SE Linux is a security feature, but funny. 

## Deliverable 4.  Provide a screenshot similar to the one below, displaying VM name and browse by hostname.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7582e708-93d0-4857-8f46-319c537f19cd)

### PHP 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3e11fd53-83cc-4c69-b6e5-e4b662687ca9)

**Install PHP on `web01-hannelore` with command `yum install -y php` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/da43bcd4-bf65-4ee9-9129-10d4a6fbf359)

## Deliverable 5.  You can either use & modify the script shown below, or develop your own.  Provide a screenshot showing both the PHP code and how it is rendered similar to the screenshot below.  Make sure you access this site by hostname.

**Make the `index.php` file in `html` directory** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7250512e-359e-4504-a7fd-904026ad7fc2)

**Write the specified php code in nano**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a8f58d31-cee2-49c5-88b5-aee6a7a7e5b0)

> TROUBLESHOOTING: The code was not executing in the web browser. 
> * I just can't read and I needed to restart the `httpd` 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06ea3e78-deac-473d-a468-5e1363662f55)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/63b30f2b-5cbb-4021-b6ed-913ae02c267c)

### Linux Domain Join 

_We are currently administering systems using multiple credential stores.  Each Linux system has their own Local credentials (/etc/passwd and /etc/shadow), while Windows has both Local accounts and centralized AD domain accounts.  We are going to leverage Windows ADDS to consolidate our future Linux accounts._ 


**Install realmd** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f349adeb-f3da-46be-af61-5506100196d3)

`sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/db3c8ea9-903e-40ba-b100-dae21d56fc6e)

**Join the domain** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/96bdaf7a-e312-4c08-b46c-1129477610d4)

`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/205bf5f9-7fe4-4e0c-976a-36fcce64d535)

`realm list` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8c05bf56-3c19-47c2-98a8-c6cb0df9b5b6)

**Logout and login again as an AD Domain Named user**


## Deliverable 6. Provide a screenshot showing a domain login via PuTTY or SSH to web01.  Issue the id, whoami and pwd commands. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ae773b72-747b-4dd5-a716-4085056c2893)

## Deliverable 7.  The realm join operation should add web01 to Active Directory Users and Computers on the Domain Controller.  Provide a screenshot similar to the one below:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5adfc07-4bbe-4bd2-b7a3-dfad36e4e51a)

## Deliverable 8.  Provide a URL to a tech log entry on the Linux Domain Join.

## Provide a URL to a tech log entry on Apache installation and firewall-cmd configuration.










































