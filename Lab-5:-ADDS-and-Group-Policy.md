### Objectives

* Create an Organizational unit (OU) in our domain 
* Create a group policy that enforces various options 
* Apply settings to the groups and computers in the newly created OU 

>An OU is a container within a Microsoft windows AD domain that can hold users, groups and computers. It is the smallest unit to which an admin can assign group policy settings or account permissions. 

### OU Structure Creation 

**Go to "Active Directory Users and Computers** 

> * Go to server manager 
> * Go to local server 
> * Go to tools 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/aed0274c-5e01-4f65-9f82-d8a3e8909ebc)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0d933637-6a2a-477b-9a72-1cc9acc6df6a)

_This is Active Directory Users and Computers_ 

**Create an Organizational Unit (OU) called "SYS255"**

_within this OU we will add child OU's for Accounts, Computers, and Groups._


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/69f2d520-ab1e-47bb-99a6-e0f79e618a12)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e3f8d7f-96a8-4529-b830-c942e55eddeb)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3adf9a75-e106-4b9c-8895-debd130c7912)

_Here is the SYS255 OU_ 

> We can now create objects within the OU such as:
> * Users 
> * Groups
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b9f791c1-897f-4c29-b43d-06e9ad166d1a)
> 
> All of these objects are whats known as [Schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) which can be thought of as an instruction sheet/map listing all available pieces in AD. 

**Make three more OU's under the SYS255 OU (Accounts, Computers, and Groups)** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6a9ebca5-4e20-44e2-91fc-f321c193a349)


### Create Users and Groups

**Create three users in the accounts OU: alice, bob and charlie** 

> TROUBLESHOOTING
>
> The passwords have to be complicated, that includes no dictionary words. I used a random password generator to get a password that actually worked because I was using too many dictionary words in mine

* alice

> password: =3>a2"A)l1to8Xe
> make sure "user must change password at next logon" is unchecked (not good practice but makes this lab easier

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/94a8430a-2ea1-40bc-a3e9-d849559cdc33)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e839da19-7d89-415a-b0fa-431744d8bffd)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/65d7e351-34ff-4921-9152-73a7c5debb46)

* bob 

> password: =3>a2"A)l1to8Xe
> make sure "user must change password at next logon" is unchecked (not good practice but makes this lab easier

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9718a585-ad77-4489-a832-82a563bb41a5)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fa8acbb8-e5a7-4148-9bc7-3631fb33c02d)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d318bfa2-7238-4306-b60f-0cc9bc9ec021)

* charlie 

> password: =3>a2"A)l1to8Xe
> make sure "user must change password at next logon" is unchecked (not good practice but makes this lab easier

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0f5595a1-7ad9-4883-8ac3-9934c31b9303)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d59f362e-0ca2-4b25-b1cb-ed0a031e036d)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5217bcc-3c34-4ca7-b397-50deae09eaa5) 

***

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ddeb19b5-6d84-405a-9129-9a3adf91ca6c)

_The successful creation of the 3 users within SYS255/Accounts_

**drag WKS01 from the yourname.local\Computers Folder to the SYS255\Computers OU.** 

> This will allow us to treat SYS255 OU Computers differently than others.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e7a20414-64d8-48b2-afe7-6eb30db5dc43)

_wks01 in hannelore.local/computers_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ffc80195-94e9-4434-8b46-d0ea93720e58)

_wks01 in SYS255/Computers_ 

**Within the SYS255\Groups OU, add a global security group called _custom-desktop_**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4ba87658-061d-44cf-8d5c-d9867cc1abeb)

**Add alice and bob to the custom-desktop group**

> * go to "custom-desktop properties" 
> * go to "members" 
> * go to add 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06fe9960-ca1e-4bf9-818c-97de108f1f8a)
> 
> You can add the users name and press "check name" for your system to check to see if they recognize the user
> 
> Make sure you press **apply** once you are done adding your users

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d4a93296-c09e-40a1-86a0-d9f53d072fc4)

_Here are bob and alice successfully added to the custom-desktop group_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d029477f-6c5c-4fdf-86fe-8a09b48dfcfc)

### Group Policy - User

**create a group policy that defines some User level settings** 

> * go to tools 
> * go to Group Policy Management 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a3bbc518-0a9a-4cdd-b14d-ed95bd82fa4c)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3f82bcc7-37ee-4c61-ad97-7e4a878c2643)

_HELPFUL INFO: group policy window does not show the contents of an OU like accounts and computers, but allows you to apply policy to them._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2f6a01dc-a0e2-48e6-8215-a3543e003e46)

_There is already a default domain policy for the SYS255 OU. This is what controls default password expiration and complexity requirements._

### Creating a User Policy

