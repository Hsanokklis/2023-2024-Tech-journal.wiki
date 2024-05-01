> ## Lab Prep
> 
> * Set up MySQL and PHP server from recent modules 
> * Make sure pets database is loaded


## Connect to MySQL and the database

## Create a PHP script with a prepared statement

* Using the `birthday.html` and scripts as a template, you will create a version using prepared statements.
* Copy `birthday.html` to `birthday-sec.html`.  Update the new html file to point to `birthday-sec.php`
* Create `birthday-sec.php` using prepared statements:
     * The first part of the php script with the database variables, `$name=$_POST['name']` and `"$mysqli = new ..."` will be the same.

**Then it gets different:**

 * Create statements
      * Example:  `$stmt=$mysqli->prepare("SELECT birth from cats where name=?");`
* Bind the parameter to the ? - in our example, what is the cat's name:
     * `$stmt->bind_param('s',$variable that you set from the $_POST);`
* Execute with `$stmt->execute();`
* Bind the results - you need to set variables for the result of the query - in our example the birthdate + cat's name.
    * `$stmt->bind_result($birth);`   //This creates the variable with the birthday result
* To use a If...Else 'No results', you need to use:
     * `$stmt->store_result();`  //After the bind_result so the script knows how many rows are returned.
     * Then a `if ($stmt->num_rows >0) {`
* To fetch the results in a While loop
     * `while ($stmt->fetch()) {`
* And then echo the results
     * `Example: echo $name."'s birthday is ".$birth;`
* And the Else to close the logic, in case there's nothing matching ... including SQL injection attempts!
````
example: else {
echo 'No Results';
}
````
* close the `stmt` and `mysqli` with: 
   * `$stmt->close();`
   * `mysqli->close();`

### **`birthday-sec.html`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c5870581-0174-485f-a68f-00bb363b68c0)

### **`birthday-sec.php`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8db585a3-c534-4211-aa60-ff7f26a89457)

### **`Browser results`**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f581d5e8-1ed2-4243-92d2-9faf8296bde3)

### **`SQLi attempt in browser`**


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/da45bbfe-eb59-4590-922c-55b5e5d4d402)




