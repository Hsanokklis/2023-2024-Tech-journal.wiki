# Challenge 1 - Configure Apache

* Rocky is your web server
* Install Apache (httpd) and be able to browse to it from your kali web browser
   * `sudo yum install dhclient` 
   * Ip address: `10.0.17.102/24` 

### Deliverable 1: Submit screenshot of browser (from Kali) successfully showing your web page

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/84a26a99-e3b4-4c0d-b968-dfeea55dd504)

# Challenge 2 - Create CA & request Certificate from Web Server

In order to set up HTTPS, you will need a private key and a certificate (with public key) signed by a CA.

* Kali will be your CA. Rocky will be the web server
* Prepare the CA, create its private key, & then certificate.
   * Organization is "SEC260"
* On kali - `openssl ca -out websrv.crt -infiles websrv.csr`

### Deliverable 2: Submit screenshot of the web server terminal showing the successfully transfered .crt file

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a1854f56-50ab-4fbe-93bf-4b6b031506fa)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1c04161e-9fe8-4598-9c5e-d74c6707dfbf)

# Challenge 3 - Configure Apache for HTTPS

Using the private key you created and the signed .crt file, configure Apache to use HTTPS


### Deliverable 3: Submit screenshot of a browser showing successful https connection to your server (don't forget to include the URL part of your web browser for me to see the correct server IP address)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cbd2eaff-88fd-43a2-b5c6-35083e8e2cf7)

# Challenge 4 - Only allow HTTPS to your server

Configure your server to only accept HTTPS connections

### Deliverable 4: Submit a short description of what you did and screenshot proof

* go to `/etc/httpd/httpd.conf` 
* comment out `Listen 80` (port 80 is for http connections) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/740d4284-40c8-4960-8722-97e64c66674a)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e40a2d13-3fbc-4d93-bd4f-c9b92ff82729)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5856e6d9-6df9-4c40-8f07-e9ba5512162d)

https://docs.bmc.com/docs/TSInfrastructure11304/configuring-the-apache-web-server-to-accept-https-connection-only-937359378.html


 












