> ### Lab Specifications
> We are using `rocky` for this lab
> 
> HTML Color codes: https://www.html-color-codes.info/color-names/

## **HTTPD on CentOS**

**Check for Connection**

Type `ip addr` to see if you have an IP - write down IP for later. `ping -c1 google.com` for good measure.

* IP address: 10.0.17.23/24

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/53a55bda-6581-4329-a8d2-aa2855b7c123)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/43756dac-605a-4eff-b033-71b19a891958)

**Set-up Apache/HTTPD**

* Install Apache/httpd with: `yum install -y httpd`
* You need to allow http through the firewall: `firewall-cmd --permanent --add-port=80/tcp`
* Reload firewall config: `firewall-cmd --reload`
*  Verify that firewall is open: `firewall-cmd --query-port=80/tcp` (should report "yes")
* Start the httpd service: `systemctl start httpd`
 Let's check the current Apache status: `systemctl status httpd`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ce33db42-16db-492d-8fe2-a36fba98603c)

**Testing your server**

* On the web server, let's curl it: `curl http://Your_IP_Here | grep "Test Page"`   \

* Start your Kali VM
* Open a web browser
* Navigate to URL "[http://Your_IP_Here"Links to an external site.](http://your_ip_here"/) 

### Deliverable-1: Submit Screen Capture of curl's command's output

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0bab8c94-ac04-4a90-8091-db3565c0295e)

### Deliverable-2: Submit screen capture of Apache Test Page

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bda98e9e-b7d5-4eef-a21e-b1c3de444027)

**Basic HTML Page**

* Go to "/var/www/html" as root in Rocky

_This is the default root directory of the web server, which you will use frequently!_

* Use vi to create a file called index.html. Also once done, you'll need save the file before anything html can be seen!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/704d4152-4723-4b48-81d6-ea44c2e9d643)

### Deliverable-3: Screenshot of a browser rendering your web page

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9f112431-827d-4187-8298-0cf9b681bf6f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/135cbd1f-44ca-4a1e-8f32-7ab729d1c8d6)

_all the elements are in a marquee tag, so they move across the screen in different directions_


**Adding PHP**

*  Install PHP with: `yum install php php-common php-cli php-curl`
* Test PHP: `php -v`
* Restart httpd: `systemctl restart httpd`
* Testing httpd: `systemctl status httpd`
* Edit `index.html` with the following content:

```
<?php

     echo("<p>Some server side code here</p> <br>"); 
    // Variables start with $
    $var1 = "Your Name";
    $var2 = "First Page";

?>

<html>
 <head>
   <title>
       <?php  echo $var2;  ?>
   </title>
 </head>
 <body>
   First Page of <?php echo $var1;  ?>
 </body>
</html>
```

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ee54360f-4eaf-49f6-9f55-14b7456d700c)


* Changing the extension:  `mv index.html index.php`

### Deliverable-4: Screenshot of a browser rendering your web page with PHP added

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/26078b00-3cf1-4d71-be07-ef83ba81ac7b)

**Personalizing Your Page**

Resource: https://www.w3schools.com/html/

### Deliverable-5: Screenshot of a browser rendering your personalized web page

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ae730fb0-0186-47f0-84c8-c6329a2d0a38)































 


