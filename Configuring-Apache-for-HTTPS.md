> For this lab - you will use the certificate file you created to set up HTTPS on your web server.


## Setting up Certificate and Key on web Web Server

> On Rocky (Centos)

**On your CentOS Web Server - make sure to copy the files into the following locations:** 

* Web Server certificate: `/etc/pki/tls/certs`
* Web server private key: `/etc/pki/tls/private`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4680b7de-1e8b-4115-bd99-77bb6684ce5a)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/181c066f-3916-4f28-b590-c6a9e329a678)

**Install mod-ssl for Apache** 

* `yum -y install mod_ssl`

**Update /etc/httpd/conf.d/ssl.conf**

* Find SSLCertificateFile and make sure the path and filename match your certificate file

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7af14711-40ce-4bf0-b2d8-1d68560c012d)

* Find SSLCertificateKeyFile and make sure the path and filename match your key file

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2dc0bbe1-bf88-4c1f-8eef-2b609beefa15)

**Update firewall to allow port 443 - reload firewall** 

* `firewall-cmd --permanent --add-port=443/tcp`
* `firewall-cmd --reload`
* `firewall-cmd --list-all`

**Restart httpd**

* systemctl restart httpd

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8edd7e71-de62-4381-9590-86defcc0b443)

**Browse to your server using HTTPS - You should have success** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b20c89be-28aa-439c-a575-a87e190a65cf)

> You will see above that I was able to browse to my website using HTTPS but the browser still does not trust it so that is why it is crossed out. 








