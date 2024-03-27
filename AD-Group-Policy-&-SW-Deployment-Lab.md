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




