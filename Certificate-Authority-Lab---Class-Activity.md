> ## Lab Information: 
> For this lab, you are going to configure a Certificate Authority using OpenSSL.  You will then request a certificate from a separate web server - and use your CA to issue that certificate.
>
> The basic commands are included below.  Pay attention to the file paths as your OS has specific locations it uses by default for [PKILinks to an external site.](https://en.wikipedia.org/wiki/Public_key_infrastructure) related files.
> 
> Decode the OpenSSL commands and describe the command arguments: 
> * Create a functioning CA and issue a certificate for a web server
So using 2 VMs total: one a Web Server (make sure it's on default port 80), and another a Cert Authority.

## Create the Certificate Authority 

> Using the kali VM 

**Choose a directory to store all keys and cirtificates** 
* `mkdir /root/ca`
* `cd /root/ca` 

**Create directories `certs`, `crl`, `newcerts` and `private`**
* `mkdir certs crl newcerts private` 
* `touch index.txt` (_CA uses this file to keep track of certs_)
* `echo 1000 > serial` (_used to assign serial #'s to certs_)
* `nano /usr/lib/ssl/openssl.cnf` (_The default configuration file for openssl in kali_)






