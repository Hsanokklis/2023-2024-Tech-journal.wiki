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

/etc/httpd/conf.d

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0d303eaa-f326-4ee7-8448-581eb9d92121)


> TROUBLESHOOTING: I wasn't able to restart my apache server, and I kept getting an error saying "code=exited". I found a command to check the Apache configuration files ---> `apachectl configtest`
> 
> When I ran this command I was prompted with syntax errors in my configuration file that I just set up, and was able to fix those and get apache running. My big error was that I didn't put a space between the first `virtual host` and `*80` 

## Set up Second Virtual Host

Repeat the step above and set up a second virtual host using first name instead of last name. 

**`hannelore.com` Directory set up**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2c845e95-4e0a-4070-b4f8-d39145697821)

**editing `/etc/hosts` in kali**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e4ef591b-ec51-47d9-8a76-c2c2668f6091)

### **Telnet sanokklis.com**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9d102b55-afd1-4d17-9b84-6f89e35e980d)

### Telnet hannelore.com

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/53484c6f-6002-48e6-a3c6-48d476f8f6e6)

### Browser Domain search for sanokklis.com

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/821c1ac1-dbed-4b3f-b2c5-f7cafd743d2a)

### Browser Domain search for hannelore.com

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8b9d746b-8b17-44c5-b796-d00da0aad7ee)


# come back later

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8ca2f776-69b8-45b9-a884-8c8d1dfa2eac)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b26f663b-5d47-4966-9210-4981bdc8a918)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a410d7e2-70d4-4e21-ab98-052f0ea97dd3)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4348c14f-0701-442b-a297-7523cb95420e)