**Select the SYS255 OU and create a new group policy object (GPO) called sys255-desktop** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06372c26-033e-4d05-b1ab-13456bef4202)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ea4e29f2-eb51-43d0-8133-8b4117180902)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a49d371c-4a27-4908-a1ec-335668f4a54d)

**right click on the new GPO and click edit**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ccc047ed-3077-465c-9546-a90e97d1f008)

>SYS255-desktop Group Policy should only apply to those users in this OU who are members of the custom-desktop security group.
>
>You set this using the security filters section of the group policy. 
> 
>By default, All Authenticated Users have access to apply and read group policy, we will restrict this through the following steps.

**Step 1. Add the custom-desktop group created earlier to the Security Filter**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d0649f78-5f8a-4aa2-9991-60090277889b)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2c300613-fce2-4cf7-a77b-f5ea42f782a0)

**Step 2. Remove Authenticated Users from the Security Filter.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/818b56d5-d738-4847-8c14-3f27b66a4723)

**Step 3. Add Domain Computers**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2fb2390c-4936-4cce-8034-06d0d9c05b0a)

**Step 4.  Delegation tab -> Advanced (Uncheck Apply Group Policy, Select Deny)**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6444532a-17f7-4ce0-89b0-74ab913b530f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7b0c565a-408e-4164-9e33-2b53ee21de64)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a912b487-5c31-4c72-a560-85478fac7b79)

### Nuking the Recycle Bin

**defined who this policy applies to, author what the group policy does**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e14d739b-df29-4df3-8f46-1c42825ee5c6)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/10563a18-cb30-43c1-aee1-b0bd8ee4ecca)

**Find the Remove Recycle Bin icon setting under User Configuration, and click Edit Policy Setting in the group policy editor.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b0b3e694-2df5-458e-bedb-8d3dd126949c)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6a5cbe1c-ac53-492c-8e69-79407bceed82)

**Enable the Remove Recycle Bin Icon from Desktop settings**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d2180d67-7c34-4815-a0c4-8abaa8ce7624)

## Deliverable 1.  Login to WKS01 as Alice, and your desktop should not include the Recycle Bin.  Provide a screenshot showing both your VM name, the lack of Recycle Bin, and the results of gpresult /r (using Alice's account).

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7929e5d7-d669-4828-b872-5446a9582572)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8f818a14-e5be-4046-bbc5-98462b77d3d1)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3240f0e4-3728-4569-a0dd-89eb332c71ad)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ee05602e-59fe-4771-9124-d1fa2b9eeb91)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/026c70ed-f611-4123-9731-550c77abf349)


### Creating a computer policy

> Computer policies are applied before login and affect the entire system and thus any logged in users.

### Disable Last Login

> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/908ad049-7122-42e9-8797-d3e0dd4ad135)

**Create and Link a new GPO within the SYS255\Computers OU called DisableLastLogin.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/56776002-237c-41a4-b0cb-ca93ef322d00)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f5cee1ca-59d2-4a38-b018-efd4d218d856)

**The Security Filter on this policy should be applied to Domain Computers (not Authenticated Users).**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/87fab612-2f1e-496b-9dbe-3312a5a40b3c)

**Edit the policy so that the "Do not display last user name" is enabled.**

> Computer Configuration -> Windows Settings -> Security Settings -> Local Policies -> Security Options -> 'Interactive logon: Don't display last signed-in' to 'Enabled'

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/435f3483-5f74-4067-8d2c-fb2b56156ec2)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e579d3f-c7af-4944-9b0f-77616c99a9eb)

## Deliverable 2:  On WKS01, from an elevated domain administrative command prompt, issue the following commands:
* gpupdate /force
* gpresult /scope computer /r  
* Provide a screenshot showing the DisableLastLogin Policy was applied.

> TROUBLESHOOTING: I could not figure out my admin login so here it is for future reference. 
> 
> hannelore.sanokklis-adm@hannelore.local 
> * password: redacted (you know the pw) 
> 
>![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/17f275d7-a50f-4dfe-acf7-29d95e74cd1b)

* Command `gpupdate /force`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8b0349b3-61ce-4af5-94d2-3051fcfb7311)

* Command `gpresult /scope computer /r`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4f804b96-3a3b-40da-850d-f59389129186)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e2f073c9-034c-4392-bbc2-28bcab3b37d4)

## Deliverable 3.  Sign out of WKS01, and provide a screenshot showing the changes to the login screen.  You should no longer see evidence of the last user who had logged in.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6defc220-ddbd-42b9-88d0-523e921972d3)

### Deliverable 4: For your Tech Journal Entry - Create a detailed plan of how to prepare for next week’s assessment. This plan should include a Current Network Diagram (example tool: https://app.diagrams.net) containing at least devices, hostnames, IPs, services, and “cabling”.

https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Preparation-for-EXPLOSION







 













































































