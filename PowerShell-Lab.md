![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9f94d771-8232-4d9d-b7fa-db1bfd18db08)

> We will be using `ad02-hannelore`, `fs01-hannelore`, and `wks02-hannelore` 

> The easiest way to invoke Powershell is to launch it from the start menu. We will be an unprivileged account on `wks02-hannelore` unless otherwise specified

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e8e35d7d-ee8a-4be4-9fc6-18e5402fc19a)

### Path, shortcuts, command completion and history

You will find that many of your Linux bash shortcuts and commands will work in Powershell.  The Powershell designers have created "aliases" so that commands like ls, pwd, cd ~, history will all work on windows. Powershell is an object-oriented scripting language.  To access the path string from the environment object, note the first command in the illustration.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/caee172b-d156-480a-bc2f-6ec5143faeda)

### Looping

The following code sequence shows assignment of the $env:Path string to the $mypath variable, followed by the conversion of that path to an [array](https://docs.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-arrays?view=powershell-7.1) using the [split](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_split?view=powershell-7.1) operator.  Once we have the array, we loop through it using the [Foreach](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_foreach?view=powershell-7.1) method.  Give this a try:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/850da8e7-0b1f-434f-a0ac-0606c7223d66)

### Aliasing and Get-ChildItem

The following screenshot further illustrates the object-oriented nature of Powershell. The legacy dir and ls commands really point to a Powershell "[cmdlet](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-overview?view=powershell-7.1)" called [Get-ChildItem](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem).  If the object contains other objects, it can be enumerated.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5980251d-4714-42d5-90b7-68f6e4ef3e3e)

### Create your own Alias

Here's a common alias used in Windows by those who grew up with Linux. Note the error when the Linux admin types in ifconfig. Setting the alias this way only lasts for the current session.  If you want one to be persistent, you need to research Powershell profiles. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7d0a20ea-7273-4d59-af19-b024972378f8)

## Deliverable 1.  Create and demonstrate your own alias other than ifconfig.  Provide a screenshot of the alias creation syntax and execution.

`New-Alias -Name touch -Value New-Item`

_I wanted the `touch` command to work because I like using it to create files._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/38e6815b-54be-4969-b92f-c9a1c4ec168a)

### Creating a Script

Take the list of servers (servers.txt), and Powershell file(servers.ps1), you may wish to have windows explorer show file extensions.You will notice right away when executing the script via ./servers.ps1 that there is an error.  You have to configure windows to allow Powershell scripting.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/857b6332-9a3b-4d36-97e3-afb0e06b557e)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/602a4e19-9416-40f9-8178-98f2ea8dc8b9)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1be45634-380b-4df2-9e4b-bafc1297aa41)

_The Set-Execution-Context command shown above allows current users to run local scripts and digitally signed remote scripts.  This is analogous to chmod +x  on Linux for all the user's Powershell scripts._

_I changed the execution so that I can run scripts_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6d0b5f55-7e07-4821-b7fa-4100c357b67e)


## Deliverable 2. Extend this script to ping each server in the list one time. Provide a screenshot showing the syntax and output of your script.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0f97f7dd-e665-4a12-a0fa-65b49dddc75f)

### Parameters

The script, as created, has a flaw in that the path and file name of the servers.txt file are "hard-coded", as opposed to being dynamically passed in as a parameter.  Take a look at the following program, and then extend servers.ps1 to accept a file path as a parameter.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c89de57f-993b-4ecc-9b41-1632486dea83)

**Consider the following set of DNS Resolution Commands:**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cc63c7ae-6784-4ee3-a619-19fd33a2d0f7)

## Deliverable 3.  Write a script that takes two parameters that include the DNS response Type and a file with a list of hosts. Your output should look similar to the following.  You may need to conduct some research to see how to pass more than one parameter.  Provide a screenshot of your syntax and execution output.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ab94cb8d-f10b-439d-8dcf-a1f22458f0b4)

