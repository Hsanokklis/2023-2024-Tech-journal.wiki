## Common Attack Type Protection

Now your web server is ready to protect against common attack types like XSS, SQL Injection, Protocol Violation, etc. as we have installed Core Rule and turned on Rule Engine. 

### XSS Attack

* Open a browser and request a **simulated** bad page from your server with the `<script>` tag at the end of the URL. Such as: 
    * http://192.168.1.20/??<script>XSS_Attack</script> 
* Monitor the modesec_audit.log in the `/var/log/httpd` folder 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/93257b67-0d36-4cf5-b75e-05d301a507ad)

* As you can see Mod Security blocks this request as it contains `<script>` tag which is the root of a XSS attack.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5bde368-0f82-4ce2-a5bd-dd129320d1a7)

### Directory Traversal Attack:

Directory traversal attacks can create a lot of damage by accessing system related files that should not be available to web users. For example /etc/passwd, .htaccess, etc.

* Open a browser and attempt a simulated directory traversal using a URL like the one below.
   * `http://server-ip/?../../boot`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3d7530cf-4e30-4b29-9faa-2448ab4691c9)
*  Monitor the modsec_audit.log in the /var/log/httpd folder

> I had issues with viewing the full logs in nano, so I went in the nano configuarion file and made it so that the lines wrapped and that each  line has line numbers. 
> 
> * `nano ~/.nanorc`
>    * It won't have anything in the file 
> * add `set softwrap` and `set linenumbers` to the nano file
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b441b189-7b1c-4914-993a-783f6b9438e5)




> We will have to enable port 80 with mod_evasive because it cannot handle SSl (which is port 443)




