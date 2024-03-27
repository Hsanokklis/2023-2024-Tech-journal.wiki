> ### Objectives 
> * Setup GPO 
> * Deploy Application 
> 
> ### Helpful Labs: 
> * [Homework: ADDS and Group Policy](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Homework%3A-ADDS-and-Group-Policy)
> * [Lab 5: ADDS and Group Policy](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Lab-5%3A-ADDS-and-Group-Policy)
> * [Lab Server Core & Remote Administrator Tools](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Lab-Server-Core-%26-Remote-Administrator-Tools)

## Prepare an OU, user and Workstation 

Before we get into configuring a **Group Policy Object (GPO)** within **Active Directory (AD)**, let’s set the AD stage to deploy a software package.

* Via **AD Users & Computers**, create a “Test OU”.
* Uncheck `Protect from accidental deletion` to make deleting it easier later

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f72bb279-8b4a-4937-80ee-65298b6ad44e)

### Use Powershell to create another OU called "Software Deploy" 

* Use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/83087126-7f04-4c9b-a4e5-e91aadf63c01)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ef756476-d1c2-42df-8696-37b8c09490db)

* Move WKS01 and your regular named account into it

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e531ff59-ede1-4135-a289-7e9192fe693f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d4f0e6af-bd28-4325-8aa3-2fc95b0a9a2f)

* Delete the Test OU

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/537eddf4-bf0b-4ff2-b979-3582e8cde575)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5dee298-06ca-4d3e-8dc6-e2b84f6f196b)


## Deploying Software via GPO

One popular GPO feature is deploying software across an AD domain.

> If not already, On MGMT01, download the current Putty x64-bit Windows Installer Package.

* create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.

> TROUBLESHOOTING: When I tried to create a new share on MGMT01-hanne, that server didn't show up. To fix this I had to install file sharing role in **Roles and Features**
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5bf7f4f0-b25d-4340-9f77-9417d78fc7d2)

**Create the share** 
* `New Share` 
* `SMB Share - Quick` 
* Choose server `mgmt01-hanne` 
* do the default for everything else
* place Putty into the Share via the file explorer

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/82faee5f-86d0-4468-97bf-27354b45345a)

## Access the share via `wks01-hannelore` 

* Open `Run` 
* type `\\mgmt01-hanne\software 
* the Putty installer should pop up with the share!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9fdc4145-e229-46c0-953e-a24c662c9a6e)

## Create new GPO named "Deploy SW" 

* Install Group Policy Management on `mgmt01-hanne` via **features** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/aeb0f04d-c02c-45a8-a233-64d6e8d6038a)

* Create a new GPO named `Deploy SW` within the Software Deploy OU

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1fc6be11-209f-40f4-8696-9f3ffaf73354)

* Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/11879cf5-71d8-4e28-b077-671439262f67)

* With the new GPO setting 
   * run `gpupdate /force` on WKS01
   * allow the restart when prompted
* Sign back into wks01-hannelore and you should see putty installed 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/724b9323-53e7-41b3-9c3a-a97554027253)


# Deliverables 

## Deliverable 1.  Screenshot showing only your Powershell commands & output on AD01 via MGMT01:

* Creating another OU called Software Deploy under your domain.local 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/83087126-7f04-4c9b-a4e5-e91aadf63c01)

* Moving WKS01 and your regular named account into it

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e531ff59-ede1-4135-a289-7e9192fe693f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d4f0e6af-bd28-4325-8aa3-2fc95b0a9a2f)

* Deleting the Test OU 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/537eddf4-bf0b-4ff2-b979-3582e8cde575)

* Proof of commands working in AD Users and Computers

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5dee298-06ca-4d3e-8dc6-e2b84f6f196b)

## Deliverable 2.  Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it, as below:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9a038b65-9c78-4519-9642-8c11eab2ddc0)

## Deliverable 3

* One screenshot of Event Viewer using the GUI displaying the only single System information event log from the source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9e51411e-003b-489e-8192-4bb7ad24f91f)


* One screenshot of Powershell displaying the only single System information event log from source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5defc4c7-ef8f-4587-aa88-b2008a9d5931)







