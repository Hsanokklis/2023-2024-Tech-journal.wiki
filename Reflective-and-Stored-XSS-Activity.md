### The website [https://xss-game.appspot.com/Links to an external site.](https://xss-game.appspot.com/) has some interesting XSS challenges.

To start to get familiar with simple XSS methods, do the first 2 levels of the game.

* Level 1 covers **Reflective XSS**
* Level 2 covers **Stored XSS**

> Follow the hints and see if you can trigger the "pop-up"

## Level 1: Hello, world of XSS

This level demonstrates a common cause of cross-site scripting where user input is directly included in the page without proper escaping.

### Method 

* `<script>alert(1)</script>`
  * I executed this into the query box and was able to get the script to pop up!
* `?query=<script>alert(1)</script>`
  * This is what popped into the URL 
  
![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/93819e0c-a32c-425b-9714-3d7baa0ff917)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fb5c6f39-d36a-4db3-b3b1-f0012d72fe9d)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/34df74c2-c874-4307-b65d-5f0efb518524)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/84b205a6-b371-4481-ab44-cfc8dd9998f2)

### Tips

* When making an alert with text you have to put them in "" so that it is processed as a string 

**Links used:** 

* https://brightsec.com/blog/cross-site-scripting-xss/

## Level 2: Persistence is key

Web applications often keep user data in server-side and, increasingly, client-side databases and later display it to users. No matter where such user-controlled data comes from, it should be handled carefully. This level shows how easily XSS bugs can be introduced in complex apps.

### Method 

* `<img src=“NoFile.gif” onerror=alert("soup!")>`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e5ea9a67-21ed-4e17-9d47-01921239ca5c)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0aaf1e20-0b68-46d0-a163-16cd39cd3fa6)

### Tips
* The reason that you are not able to just do <script></script> in this section is that the simplest forms of blocking of XXS


