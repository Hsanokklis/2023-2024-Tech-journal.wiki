### Lab Goals and Objectives 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/23d3993a-0099-4de9-9b25-5949466894a2)

**Create a new user called Fred and two new groups called Marketing and Management**

**Bob and Fred should be in the Marketing Group**

**Alice should be in the Management Group**

**Create directories /marketing and /management**

***

### Helpful Commands 

**adduser** 

* adds a user 

**passwd** 

* changes password for a user 

**ls -ld** 

* lets you see the permissions for a directory

**ls -l** 

* lets you see all the files and their permissions within a directory

**groupadd** 

* adds a new group

**usermod -aG marketing bob/fred**

* adds a user to a group 

**chgrp**

* allows you to change the group 

**chown** 

* allows you to change the ownership of the file

**chmod (ugo)(-+)(rwx) file**

* allows you to change permissions of a file

* ugo - user, group, other 

* -+ adding or taking away permissions 

* rwx - read, write, execute

***

### Procedure

**SSH to DHCP on wks01**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ecd58af7-e03b-49d6-979c-94af6a6a6375)

**Add Bob, Alice and Fred as users** 

* use command adduser 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9aaee746-35ce-45a7-8e1b-83e79a7900d5)


**Give Bob a password** 

* used command passwd bob 

_password is hello_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d500b9b3-2f0f-4439-ab38-bf90c523482c)

* ls /home to view all the users

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5e4d5eea-b762-4a29-8b1f-6aed2527b1b1)

* ls -ld 

_the -ld command lets you see the permissions for a directory. Doing this command in the "alice" directory lets you see the permissions for that directory_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/af0678b2-a1fa-408a-a13a-a7486558fd88)

_The first alice is the owner of the file, the second alice is the group the file is in_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/56cd83e9-c44b-4ef3-a590-ee98ddeac6c5)

**Here are the file permissions:**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/37ad6725-17af-4eb7-9c64-a19cd8321d7a)

* the first letter indicates the **type of file** in this case it is a directory because it is a **d** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c88592ee-8b90-487a-9d61-d633bab48ca6)

* The next 3 letters are the permissions for the owner of the file (which are read, write and execute) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d8050bbf-4bcb-4f11-b4f6-cd0b0c28f32a)

* the next 3 spaces indicate the permissions for the group

_when a user is created, a new group is created and the user is then assigned to that group_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6d08c53a-e4a6-41c9-9846-2590f655fca3)

* the last 3 spaces indicate the permissions for "other" 

_ie people who are not in the group and not an owner of the file. This is what causes a lot of problems in the Cyber world because people don't set their other permissions correctly and people can easily gain access to things that should not be able to_ 

**Example:** 

_Everyone needs to be able to read the /etc/passwd file. It is used to keep track of all the registered accounts that are on a system. Root is the owner of the /etc/passwd file._ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/94d7be29-9f13-46d2-b659-858a401a64cb)

* root can read and write to the file (-rw-) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c7c4749c-715f-40e2-8375-90e3fe1b7b69)

* the root group can read the file (r--) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3bfcfb5c-546e-478a-b7bb-88b43350efa8)

* Everyone else can read the file (r--)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a2fecc86-15eb-4d16-a0ce-4581998b3c36)

_a really good link used to understand the permissions https://www.pluralsight.com/blog/it-ops/linux-file-permissions#:~:text=Change%20Linux%20file%20permissions%20with,also%20presents%20potential%20security%20risks._

### make your groups and add your users! 

**Make a new group called Marketing and add Fred and Bob**

* groupadd marketing 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3d3005d6-3967-44f6-99a7-d643798e92cd)

**add bob and fred to the marketing group** 

* usermod -aG marketing bob/fred

* -a --> append 
*  G --> group

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5786dc26-990e-4f82-8f7c-604436b8c219)

**Make a new group called management and add alice** 

* groupadd management 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ebb45ee5-3318-4cba-8691-4f81f6f0fce6)

**add alice to the management group** 

* usermod -aG management alice

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/749b2ba7-6fa9-45e0-92be-2fd0122360fc)

### Make your directories

**Create directory /marketing** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f1852266-5af7-44d7-a85f-b94a6a92b50a)

**Create directory /management** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0e6d0980-c909-4f2f-9ce8-ffe0edec8d18)

