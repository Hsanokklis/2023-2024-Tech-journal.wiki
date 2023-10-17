_Reader beware: this lab documentation is rather extensive because there was a lot of troubleshooting that had to be done._ 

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

> LOOK AT THE NETWORK ADPATER - CHECK YOURSELF BEFORE YOU WRECK YOURSELF
> 
> I could not join my domain even when I knew my domain password. I went back and checked my `ad02` machine to make sure I had the right username and I did, so then I checked my network adapter and it was still set to WAN so that is why it was not working
 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f9ba69c5-a31f-49ee-8d1e-78749f2ab523)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/79dc90bb-ef07-4493-98ea-5f3bb1c0a12c)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1384a507-f281-4c35-a986-a41d1e7b4e27)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9adfb36f-ceb0-4e94-bfba-8753c2f26473)

_here is the `fs01` server joined to the `hannelore.local` domain_ 

### Log in to your AD Domain using -adm account via the Other user option

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c8f61bae-5960-4bb1-aa33-e7fe261c6b4b)

> TROUBLESHOOTING: My admin credentials were not working at all for this lab. I tried every iteration I could think of and many troubleshooting steps, including talking to the professor. Even he didn't know what happened as I was able to join the hannelore.local domain, but was not able to sign in as the authorized user. 
> 
> Here are the steps I took to troubleshoot and be able to fix the lab:
> * Checked the `ad02-hannelore` server to make sure I was typing in the correct admin username (which was hannelore.sanokklis-adm) 
> * Checked to makes sure the `fs01-hannelore` server was added to the `computers` section of the domain (it was) 
> * Double and triple checked the IP address configs
> * Changed the password for `hannelore.sanokklis-adm` like 100 times (it never worked, regardless of the password I made)
> pinged the firewall, and the dns server (both were successful) 
> * signed out of the local admin account on the `ad02-hannelore`machine and tried signing into the admin credentials on the box (to no avail) 
> * created a new user called `feet` on the `ad02-hannelore` server but when I logged out and tried to log in, I was met with a message telling me I did not have permission to sign in with that account. 
> 
> I did not add the `feet` account to the Admin Group in the `ad02-hannelore` server. This is why I was getting the error saying that I could not sign in. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f693517c-1c00-439f-ae67-fd22db62b8fc)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5bd42a06-49f9-4d99-8c55-29934b8a3f3c)
> 
> From now on my admin user will be `feet`

## Deliverable 1: Show the sconfig cmd after setting the network, computer name, update settings, and joining the AD domain. (example below)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2ac5d1a8-7ea1-4e52-8490-4cf125cb31d2)

_`sconfig` showing that the `fs01-hannelore` box is joined to the `hannelore.local` domain. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/da69df20-6433-4ba0-8bba-0fc0e07e94e7)

_Network adapter with correct IP address `10.0.5.8`_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5ecf2ea-2e99-478f-8c69-e5093efcddae)

_Network settings with the subnet mask, DNS server and default gateway configured_ 

### Use RSAT to Manage FS01 via AD02

**On AD02, within the `Remote Server Administration Tools (RSAT)` Feature (which is not a Role), add `File Service Tools` and `File Server Resource Manager Tools`.**

_Make sure you are logged on to ad02 as your AD Domain named -adm user_

> Go to `Add roles and features wizard`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8e115c91-405c-400c-946d-4b26219032f2)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/198acc09-3b2b-4cca-9494-0d056ca1b55f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f1acad2f-2a9a-40b4-a7ff-b477c8c673b3)

### Add FS01 to All Servers

* go to All Servers --> add server 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bedaae7b-9685-4207-a6ca-494ca487a10c)

* add the `fs01-hannelore` server

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/99daa5da-14df-4ee9-979e-90ca005b035c)

### Deliverable 2.   Provide a screenshot that shows that from AD02, you have access to FS01 and AD02

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5a77a75f-0524-41e6-9a23-3e8ea77bd313)

### On AD02, create the following OU Structure:

> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7812dea8-30ac-40a2-a750-f7d10cfcad4b)
> 
> * Create a new Global security group (Sales-Users) in the Groups OU. 
> * Create two users (Bob and Alice) as standard domain users, in the new SYS255\Users OU
> * Add Alice to the Sales-Users group

**Make a SYS-255 OU** 

> Include these OUs within the SYS-255 Folder: 
> * Computers
> * Users 
> * Groups

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7deaabd6-1239-4229-855e-93e7878152ac)

**Create two users (Bob and Alice) as standard domain users, in the new SYS255\Users OU**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/70554ac2-92e2-4720-9590-1bc10ebc139f)

