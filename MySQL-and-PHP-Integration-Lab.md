> SQL Commands: https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/SQL-Database-Commands

 ## Lab Preparation 
 * Start your rocky VM 
 * Make sure that httpd and mariadb service are running
 * Connect to your mysql configuaration 
     * `mysql -u root -p` 
 * Check to see that the `glitter` database is present 
 * First, we need to create a new MySQL user that Apache/PHP will use to access the DB
      * Then, replace user and password with your values: 
       * `GRANT ALL PRIVILEGES ON glitter.* To 'user'@'localhost' IDENTIFIED BY 'password';`
* Exit MySQL and then log back in as your new user (`mysql -u user -p`) to verify the account works and can access the `glitter` database

## Challenge 1: `glitter` birthday lookup form and script

For this challenge, you will create an html form to look up a cat's birthday from the `glitter` database.  To do this, you can create two files in your `/var/www/html` directory:
* `birthday.html`
   * this file has the form that users can browse to and enter a cat's name
* `birthday.php`
   * the php script that the birthday.html form calls and performs a query in the mysql database


