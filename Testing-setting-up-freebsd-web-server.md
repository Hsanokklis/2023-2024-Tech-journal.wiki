## LOOKIE HERE

**everywhere that is says museadmin.my.id will be web.stitch.local**

Links used: 

https://www.howtoforge.com/how-to-install-freebsd-120-on-zfs/

Install Wordpress on Freebsd: https://musaamin.web.id/install-wordpress-with-apache-lets-encrypt-ssl-on-freebsd/

How to Install Apache, MySQL, PHP and PHPMyAdmin on FreeBSD: https://www.zenarmor.com/docs/freebsd-tutorials/how-to-install-apache-mysql-php-and-phpmyadmin-on-freebsd#:~:text=You%20may%20easily%20install%20FAMP,Install%20PHP

Add user to the wheel group: https://www.cyberciti.biz/faq/howto-freebsd-add-a-user-to-wheel-group/

*** 

### Setup and Configure Free BSD

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/59069e92-debf-4000-aeeb-8601886ab8b2)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5489f317-eb08-4041-9541-0ecb2a7354ac)

> Install vs Live CD 
> * Live CD is like a sample, you test it out before you actually do it and make changes to your hard drive.

### **`set default keyboard`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4adaae1b-d128-4435-b7fe-e8c4d2cddaf5)

### **`Set hostname`**

`fbsd-stitch`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b6af4750-4d92-4628-a35c-a6d17cf8c2af)

### **`Select distribution`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cc7f5d40-84cd-452f-85ea-42180afb5cf5)

### **`Configure Network adapter`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f53cda1a-c8c3-4894-b81e-81cc7c04f87a)

### **`DNS Configuration`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/adbf77e0-8a35-4778-9c69-75b71eda9f67)

### **`Partitioning`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ae37f034-1e36-481d-a39f-9945b13aa18f)

### **`ZFS Configuration`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6a8ecbd5-25fd-4fb5-9f73-331587255621)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8d9d4f03-9160-477b-b3d3-7a20d61e687f)

password: `lilo-stitch` 

*** 

# Install Wordpress on Free BSD

### Apache 

`pkg install apache24`

`sysrc apache24_enable="YES"`

`service apache24 start`

**add stitch user to the wheel group**

> In order to ssh to the computer via my windows terminal I had to make the stitch user a root user since I could not ssh with the root account. 
>
> `pw group mod wheel -m stitch`
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/32d3252c-1575-4c0e-a738-127078fcf1f9)
> 

**Run `http://10.0.1.206` to test if the Apache web server is running** 

### Configure VirtualHost for domain museadmin.my.id 

**Create a folder for the document root** 
* `mkdir -p /var/www/museadmin.my.id` 
* `echo "hello world" > /var/www/museadmin.my.id/index.html`

**Create a folder to store virtual host configuration files** 
* `mkdir /usr/local/etc/apache24/vhosts`

**Create a folder for Apache logs** 
* `mkdir /var/log/apache`

> Install nano via `pkg install nano`	

**Create a virtual host configuration file.**
* `nano /usr/local/etc/apache24/vhosts/museadmin.my.id.conf`

**Fill in the virtual hosts configuration file.**

````
<VirtualHost *:80>
    DocumentRoot /var/www/museadmin.my.id
    ServerName _
    # ServerAlias www.museadmin.my.id
    ErrorLog /var/log/apache/museadmin.my.id_error.log
    CustomLog  /var/log/apache/museadmin.my.id_access.log common
    <Directory /var/www/musaamin.my.id>
        Order allow,deny
        Allow from all
        Require all granted
        AllowOverride All
    </Directory>
</VirtualHost> 
````

`museadmin.my.id` will change to `web.stitch.local`

**Open the Apache configuration file** 
* `nano /usr/local/etc/apache24/httpd.conf`


**Enable the `ServerName` option and enter the server IP address.**
* `ServerName 10.0.1.206` (this will be configured with a static IP) 

**Add include vhosts at the bottom of configuration file** 
* `Include etc/apache24/vhosts/*.conf`

**Check for configuration errors**
* `apachectl -t` 
* if there is no mistake it will say `Syntax OK` 

**Restart Apache**
* `service apache24 restart`

_Browse http://museadmin.my.id it will be `http://web.stitch.local` in the real one_ 


### Install MySQL 

* `pkg install mysql80-server`
* `sysrc mysql_enable="YES"`
* `service  mysql-server start`
* `service  mysql-server status`
   * if it works, it should be say `mysql is running ____`
* `mysql_secure_installation`
* `mysql -u root -p`

### Install PHP 

* `pkg install php82 mod_php82 php82-mysqli php82-mbstring php82-pecl-mcrypt php82-zlib php74-curl php82-opcache php82-xml php82-gd php82-zip`

* `nano /usr/local/etc/apache24/Includes/php.conf`
* Fill in the conf file with the code below ---> 

```` 
<IfModule dir_module>
	DirectoryIndex index.php index.html
	<FilesMatch "\.php$">
		SetHandler application/x-httpd-php
	</FilesMatch>
	<FilesMatch "\.phps$">
		SetHandler application/x-httpd-php-source
	</FilesMatch>
</IfModule>	

````
* `touch php.ini`
* `cp /usr/local/etc/php.ini-production /usr/local/etc/php.ini-production.default`
* `ln -s /usr/local/etc/php.ini-production /usr/local/etc/php.ini`
* `service apache24 restart`

* `touch info.php`
* `echo "<?php phpinfo(); ?>" > /var/www/museadamin.my.id/info.php`

_Make sure this works at http://museadmin.my.id/info.php_ 


### Install MariaDB

* `pkg install mariadb105-server mariadb105-client`

**Activate and run the MariaDB service**
* `sysrc mysql_enable="YES"`
* `service mysql-server start`
* `mysql_secure_installation`
			
![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0256936b-180a-4ae7-a207-b5b67b6c74e5)

**Login to MariaDB** 

* `mysql -u root -p` _(set the password during mysql_secure_installation)_

````
CREATE DATABASE musaamin;
CREATE USER 'musaamin'@localhost IDENTIFIED BY 'rahasia';
GRANT ALL PRIVILEGES ON musaamin.* TO 'musaamin'@'localhost';
FLUSH PRIVILEGES;
exit
````

_IDENTIFIED BY means the password_

### Install WordPress 

> `pkg wget install`

* `wget https://wordpress.org/latest.tar.gz -O wordpress.tar.gz`
* `tar xzvf wordpress.tar.gz`

**Copy the contents of the wordpress folder to the document root**
* `cp -Rfv wordpress/* /var/www/museadmin.my.id	

**Change ownership**
* `chown -R www:www /var/www/museadmin.my.id`

**Delete the index.html and info.php files created earlier**

* `rm -f /var/www/musaamin.my.id/info.php`
* `rm -f /var/www/musaamin.my.id/index.html`

**Browse to http://musaamin.my.id to install WordPress**

* Continue 
* Let's Go! 
* Enter the credentials made in MariaDB: 
   * database name 
   * username 
   * password	
* Database Host = 127.0.0.1 (submit)
* Run the installation
* Enter the site title, password, and email ---> Install WordPress 
* Browse https://museadmin.my.id and login to the dashboard


















	






















	



















	




























# NOTES

**Go into root with `su -l`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1b915747-ad3b-4385-88e0-cc828d1e6e4f)


`mysql -u root -p` to specify that it needs a password.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/25f2eff1-d860-4d7b-a124-89e90b408c9c)

`pkg install wget`
`pkg install nano` 

Installing PHP stuff 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bdf3c484-81df-4ae9-83bf-a48e2cacd357)










	







