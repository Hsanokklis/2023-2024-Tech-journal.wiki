> Follow-up Lab to [IIS Security Assignment](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/IIS-Security-Assignment)
> 
> Using your IIS server VM from last session, implement 4 of the security controls you researched in your IIS homework assignment.


# $Acknowledgement$

As I was going through this lab, I realized that this version of IIS is v8.5. That means a lot of the security hardening implementations I tried didn't work, because they were for version 10. It was really hard finding some of the hardening methods for v8.5. You will see below I have a section for successful hardening methods and a section for unsuccessful hardening methods. 

# Successful Hardening 

## IP address restriction 

* Go to Server manager and install **IP and Domain Restrictions** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4d8f3eb2-a408-4a64-b61f-4cae7e785845)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7ac7e471-9f7f-4851-91bd-df1efe16ef0f)

### **`IP Address Restrictions`**

* I put a restriction on my workstation computer and not my VM to see if I could get it work.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0b3dd374-121b-4365-b3cb-8fda7603edca)


* Attempt to connect with workstation and it does not work!!!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/328c88ab-5b7b-4585-8bce-3a5de78f6e1c)

* Connect with VM and it works! 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9f6e1710-e7ff-4c0d-ac8e-057c1af01943)


## Request Filtering 

* In **Request Filtering** on the IIS Manager you can filter out certain request headers via the **URL** tab.
* In the image below I set it so that the if the string `<script>` was found in the URL header, access to the site would be blocked!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/983742b3-5917-42a7-9a02-887175e66209)

* Here is rule working! 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/306151da-46f8-4bad-ab05-cbe20f3ae628)


## Disable unnecessary services

Having more services then you need is an easy was to make your service vulnerable. One service in particular that you want to disable is FTP (File Transfer Protocol). FTP lacks encryption. That means that it transfers files in plaintext. It is best practice to set up your server without FTP. You can see below that FTP come disabled by default when installing IIS, but it's always important to check just in case.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0995726e-ec10-42d7-8983-211237a2a5b5)

## Secure `Web.config` 

`web.config` is your configuration file for the website. Malicious actors might try to access this file and change it or use it to exploit your site. It's best to disable access to it via directory browsing and also make it so that only authorized users have access to it. 

### `Use request filter`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1a666844-9be3-4d94-b6b9-757b50f234e4)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2a51ee28-8520-4484-af90-fff769965be1)

### `Set Permissions` 

* Within the `web.config` security tab in **properties**, I set it to deny all control to users. This is mostly for demonstration purposes, as if I had made an authorized user I could have specified that they should be able to access it. But I only have access to only account for this assignment so I can no longer access the config file in any capacity. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8f1799ad-2952-421f-9acc-b4cc07fd5894)

* You can see when I try to open the file, I can an **Access Denied** Message 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/796d8625-d1dc-4e4d-aed1-5571a0da47f6)


# Unsuccessful Hardening 

## Configuring authentication to an IIS website

* **Enable URL Authorization via Server Manager roles and features**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4e515b95-ee3a-4bff-8f4c-9ec9802023b0)

* **The default allows all users** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7cc260eb-27d2-4101-b438-109a486ef101)

* **Via the CMD I found that my user  is `net255` so I allowed only that user access** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3afc0f39-9655-4b26-9484-1ed0a1f236d0)

* **I got rid of the `Allow all users` rule** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7c4c3bd3-1237-4fbc-9c67-094163a88e97)

THIS DOES NOT WORK

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/76503b08-4c8c-44d8-a302-1e125cefcde9)

_In this context allowing just one user does not work since there is no authentication method like inputting credentials, so the system cannot tell who is connecting to the website and just blocks everyone. We have to keep anonymous authentication on because of this. A better way to verify users would be IP address filtering, because then the system can actually tell which machine is connecting to the site._


## Disable IIS Version 

* Here you can see when you load the website you are told what server you are using and the version. This can make it easier for malicious actors to exploit your server if they know what you are using. It is a good practice to disable this.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/948125a1-6b32-4be3-b671-f3cdce9fac9b)

### Download URL Rewrite 

* You can get it from the microsoft store --> https://www.iis.net/downloads/microsoft/url-rewrite 
* Once you install and run it, you should see an option for it pop up in the IIS Manager 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/233679b3-b935-40bb-bd33-4841c4e82c88)

### Add an outbound rule 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8f269f0e-1831-4540-80c2-56ea594fd3c6)

_I attempted using URL rewrite for this and I made an outbound rule that would overwrite the **Server** value in the response header_

### Use HTTP Response Headers

* For this section I attempted to make the **Server** value that you can see in the HTTP response header to be blank when loaded.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9b49d6e3-25eb-4651-84ba-8406d593e275)


*** 

## Secure your cookies

* In the `head` tag of your `sec260.html` file I added some javascript to make a cookie whenever I loaded the website. 

````
cookies.html
<html> 
<head> 
<script> 
document.cookie = "username=Ur mom";
</script>
</head>
<body> 

</body> 
</html>
````

Link: https://www.w3schools.com/js/js_cookies.asp

### Successful creation of cookie!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d79d11ea-44cb-46e1-9cd7-336449d738d0)


### Secure cookie script

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6b170124-c71d-4e28-b002-a47d4470b752)

I added a line of code in the configuration file to have it so that the browser only stores cookies when the user is browsing on HTTPS. Adding this line didn't work. Mostly because I think its for IIS version 10 and mine is version 8.5. When I added the line to the config file, I was not able to access the website with an error message saying "Config file is not correctly configured". 


