> Virtual Hosts - Allow multiple websites to run on one Apache Server (and use 1 IP address)

## Set up Apache for Virtual Hosts

* Start ROCKY 
* Take note of IP address (10.0.17.23) 
* Create vhosts webroot `/var/www/vhosts` as a directory
* Create the root for your first virtual host site 
   * Create directory /var/www/vhosts/sanokklis.com/html 
   * Create a simple file with `Hello for your sanokklis.com` as the index.html file in that directory (/var/www/vhosts/sanokklis.com/html/index.html 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a61cba93-17da-44b5-aec0-e092572a8cd0)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7672e6b9-6fad-4900-9030-e99db510a6f7)


## Create Apache Configuration file for Virtual host

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0d303eaa-f326-4ee7-8448-581eb9d92121)


> TROUBLESHOOTING:I wasn't able to restart my apache server, and I kept getting an error saying "code=exited". I found a command to check the Apache configuration files ---> `apachectl configtest`
> 
> 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9ebc949c-6193-46d7-8855-355e154e3d0c)



