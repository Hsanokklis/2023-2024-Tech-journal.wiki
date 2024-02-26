# Pre-Lab Information 

### Client Input Validation: 

Client input validation helps to ensure that the data submitted by the client matches the requirements set forth in the various form controls. It is an initial check before the data is sent to the server. 

**Types of Data Validation** 

* `Data Type Check`

Confirms that the data entered has the correct data type. For example, a field might only accept numeric data. 

* `Code Check`

Ensures that a field is selected from a valid list of values or follows certain formatting rules. For example, it is easier to verify that a postal code is valid by checking it against a list of valid codes. 

* `Range Check` 

Will verify whether input fata falls within a predefined range. For example, latitude and longitude are commonly used in geographic data. A latitude value should be between -90 and 90, while a longitude value must be between -180 and 180. Any values outside of this range are invalid. 
 
*  `Format Check` 

Checks for predefined format. For example, date columns are stored in a fixed format like "YYYY-MM-DD". Data validation procedure that ensures dates are in the proper format. 

*  `Consistency Check` 

A type of logical check that confirms the data's been entered in a logically consistent way. An example is checking if the delivery data is after the shipping date for a parcel. 

*  `Uniqueness Check` 

Some data IDs or e-mail addresses are unique by nature. A database should likely have unique entries on these fields. A uniqueness check ensures that an item is not entered multiple times into a database. 



_Links:_ 
* _https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation_ 
* _https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation_

### Server Input Validation: 

Data validated by the client still has the potential to be compromised before it gets to the server. Implementing server-side validation adds another layer of security as it checks the data that is being sent from the client. 


_Link: https://docs.unqork.io/Content/O-Security/O01-Application_Security/O01104-Server-Side_Validation.htm_

# Lab

### Utilize the form1.php from previous contents by adding the JavaScript verification on fname field:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/46706528-5cf4-43aa-ae3a-c7c5f7d3072b)

### Try to enter first name as a less than 6 character string from Kali web browser:

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cde4cd08-0eb2-429e-a0a9-c23d8e8afbe8)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/001259b4-7c75-4b2d-919b-6e180719497b)


> TROUBLESHOOTING: I was not getting an error when submitting my form, so to test if my javascript was working I made a line above my variable to see if I could get an alert to pop up --> 
>  
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bbfa4a11-436e-4ead-a0fd-e3cd4d6d1938)
> 
> This worked --> 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fea77dd8-8cee-4b10-9323-b6f90083687c)
> 
> The problem was that I put an l instead of an I when typing in `document.getElementById("fname").value;`


### Start burp application and burp web browser

* Navigate to your form
* Once you see the form, before submitting, make sure that the Intercept is on
* Fill the First Name with a value that is more than 5 characters and Submit
* Find the fname value section captured in Burp and change it to a string that is less than 5 characters
* Click Forward and observe the web page in burp browser

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e1938efe-a6dc-42e7-9ca9-74a834482f2c)

**Burp successfully displaying my name in less than 5 characters**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/152f1469-a004-4fd9-ac43-7fb7a27d201e)


> TROUBLESHOOTING: When I attempted to forward the Burp Request to the browser it didn't work as it was suppose to. To fix this I found that my `form1action.php` form was incorrect and was using POST instead of GET. So I changed this in the file and it worked.
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2be44c15-c8f6-4def-a5cd-fa5622258dba)


### Edit the form1action.php

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/03e70f6d-55a1-4715-9c33-a52706ccb46d)

* repeat what was done in the burp application before 

**Burp browser displaying the new message**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/284160c9-2104-40ca-9585-da7e7cf9eac2)







