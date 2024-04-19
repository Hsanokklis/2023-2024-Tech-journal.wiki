> ###  Assignment Detail 
> 
> * Locate 4 URLs on the Internet that discuss how to secure the IIS web server
> * Select 4 security controls that you will implement into your IIS web server

***



## Security Controls: 


### Configuring authentication to an IIS website

This security control can make it so a certain user or group has access to the website. This helps keep out unauthorized users. 

* Add role via **Windows Server Manager:** 
   * Web Server (IIS) 
   * Security
   * URL Authorization
* Open the IIS Manager, you should see **Authorization Rules**
* Click on the right side panel 
    * Add **Allow Rule** 
* Under Specified roles or user groups type the name of the AD group you need 


Link: https://learn.microsoft.com/en-us/answers/questions/1373544/configuring-authentication-to-an-iis-website



