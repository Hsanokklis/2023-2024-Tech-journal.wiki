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
