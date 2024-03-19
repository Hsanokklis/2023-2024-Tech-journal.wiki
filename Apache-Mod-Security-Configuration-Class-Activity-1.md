> ## Pre-Lab Info: 
> 
> Mod Security is an open-source Web Application Firewall that integrates with Apache. It comes as a module which has to be compiled and installed. In order to provide protection to generic web applications, the Core Rules use the following techniques.
> 
> **HTTP Protection:** 
> * detects violations of the HTTP protocol and a locally defined usage policy
> 
> **Real-time Blacklist Lookups** 
> * Utilizes 3rd party IP Reputation 
> 
> **Web-Based Malware Detection** 
> * Identifies malicious web content by checking against the [Google Safe Browsing API ](https://developers.google.com/safe-browsing/v4)
> 
> **HTTP Denial of Service Protections** 
> * defends against HTTP flooding and slow HTTP DoS attacks 
> 
> **Common Web Attacks Protections** 
> * detects common web application attacks 
> 
> **Automation Detection** 
> * Detects bots, crawlers, scanners and other recognizable malicious activity 
> 
> **Integration with AV Scanning for File Uploads** 
> * detects malicious files uploaded through the web application 
> 
> **Tracking Sensitive Data** 
> * Tracks Credit Card Usage and blocks leakages 
> 
> **Trojan Protection**
> * Detects access to Trojan horses 
> 
> **Identification of Application Defects** 
> * alerts on application misconfigurations 
> 
> **Error Detection and Hiding** 
> * Disguises error messages sent by the server

## Pre-Lab Work:  
 * Launch the `rocky` VM and make sure you have apache installed without errors
 * make sure you have an `index.html` file in `/var/www/html`

**Disable the Apache "Testing 123" sample page** 

It is good practice to disable sample web pages on web servers. The Apache sample page is loaded by the `welcome.conf` file.  

**To disable:**
* Rename `/etc/httpd/conf.d/welcome.conf` to something that does not end in `conf` so that Apache does not load it.
     * You can name it to anything else. If creativity is not peaking right now, you can rename it to /etc/httpd/conf.d/backUpOfWelcome

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d9bfe1b2-99e6-4528-a737-51c5fbe4ec0b)








