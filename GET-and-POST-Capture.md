> we will be using Rocky for this lab  

**`Navigate to /var/www/html`**

### Create a page called form1.php

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/95f0bee7-f084-4a29-979d-009e77e8f50a)

### Test the form in the browser

> Do not submit it yet, We did not create the page that would capture the form submit.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/08adcb2b-5c49-42c3-bb24-e1bf7a07c850)

### Create another form called form1action.php

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d934d64a-9e39-4832-9653-78cf26ea66b7)

### Open Burpsuite in `Kali`
![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/96291933-6fd4-4b92-999f-611b52f224b0)

* `Temporary project` 
* `Use burp defaults`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f9848975-13b3-4c5a-9adc-6b1176013005)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a636f5cb-d842-4639-8d2f-0b5099c0c8e9)

* `go to proxy --> Open Browser` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/87a31d5a-913b-45b0-a65c-20deab067fa3)

* Navigate to your `form1.php` in Burp Browser 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/db6764b9-f122-4007-bda0-74f0d08fa1c8)

* Fill and submit the form 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/234ca0b5-cbfd-4488-8f11-6dc3d8f9fd10)

 ### Go back to burp application and find the packet that have your name and last name submitted as GET request.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8389be7f-c9d1-4daf-a258-06c0cd29d0ad)

## Deliverable-1: Screenshot of browser's GET request with the parameters shown in burp application

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9fbd8432-e744-4456-92d6-eb073c1266de)

## Deliverable-2:  Screenshot of server's response

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c7e8ab26-8946-4e4a-a1fc-565416400569)

* Now alter your code and change the delivery method to POST in your form. Also receive the data with POST in form1action.php

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/49dea675-1a19-4b6d-a1ec-e7dda92b9ca0)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a1b6e3dd-b1b1-4805-ae08-82d96b7bdf6b)

* Utilize burp application and browser to repeat the the steps 10-12 for POST method. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b1bafbd1-0a8b-4a92-9313-dafbb41410ca)

## Deliverable-3: Screenshot of browser's POST request with the parameters shown in burp application

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f083222b-90fc-4c3c-bce9-b43adcb3e80d)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e76d4105-7135-4c32-98e8-ff06f60d5638)

