> * user: bob 
> * pw: H@nnelore1123581321

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dc773ab5-849c-4464-8411-5cfdb776d04f)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/717f21e8-ac90-40b3-9eea-522231f42f14)

> * user: alice
> * H@nnelore1123581321

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1bd455eb-4457-4a32-8b17-d22f7f3c3e83)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5552991a-ba2e-42e9-b848-fa6302d70d2c)

_Successful creation of users Bob and Alice in the `Users` OU._ 

**Create a new Global security group (Sales-Users) in the Groups OU**

> * Go to groups OU
> * Create new group 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/51887c1f-0f69-4597-8943-b5eb1c827e21)

_Creating Global security group `Sales-Users`_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/aeae17db-f206-4265-b746-0d7f83feed17)

_Successful creation of `Sales-Users` Group_ 

**Add Alice to the Sales-Users group** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6d098b36-9220-4661-924e-e1f12fce4d65)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9dad620b-9751-4e1e-bd4b-7a6323b00db1)

### Use RSAT to add to FS01 and create a Sales Users share

**On AD02, use the Add Roles and Features option on FS01**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/20668866-88f0-4fb5-969d-8ad20084edf4)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8978efeb-f9a9-4fb7-a2ea-2c7625fa81b0)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/46746fb2-ca04-455d-a86b-2193475c7cc1)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c0fb616f-aa0c-45b2-a061-2f5802813c26)

### Run the following [Net Shell (netsh)](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh) command on fs01 to open the firewall for managing the File Server: 

`netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7a1cf781-28f0-401a-9053-30ab1809a8de)

**On AD02, Connect to FS01 using File Server Resource Manager to test the command just ran above.  Make sure to select Files and Storage Services -> Servers.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/44cd62e0-fbe3-45fd-914c-d973849efc74)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8fd70f61-6517-432d-935b-6166151510fc)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b38f26a6-e8f5-440e-ae9b-814c5d1ffabc)


## Deliverable 3:  Take a screenshot of the FSRM and VM banner similar to that below:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb9e49b0-319e-4590-876e-8b0440778419)

### Create a new share on FS01 using [Server Manager](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/server-manager)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5644f2bb-51d5-4cf4-9495-beb8eabe05b7)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f759e884-ef39-46a3-ad06-0391283172bf)

**Choose the SMB Quick Share option.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6769d626-c705-477c-a308-5a489cb2cd3d)

**Choose the fs01 server, and leave the Select by volume options alone.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f97ce2a7-516c-4ac8-b449-9254214fdf3a)


**Create a share named Sales, & take note of the Local and Remote paths to the share:**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8ca864f0-49f2-4169-85f2-7ca3f2662cef)

**Next and Finish Configuring the Settings**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9feb270e-edb8-4c2d-b958-6df6b987c1a5)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/250e2742-0c92-4a3e-9a46-93db08829b49)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/37a673da-463a-4e70-827e-7c32db5b8eb5)


**For Customized Permissions, assign the Sales-Users Group created earlier with Full Control Custom Permissions to the share.  Remove "Everyone access to the Share".**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/83f0f885-1817-4e43-b04e-5aca98c4c137)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8914c152-39b8-4b60-93e3-4c682f426ebb)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f81e6974-3a2f-4af5-8093-935d46ed4971)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a53195ba-485b-4d37-be0e-02446d080967)

_Remove that everyone can access the share_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb7efb1b-8678-4317-81eb-f9d9301c72dc)

_Add Full control for the Sales-Users group_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5b8ec86e-b870-400a-83ad-eebd6da37c4a)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0ac05ff0-9b00-42ff-9c0e-65bc26187f75)

### Test access for Bob and Alice

## Deliverable 4:  Test access to the \\fs01-yourname\Sales while alternately logged into WSK02 as Bob and as Alice.  Provide screenshots showing that Alice can write and read from \\fs01\Sales and that Bob cannot.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b4f122e7-8c43-44ca-8db4-f943139807c9)

_signed into fs01-hannelore as alice_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b6116d85-51c7-48aa-99e2-ba6e1c2325ee)
cat 
_alice is able to view the file in the directory from the fs01-hannelore machine_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1a50a005-61c2-4b67-8b72-0b86244572d9)

_Hi from alice in the ad02-hannelore CMD_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/537ebc20-c70e-4072-b4f2-f98a6fd8e877)

_alices text file in ad02-hannelore_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/85c4f307-b1ee-44b5-9d90-45e97d9d712f)
echo

_Bobs cannot not read to sales_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d800e8f6-cc38-46b8-8eb7-5a53a54e3f61)

_Bob cannot write to sales_ 

> TROUBLESHOOTING: 
> 
> As I was trying to sign into my workstation with my bob and alice accounts I kept getting  this message:
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8234f8e5-e5ed-4e68-a328-2603376192a3)
> 
> We troubleshooted and determined that there was a problem with reaching the domain so the `ad02-hannelore` machine rather then network connectivity, since the network adapter was correct. 
> * DNS records 
> 
> So it turns out I had put my reverse lookup zone ip address wrong in my DNS manager. I put it was `10.0.5.105` instead of `10.0.5.150` 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/492b878e-5172-4782-b0c6-fdbcf3694665)
> 
> Before I deleted the PTR and AA records, I sshed into DHCP to try and check what the IP address of the `wk02-hannelore` actually should have been by checking the logs 
> * when I checked the logs by going into \var\messages `sudo cat messages | grep wks` nothing came up in the log.  
> * I did `systemctl status dhcpd` to check to see if the dhcp server was even active and it was not
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/29bd80ba-2c77-4fb4-b89b-657df5678d1f)
> 
> * I then did `systemctl start dhcpd` to start the dhcp server and then checked the status again to make sure it was up and running again. 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a6993c04-ba04-4961-a7c4-58530ec2c316)
> 
> * The lease for the IP was also expired you can see that it renewded the lease 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/774d40cd-9332-4251-9834-f5a834e04dbd)
> 
> Once the DHCP server was started again, when I greped for `wks02-hannelore` there were actually entries 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5a6626bc-fda7-4f33-8e4b-5302db1934f2)
> 
> * Now that there are logs for windows I was able to see the IP address for the `wks02-hannelore` which is `10.0.5.150`
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/506aadd0-5c30-43fa-84f9-2c694da31c3a)
> 
> After figuring this out, I went back to my DNS manager and deleted my forward/reverse lookup zones for my workstation and remade them with the correct IP address. After doing this I was able to  sign into workstation with my admin account and the problem was fixed! 

_Continuing with alice and bob accessing the sales shares folder_

> TROUBELSHOOTING: 
> 
> I could not figure out how to view the "hifromalice.txt" in file manager, when I would try and type in the path `\\fs01-hannelore\sales` I was not able to access anything. 
> * This is because network discovery is turned off, so I am not able to look in the share. 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a82c3e5a-4a18-49b1-ae75-9ad5154e65ff)
> 
> * If you right click on the windows tab and then run, you can open paths through the file explorer. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/80190d55-45c0-427c-aac6-7d9b845704c7)
> 
> * I am now able to see the file 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/28b73c9b-b892-41f6-a1f9-d24100c331e7)

### Alice is able to read and write to the sales group

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/654fe665-c1ab-4288-b22c-b2ba14bef51e)

### Bob is not able to read or write to the sales group

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/caf55ed0-5a21-4ad4-a707-ef2474e5cb2c)

## Deliverable 5. Research and Create a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group, and then document this process in your tech-journal.

_Provide:_

* _Screenshot showing your successful gpresults_
* _Screenshot of the mapped drive_
* _Link to your tech-journal article exploring some of this lab’s topics further_ 

_Link used: https://activedirectorypro.com/map-network-drives-with-group-policy/_

* Go to Group Policy Management
* Create a new GPO in SYS-255 --> Users 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5beddaba-ed72-42fc-a347-bdfbdaa5eb32)

* Edit the new GPO 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dd9a5b41-5ef7-42ed-9165-aff666a6ed49)

* Go to mapped drives 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/877f272a-35b7-4ec6-a7a0-aae87dcc8a55)

* Click `new` ---> `mapped drive`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f0d8ac65-0d31-41ae-b8f0-1e1c1e449b73)

* Create drive for \\fs01-hannelore\sales

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7230f716-3026-4459-8bf5-cf3114a4feaa)

* apply the drive in the context of the users

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bd9baf79-b0ac-4bed-9ccf-51ce74eda5b0)

* add targeting 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06e4838c-f338-46d5-a950-6254384898b9)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/51f5851b-57fd-4f45-943c-cb1b0c4b020f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9a9f1ba1-0e89-4092-bde2-3aa466e2bb4f)

_here is the mapped drive_ 

### logged on as alice, viewing the sales drive! 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2730f7a6-1e30-4f87-b707-5d12b8f198c7)


### logged on as bob, he cannot access the drive!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/46e2b133-e2e5-48e1-bf73-957543ce0a7b)

























































