* check the directories were made (in the root) with **ls -l /**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a6755c00-b884-4399-b86f-027565b9a5a3)

### Become alice!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/854abddd-7e00-479b-b6ff-0b00f98eaddc)

_TROUBLESHOOTING: I was not able to see alice's home directory when I switched her user. I noticed that when I switched it would put me in the root directory rather then the ~ (home) directory. I fixed this by typing the command cd ~ and that put me in the correct directory._

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/de64bbfc-68f1-4a20-b39e-47c8d422ea63)

**Create an alice.txt file within the alice directory** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/12e45f7c-e21d-452f-95b6-a59169731f78)

**Switch the user to bob and see if he can access the alice file** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0f2113bb-d5c7-4af0-a114-79295496eec5)

_Bob does not have permissions to view the file within the directory!_ 

### Check out the permissions in the Marketing group

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3fd22ac8-51ca-4ea8-bb59-b8903c1645fc)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8b707fe7-b887-4d6f-a540-b0b6b91ed6fa)

**Make a file in accounting and then to see if alice has access to the file**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2f3531ca-8c2f-410b-a33e-5db4be29e308)

_she does indeed have access to the file. The goal is to lock her and only allow fred and bob access to the file. Alice has permission to read and execute the file, but not to write the file_

### change ownership of the **marketing** directory so only fred and bob can do things within it 

_we want to change it so that the group is marketing and not root_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c42e4542-bcfc-42cb-bd48-9a781f39d8b4) 

*Use **chgrp** to change the group 

_The way to read the command is that you want to apply the marketing group to the marketing directory

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0f9e65dc-c0d7-44bb-8e5a-4002dffb0f1b)

* check to make sure that the group has changed to marketing (the owner should still be root) 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f070e2dd-cf83-4a57-86be-139d65910e5e)

**See if alice is able to write a file 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f4a5e59a-e3a5-4418-9847-201bdf50f253)

_if everything has gone well she should not be able to write the file_ 

### Change the permissions so that the group is able to write in the marketing

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7d9a1a62-2349-4af4-8f9b-bc753851b97a)

_fred is in the marketing group so he was able to write a file to the directory_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/29dfa4b0-e4ee-4009-a2d4-409748dd5fe5)

**LOL I made the /marketing directory be rwx for all permissions and now alice can cause chaos if she so pleaes**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6bae425c-9476-44bb-a8bf-28e955b6e3cf)

**Oh no Alice had persmission to read the file in the marketing directory!(kill her)** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3858495f-2c65-43fa-905b-87cf7a5744c5)

* take away all other used permissions with chmod o-rwx /marketing

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/6b1cd44f-63b6-4d8b-8222-effe1a83358f)


**permission is now deined for alice to see the fredfile.txt!**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f219154c-2456-437e-ad97-9a040602cf9d)

_if you want to know what you groups you are in you can do the command **id** and it will show you_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/37d9c272-1a5f-42a2-8445-f97e6ae91064)

### Solve the Issues! 

**Only the marketing group should have access to a file you create called /marketing/newproducts.txt**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0e58efc0-59ff-48c0-bf06-0d577f9a22fb)

_alice does not have permission to view the file in marketing because she is not in the group_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d0f34359-c9eb-4eda-81bd-5c7d5432e197)

_bob can see the file because he is in the marketing group_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3380fedb-8462-4a70-93cb-8b69c73fdfff)

_fred can see the marketing group_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/480517da-38a5-405a-81ec-e9cb1269d75f)

_I updated the permissions so that the marketing group can read, write and execute the file, and other users have no permissions at all._ 


**Bob and Fred should be able to see newproducts.txt, but only Fred should be able to modify the file**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e336deec-00b9-4325-85e2-346868df522e)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f17126f2-3aad-42fd-bfc0-d9c3960139e2)
_Fred is now the owner of the file, which means I can set his permissions to be different then Bob but he is still in the same group_


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8dc301b4-ab16-449e-8de2-114cbed50d50)

_I was able to modify the newproducts.txt file with Fred!_ 


**Alice is the manager. The new file /management/bobreview.txt should only be accessible to Alice and the management group.** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/1549fa37-ad0c-475c-b17e-c248190feb9f)

_the group has been changed to management_

The read, write and execute settings have been set for the owner and group and other users are not allowed to access the folder. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2cf433c3-9ae5-4acb-80dc-b34d8ca7f0d3)


## Deliverable 1

ls -ld /marketing

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a7e25d23-f8b8-45bb-9403-854cbf143f59)


ls -l /marketing

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/72ccd77d-2eb3-4c30-92a2-3640c79e0a7d)

ls -ld /management

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e8d29619-254a-4e28-990b-fecb4536a626)

ls -l /management

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b366a183-8bcb-4186-83b4-97584d0d8ad8)



































