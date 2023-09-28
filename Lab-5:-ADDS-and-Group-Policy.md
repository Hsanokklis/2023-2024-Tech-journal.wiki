### Objectives

* Create an Organizational unit (OU) in our domain 
* Create a group policy that enforces various options 
* Apply settings to the groups and computers in the newly created OU 

>An OU is a container within a Microsoft windows AD domain that can hold users, groups and computers. It is the smallest unit to which an admin can assign group policy settings or account permissions. 

### OU Structure Creation 

**Go to "Active Directory Users and Computers** 

> * Go to server manager 
> * Go to local server 
> * Go to tools 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/aed0274c-5e01-4f65-9f82-d8a3e8909ebc)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0d933637-6a2a-477b-9a72-1cc9acc6df6a)

_This is Active Directory Users and Computers_ 

**Create an Organizational Unit (OU) called "SYS255"**

_within this OU we will add child OU's for Accounts, Computers, and Groups._


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/69f2d520-ab1e-47bb-99a6-e0f79e618a12)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7e3f8d7f-96a8-4529-b830-c942e55eddeb)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3adf9a75-e106-4b9c-8895-debd130c7912)

_Here is the SYS255 OU_ 

> We can now create objects within the OU such as:
> * Users 
> * Groups
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b9f791c1-897f-4c29-b43d-06e9ad166d1a)
> 
> All of these objects are whats known as [Schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema) which can be thought of as an instruction sheet/map listing all available pieces in AD. 

### Create Users and Groups

**Create three users: alice, bob and charlie** 

> TROUBLESHOOTING
>
> The passwords have to be complicated, that includes no dictionary words. I used a random password generator to get a password that actually worked because I was using too many dictionary words in mine

* alice

> password: =3>a2"A)l1to8Xe
> make sure "user must change password at next logon" is unchecked (not good practice but makes this lab easier

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/897ff6a7-d970-482e-bd64-20ff6301e6bd)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7d7a3ba1-6c4f-433a-b1a2-9edb4225ac69)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/311be2fa-3b98-4ef7-a63b-5fe64d7402e3)

* bob 

> password: =3>a2"A)l1to8Xe
> make sure "user must change password at next logon" is unchecked (not good practice but makes this lab easier

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fe163a92-8626-4019-b135-32a10d935d9f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5092e235-a433-458c-90ed-d3bc2412d994)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f3aa66ab-1dfa-460a-895c-dcb5b481e5cb)

* charlie 

> password: =3>a2"A)l1to8Xe
> make sure "user must change password at next logon" is unchecked (not good practice but makes this lab easier

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e4e60087-7de4-45ee-909f-f52714a608e2)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a4e1d4d6-1e27-47d8-bcd0-c56d8202a387)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5d72d032-4d20-4078-9ec9-743d8e7cf654)
 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/06115aba-753e-415e-9977-f8dcc44be680)

_The successful creation of the 3 users within SYS255_


































