> For this lab we will be using this website: https://google-gruyere.appspot.com/#0__hackers 
> 
> Go here to start: https://google-gruyere.appspot.com/start
> 
> _If stuck on characters, there are plenty of ASCII tables & HTML URL Encoding References online._ 

## Setup 

> When traversing through these challeneges there are a few methods that you will need to know. 
> * **Black box hacking** 
>    * finding security bugs by experimenting with the application and manipulating input fields and URL parameters, trying to cause application errors, and looking at the HTTP requests and responses to guess server behavior. 
     * You do not have access to the source code, although understanding how to view source and being able to view http headers (as you can in Chrome or LiveHTTPHeaders for Firefox) is valuable
> 
> * **White-box hacking** 
>    * you have access to the source code and can use automated or manual analysis to identify bugs

**About the code** 

[here is the code](https://google-gruyere.appspot.com/code/?gruyere.py)

* `gruyere.py` is the main Gruyere web server 
* `data.py` stores the default data in the database (there is an admin account and 2 default users) 
* `gtl.py` is the Gruyere template language 
* `sanitize.py` is the Gruyere module used for sanitizing HTML to protect the application from security holes
* `resources/..` holds all template files, images, CSS, etc. 

**Features and Technologies** 
* HTML in Snippets: Users can include a limited subset of HTML in their snippets.
* File upload: Users can upload files to the server, e.g., to include pictures in their snippets.
* Web administration: System administrators can manage the system using a web interface.
* New accounts: Users can create their own accounts.
* Template language: Gruyere Template Language(GTL) is a new language that makes writing web pages easy as the templates connect directly to the database. Documentation for GTL can be found in [gruyere/gtl.py](https://google-gruyere.appspot.com/code/?gtl.py).
* AJAX: Gruyere uses AJAX to implement refresh on the home and snippets page. You should ignore the AJAX parts of Gruyere except for the challenges that specifically tell you to focus on AJAX.


**Get to know the features of the site** 

* View another's users snippets by following the "All snippets" link on the main page and check out what they have their homepage set to 
* Sign up for an account yourself 
* Fill in account profile 
* Create a snippet 
* Upload a file to your account


# Challenge 1: XSS

> On the right side of the Codelab page, you will find links to challenges.  To further understand XSS techniques, complete the following 3 challenges:
> * Reflected XSS
> * Stored XSS
> * Stored XSS via HTML Attribute

## File Upload XSS  

### Challenge: Can you upload a file that allows you to execute arbitrary script on the `google-gruyere.appspot.com` domain

### Method: 

My first attempt included making an HTML file in order to execute an arbitrary script. To do this I went into the command line and made a file called `yummy.txt`. I then made the script below and change the file name to `yummy.html` with the command `ren yummy.txt yummy.html`. When I uploaded the file to the website, it spit out a link and when I went to the link it popped up with my alert! 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/be237574-c846-4ccf-9c6b-e1ea484f5126)

Here is the link and the pop up!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/15ea70af-ce51-472d-9b5e-b9999dc2eb0f)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5982a263-bfe7-4c4f-9355-fcb4c16381e1)


My second attempted was with a message instead of a number. In order to do this I changed my script slightly to just incorporate the message within quotation marks as you can see below.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a9d2e55a-3ff1-46ed-8390-fb5fc9221ec2)

I ran into an issue in which my browser wasn't loading the new message, it kept loading the old `alert(1)` so I just opened another browser and input the link and the message worked. I could have also refreshed my browsers cookies if I wanted to. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2d924315-239e-4a55-bc75-b0720621d16c)


### Tips: 
* Use `ren` to rename files in windows, ie `ren cheese.txt cheese.html` 
* an `arbitrary script` or `arbitrary code execution` is something that allows executing code without permission. 

## Reflected XSS

### Challenge:  Find a reflected XSS attack. What we want is a URL that when clicked on will execute a script.

> There's an interesting problem here. Some browsers have built-in protection against reflected XSS attacks. There are also browser extensions like NoScript that provide some protection. If you're using one of those browsers or extensions, you may need to use a different browser or temporarily disable the extension to execute these attacks.


### Method: 

* In the URL I put `<script>alert(1)</script>` and it worked! 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/763e3c2f-aa8e-4440-a5c8-e9e4b964de22)



### Tips: 





 


# Challenge 2: XSRF 

# Challenge 3: Information Disclosure by Path Traversal

# Challenge 4: Data Tampering by Path Traversal 



