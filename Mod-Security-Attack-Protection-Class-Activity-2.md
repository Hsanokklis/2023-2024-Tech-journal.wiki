## Common Attack Type Protection

Now your web server is ready to protect against common attack types like XSS, SQL Injection, Protocol Violation, etc. as we have installed Core Rule and turned on Rule Engine. 

### XSS Attack

* Open a browser and request a **simulated** bad page from your server with the `<script>` tag at the end of the URL. Such as: 
    * http://192.168.1.20/??<script>XSS_Attack</script> 
* Monitor the modesec_audit.log in the `/var/log/httpd` folder 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/732cab34-e052-4103-a578-36c5630e1746)

* As you can see Mod Security blocks this request as it contains `<script>` tag which is the root of a XSS attack.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5bde368-0f82-4ce2-a5bd-dd129320d1a7)






> We will have to enable port 80 with mod_evasive because it cannot handle SSl (which is port 443)




