## Preparation 

### Disable mod_security 

* `/etc/httpd/conf.d`
* comment out the following in the `mod_security.conf` file: 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d25f2acd-b924-49e4-9361-b2626576962b)

* `systemctl restart httpd` 

## Check to make sure its disabled 

* Type this into the URL and make sure it's no longer **Forbidden** 
   * `http://10.0.17.102/??<script>XSS Attack</script>` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/82ece9db-06f8-433d-83d9-fb79d02a38d5)


## Install PHP (if you haven't already)

* `yum install php php-common php-cli php-curl` 
* Test PHP 
   * `php-v` 
* create a `index.php` file

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d46381ae-3aea-4cbc-9267-057049890f97)

* test to see that it's working 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5691557c-8586-410b-9c0a-9e1b68937fac)

## PHP Shell

* You should already know how to receive GET parameters with PHP from input filtering lab.
* In PHP, system() function will run system commands within the ( ) e.g

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3c2add52-ad10-4887-bf57-a6483accc947)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9f348c46-408c-44ed-846c-7fa174cd623c)

* Try executing `cat /etc/passwd` 
   * Once you send the request the `%20` will disappear from the URL

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/34e6ca19-c686-4671-b182-7428ecf4c526)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4577f762-8e37-4a1a-9b02-5eec71c0c251)


> In URL `%20` means space
> 
> https://www.w3schools.com/tags/ref_urlencode.ASP#:~:text=URL%20encoding%20replaces%20unsafe%20ASCII,(%2B)%20sign%20or%20with%20%20.

### trying with `hostname`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06f8d1ce-0ddf-44f1-9321-432261beca1a)

### trying with `ls`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a27eb65a-20d4-4336-b093-510a4fc58110)

##  PHP Shell by Sending the Function as Parameter

Scanning tools may look for php files with common functions like `system()` and `exec()`. However, it is possible to use GET and POST parameters to send the php functions as well as the system commands.

### Create a web shell that only has the letters GET in the script. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d055bfaf-3b9c-45f5-8439-03acb936ac23)

The output in the browser will be the same as the before, except we are making `system` a variable instead of using the command, so we have to specify the system variable will in fact be `system` in the URL. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5fa40605-cdac-4192-8fcf-fa12e7b8bb4d)



> **Hints:** 
> 
> * Collect both the php function (e.g. system) and the system command (e.g. /etc/passwd) as two different GET parameters. In other words. The function name 'system' will be passed as a parameter.
> * Use "&" to join multiple GET parameters  (http://www.test.com/test.php?firstname=cyber&lastname=duck)

















