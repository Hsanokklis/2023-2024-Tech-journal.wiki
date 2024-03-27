> ### Objectives 
> * Setup GPO 
> * Deploy Application 
> 
> ### Helpful Labs: 
> * [Homework: ADDS and Group Policy](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Homework%3A-ADDS-and-Group-Policy)
> * [Lab 5: ADDS and Group Policy](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Lab-5%3A-ADDS-and-Group-Policy)

## Prepare an OU, user and Workstation 

Before we get into configuring a **Group Policy Object (GPO)** within **Active Directory (AD)**, let’s set the AD stage to deploy a software package.

* Via **AD Users & Computers**, create a “Test OU”.
* Uncheck `Protect from accidental deletion` to make deleting it easier later

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f72bb279-8b4a-4937-80ee-65298b6ad44e)

### Use Powershell to create another OU called "Software Deploy" 

* Use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, 
* Move WKS01 and your regular named account into it
* Delete the Test OU