> $listofthings and $type are the parameters that are being passed in the script.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c20fb06f-2497-4aca-82df-fd43ba0dacea)

### Remote Powershell

Move over to your AD Server (Windows Server) and open up a Powershell prompt.  Though Windows does not natively support SSH for remote access, Powershell can be invoked remotely using PSSession.  Refer to the following screenshot.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5d6d5795-0f74-4821-8f67-79ddc8c8fb26)

_This is me doing it_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/585f7f76-9a28-4078-8164-7d0d7b49c5ab)


## Deliverable 4.  Provide a screenshot that shows a remote PS-Session and the command of your choice on FS01.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5cd9855-37e4-4bea-b1f5-dc6a7ddb8e8a)

## Deliverable 5.  The following command shows how one can just launch a command remotely without having an interactive session.  Explore the -ScriptBlock Option and provide a screenshot showing your own command launched on FS01.

_Examples:_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c5271d6e-1407-4786-b417-fc1c9baaaad2)

_My own capture:_

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e2300eab-ee39-4bf3-9ae2-63cb6aae1371)

## Deliverable 6. Using Powershell on AD, figure out how to add a single user to Active Directory, and then how to add that user to a domain group that you create.  Provide a screenshot that shows the command syntax and execution w/ response.

`New-ADUser -SamAccountName "FeetMyLove" -Name "Feet McFeety" -AccountPassword "4Hannelore"`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/58abaa21-3ab7-4c18-9e85-ed68c494cb23)


> **Arguments for this command:**
> 
> `-SamAccountName` 
> * Specifies the User Logon Name 
> 
> `-Name` 
> * Specifies the full name of the user 
> 
> `-AccountPassword` 
> * Specifies the password for the new user
> 
> `-Surname` 
> * Specifies the surname (last name) of the user 
>
> https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser?view=windowsserver2022-ps


`New-ADGroup -Name "FeetGroup -GroupScope Domain Local"` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2d6cdca9-56be-473c-a650-26cb2d12399b)

_I didn't specify the GroupScope in the command, but it would have been `-GroupScope "DomainLocal"_ 

> **Arguments for this command:**
> 
> `-Name` 
> * Specifics the common name(CN) of the group
> 
> `-GroupCatergory` 
> * Specifies the category of the group 
> 
> `-GroupScope`
> * Specifies the scope of the group 
> 
> https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adgroup?view=windowsserver2022-ps

`Add-ADGroupMember -Identity "FeetGroup" -Members "FeetMyLove"`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a63fd7c5-f267-4b56-a928-d561edc06ec9)

> **Arguments for this command:**
> 
> `-Identity` 
> * Specifies the gruop to which you want to add members
> 
> `-Memebers` 
> * Specifies the users (or groups) you want to add to the group. You can provide multiple members by separating them with commas. 
> 
> https://learn.microsoft.com/en-us/powershell/module/activedirectory/add-adgroupmember?view=windowsserver2022-ps

`Get-ADGroupMember -Identity "FeetGroup"` 

_This is to verify group membership. Youc an see that in FeetGroup we have out user that we made._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b895f4c2-4520-4b2d-a753-615199261cf6)

`Remove-ADUser -Identity "FeetMyLove" -Confirm:$false`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bc7f8d55-3339-42db-812a-e8e9b5159645)

`Remove-ADGroup -Identity "GroupName" -Confirm:$false`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7a44b2c4-8d14-4ef5-9537-89ce0fa1761d)


**Final Deliverable** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/eecb889f-6101-45dd-a96f-028ed760892b)


## Deliverable 7:  If you try the PS-Remoting commands against your workstation, it may fail due to firewall and other issues.  Research the problem and see if you can resolve them.  Take a screenshot of remote command invocation from AD to your workstation.

`Enable-PSRemoting -Force`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/11a52cb8-66fa-4dc8-9843-30544493fe0f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/766a4049-8ed3-414c-aaf8-0c485faa8be8)








































