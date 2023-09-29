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
 

**2. When are COMPUTER group policy settings applied, and when are USER group policy settings applied.**

Computer and Group Policies are applied at different times and in different circumstances. 

**Computer Group Policy** 

> During Startup 
> * Policies are applied when computer starts up
> 
> Every 90 minutes 
> * Computers periodically refresh their group policy settings every 90 minutes. 
> 
> When Forced 
> * You can force a group policy update with the command `gpupdate /force` 


**User Group Policy**

> During User Logon
> * Applied when a user logs into a computer. Some policies will be user specific, and they will be applied. 
> 
> Every 90 minutes 
> * User policies are refreshed every 90 minutes. 
> 
> When forced 
> * You can manually force the user group policy with command `gpupdate /force`

**3. Within a Windows Domain, why is it important that Domain Controllers replicate Active Directory information?**

There are many reasons why Domain Controllers replicate AD information that are circuital to maintaining a healthy and functional windows network. 

> High Availability and Redundancy 
> * If one Domain Controller becomes unavailable, others can continue to provide AD services thus allowing systems to stay functional. 
> 
> Load Balancing
> * This allows tasks to be split across multiple domain controllers such as authentication and directory lookup. 
> 
> Fault Tolerance 
> * 
> Reduced Network Latency 
> 
> Support for Multi-site environments
> 
> Consistency and Data Integrity
> 
> Support for Directory Services Features 
> 
> Scalability
> 
> Disaster Recovery
> 
> Efficient Updates
 

**1. What is the purpose of an Organizational Unit?**

 

**1. You have a group policy setup and want to test it on a particular account or computer before making changes everywhere? How could you accomplish this?**