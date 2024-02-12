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

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0387bbe1-f9f1-4289-a932-a13e297712f3)

* `touch index.txt` (_CA uses this file to keep track of certs_)
* `echo 1000 > serial` (_used to assign serial #'s to certs_)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/277b141b-43d3-42fc-9a09-8edf9fe1ae38)

* `nano /usr/lib/ssl/openssl.cnf` (_The default configuration file for openssl in kali_)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d3b72657-0989-418a-8d3b-0c4db090cbc0)

## Create your CA's private key (describe the command arguments) 

`openssl genrsa -des3 -out private/cakey.pem 2048`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/71141b38-0deb-4b27-9ea1-2efeda0e5a36)

> pw: FurkanLilDude26

## Create your CA certificate (describe the command arguments)

* `openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem`

**`openssl`**

* This is the commnad-line tool for OpenSSL, which is an open-source implementation of the SSL and TLS protocols. OpenSSL provides cryptographic functions and utilities, including the generation of certificates and keys. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1b4753bc-439e-44ef-b5fd-6dae7d5563ca)

> Fill out the prompts + record your entries
> 
> Make sure to use Joyce310 as organization name, org unit name, and common name when prompted















