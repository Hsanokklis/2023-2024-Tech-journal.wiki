### Please answer the following questions about Active Directory and Group Policies:

**1. In dealing with Group Policy, what are two commands and their use for verifying and troubleshooting group policies applied by a Domain Controller?**

* `gpresult`

This command can be used to display the **Resultant Set of Policy(RSoP)** or which group policies and settings are applied to users and computers. 

> This is how to display the RSoP for the currently logged-in user 
> 
> `gpresult /user <username> /h <path\to\output\file.html>`
> 
> This is how to display the RSoP for a specific computer
> 
> `gpresult /computer <computername> /h <path\to\output\file.html>`
> 
> `/h` is used to export the results to an HTML file so that its easier to read

* `gpupdate` 

This command can be used to force an immediate update of group policy settings on a computer. If policies have not been updated, this command will force them to update and be reapplied. 

> This is how to exectute the command 
> 
> `gpupdate /force`
> 
> `/force` ensures that all policies are reapplied
 

**1. When are COMPUTER group policy settings applied, and when are USER group policy settings applied.**

 

**1. Within a Windows Domain, why is it important that Domain Controllers replicate Active Directory information?**

 

**1. What is the purpose of an Organizational Unit?**

 

**1. You have a group policy setup and want to test it on a particular account or computer before making changes everywhere? How could you accomplish this?**