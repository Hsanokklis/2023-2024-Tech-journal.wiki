## Common Attack Type Protection

Now your web server is ready to protect against common attack types like XSS, SQL Injection, Protocol Violation, etc. as we have installed Core Rule and turned on Rule Engine. 

### XSS Attack

* Open a browser and request a **simulated** bad page from your server with the `<script>` tag at the end of the URL. Such as: 
    * http://192.168.1.20/??<script>XSS_Attack</script> 
* Monitor the modesec_audit.log in the `/var/log/httpd` folder 
* As you can see Mod Security blocks this request as it contains `<script>` tag which is the root of a XSS attack.






> We will have to enable port 80 with mod_evasive because it cannot handle SSl (which is port 443)




