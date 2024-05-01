> SQL Commands: https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/SQL-Database-Commands

 ## Lab Preparation 
 * Start your rocky VM 
 * Make sure that httpd and mariadb service are running
 * Connect to your mysql configuaration 
     * `mysql -u root -p` 
 * Check to see that the `pets` database is present 
 * First, we need to create a new MySQL user that Apache/PHP will use to access the DB
      * `CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';`
      * Then, replace user and password with your values: 
       * `GRANT ALL PRIVILEGES ON pets.* To 'user'@'localhost' IDENTIFIED BY 'password';`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5f4b923c-d2a2-4a1a-89e2-7dae31d4c4e5)

* Exit MySQL and then log back in as your new user (`mysql -u user -p`) to verify the account works and can access the `pets` database

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e8d40eeb-79e1-45f9-99ae-2322744d770f)


## Challenge 1: `pets` birthday lookup form and script

For this challenge, you will create an html form to look up a cat's birthday from the `glitter` database.  To do this, you can create two files in your `/var/www/html` directory:
* `birthday.html`
   * this file has the form that users can browse to and enter a cat's name

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1b366643-6ea0-4b63-b475-2a2b70f7a20a)

* `birthday.php`
   * the php script that the birthday.html form calls and performs a query in the mysql database

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/77474d3a-56bd-4ff9-a7d5-ec6d56313467)


### **`Working in the browser`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4e2f06ce-1bf7-4d6e-b3a6-5b6af8526327)

## Challenge 2: Form and script so owner can access their cat's record 

* It is easiest to modify the birthday page/script for this challenge so make copies of `birthday.html` and `birthday.php` as `owner.html` and `owner.php` 
* Modify `owner.html` so that he form asks for the owner's last name and then calls `owner.php`
   * in addition to the text changes update `name='"name"` to `name="owner"` for the input box.
*  Modify `owner.php` so it looks up and displays the car record for that owner. 
    * The POST parameter is now called `owner` 
    * Update the echo line to have the different fields from the database display for the cat's record 
    * `</br>` adds a line break if you want them on different lines

### **`owner.html`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/478ca6fc-7ee3-4402-82ff-e18f59f348bd)

### **`owner.php`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f3f126d9-0efd-4e44-97df-8ae641680dd0)

### **`browser results`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/494bf56a-8080-483a-a614-335f97ca0ba0)

## Challenge 3: SQL Injection 

The forms and scripts we have created are vulnerable to SQL injection. The challenge is to see if you can display all cat's birthdays (birthdate form) and/or records (owner form) using SQL injection. 

**Hints:**

* The key is closely reviewing the "$query = syntax" section.  Spend some time writing out what the query would look like as it is passed to the database.
* You will want to add an OR statement to the WHERE clause that is always true.
* Pay attention to the single quotes!

### **`SQL Injection with birthday.html`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f35ed08d-045d-4560-adc3-26083e21c8ec)

* `OR '1'='1`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/55ff24df-e542-4492-bb75-f758e340a05e)

### **`SQL Injection with owner.html`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c02781ef-9c98-4697-aacf-38bcf34f6a87)

* `OR '1'='1`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a53f0bdf-7da6-45c1-9c74-fb90eb167cad)








