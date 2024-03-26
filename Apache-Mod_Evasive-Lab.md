> ## Pre-Lab Work 
> If you have not done so already - Remove the "123 Testing Page" from your web server
> * edit the file name /etc/httpd/conf.d/welcome.conf 
> * make sure that you have a file called `index.html` in `/var/www/html` 
> * restart httpd 
> * make sure you can access your web server. 


## Introduction 

The mod_evasive Apache module, formerly known as mod_dosevasive, helps protect against DoS, DDoS (Distributed Denial of Service), and brute force attacks on the Apache web server. It can provide evasive action during attacks and report abuses via email and syslog facilities. The module works by creating an internal dynamic table of IP addresses and URIs as well as denying any single IP address from any of the following:

* Requesting the same page more than a few times per second
* Making more than 50 concurrent requests on the same child per second
* Making any requests while temporarily blocklisted



