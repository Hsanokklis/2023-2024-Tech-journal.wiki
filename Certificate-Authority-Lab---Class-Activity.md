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
> GET RID OF THE PERIOD IN FRONT 

## Create your CA's private key

`openssl genrsa -des3 -out private/cakey.pem 2048`

This command generates a 2048-bit RSA private key and encrypts it using the triple DES algorithm. The private key is saved in a file named `cakey.pem` located in the `private` directory. 


**`openssl`**

* This is the command-line tool for OpenSSL, which is an open-source implementation of the SSL and TLS protocols. OpenSSL provides cryptographic functions and utilities, including the generation of certificates and keys. 

**`genrsa`** 
* Used for generating RSA private keys 

**`-des3`** 
* Specifies that the private key should be encrypted using Triple DES algorithm 

**`-out private/cakey.pem`** 
* The path where the output file of the private key will be saved. 

**`2048`** 
* Specifies the length of the RSA key to be generated in bits, ie a 2048-bit RSA key will be generated. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/71141b38-0deb-4b27-9ea1-2efeda0e5a36)

> pw: FurkanLilDude26

## Create your CA certificate 

* `openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem`

This command generated a self-signed X509 certificate with the validity period of 365 using a private key located at `private/cakey.pem`, and saves the generated certificate in a file named `cacert.pem`

**`openssl`**

* This is the command-line tool for OpenSSL, which is an open-source implementation of the SSL and TLS protocols. OpenSSL provides cryptographic functions and utilities, including the generation of certificates and keys. 

**`req`** 
* subcommand of OpenSSL used for generating certificate requests and self-signed certificates, it stands for **request**. 

**`-new`** 
* This option specifies that a new certificate should be generated

**`-x509`** 
* Tells OpenSSL to create a self-signed certificate rather than a certificate signing request(CSR). X509 is a standard that defines the format of public key certificates. 

**`-days 365`** 
* Validity period of the certificate is being generated in days and this one will be valid for 365 days. 

**`-key private/cakey.pem`**
* Specifies the path to the private key file `cakey.pem`

**`-out cacert.pem`** 
* Where the output file will be saved, ie it will be saved to `cacert.pem`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/eac87b12-56a3-4b74-9e17-2eec3bea5427)

> Fill out the prompts + record your entries
> 
> Make sure to use Joyce310 as organization name, org unit name, and common name when prompted

## Create the certificate request on your web server

> Using the Rocky VM 

**Generate a private key for the web server and a certificate request file** 

* `openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr` 
   * Do not need the 'extra' attributes
   * Pw: FurkanLilDude26

This command generates a new RSA key pair with a key length of 2048 bits. The private key is saved in a file named `websrv.key` and a corresponding certificate signing request (CSR) is saved in a file named `websrv.csr`

**`openssl`**

* This is the command-line tool for OpenSSL, which is an open-source implementation of the SSL and TLS protocols. OpenSSL provides cryptographic functions and utilities, including the generation of certificates and keys. 

**`req`** 
* subcommand of OpenSSL used for generating certificate requests and self-signed certificates, it stands for **request**. 

**`-newkey rsa:2048`** 
* specifies that a new key pair should be generated with the RSA algorithm with a key length of 2048 bits. 

**`-keyout websrv.key`** 
* specifies the path to the output file where the generated private key will be saved. In this case it will be saved to the file `websrv.key` 

**`-out websrv.csr`** 
* Specifies the path to the output file where the generated certificate signing request will be saved. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0a9344d1-85a9-4af4-afc1-ef53ab168eae)

### SCP the CSR file to the Certificate Authority

> Secure Copy (SCP): 
> * `Scp` allows files to be copied to, from or between different hosts. It uses `ssh` for data transfer and provides the same authentication and same level of security as `ssh`. 
> 
> https://www.hypexr.org/linux_scp_help.php

* `scp websrv.csr champuser@10.0.17.36:`/` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/48a9d5be-8c5f-4725-8241-e959d7d8aa9a)

* once the file is copied to kali, move it to the `/ca` directory 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/849afabe-5979-428a-82fa-bcf7d3705b22)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/19df7532-4aa4-4784-a94a-0899506000f5)

## Sign the certificate on the Certificate Authority

**On the Certificate Authority Server** 

`openssl ca -out websrv.crt -infiles websrv.csr`

This command tells OpenSSL's CA subcommand to sign the certificate signing request (CSR) contained in the file `websrv.csr` and save the resulting signed certificate in a file named `websrv.crt` 

**`openssl`**
* Command-line tool for OpenSSL 

**`ca`** 
* openSSL uses this for performing CA operations. 

**`-out websrv.crt`** 
* specifies the path the signed certificate will be saved to 

**`-infiles websrv.csr`**
* specifies the path to the input file containing the certificate signing request (CSR) that needs to be signed. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c1b0cb4e-1bed-4c62-863b-21ea913fa1aa)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b70f5077-04a9-4464-a26e-0aa7b1c17e6f)

## SCP `websrv.crt` back to the web server

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1feb84b9-7143-4cfa-91aa-41ebdd2f7cce)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a269c142-6657-4ae3-8510-363b9d5f194b)



































