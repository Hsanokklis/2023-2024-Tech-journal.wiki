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

If any of the above conditions are met, a 403 response is sent and the IP address is logged. Optionally, an email notification can be sent to the server owner or a system command can be run to block the IP address.

## Installing mod_evasive

In this section, we will be installing the packages required for `mod_evasive` to function and finally install `mod_evasive`.

First, we need to install the **EPEL (Extra Packages for Enterprise Linux)**. EPEL is a Fedora Special Interest Group that creates, maintains, and manages a high quality set of open source add-on software packages for Enterprise Linux. Run the following command to install and enable the EPEL raven repository on your server

* `sudo dnf install https://pkgs.dyn.su/el8/base/x86_64/raven-release-1.0-1.el8.noarch.rpm`
* Now we are ready for the mod_evasive module. Run the following command to enable it:
    * `sudo dnf --enablerepo=raven-extras install mod_evasive`










