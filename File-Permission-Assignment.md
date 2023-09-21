### Lab Goals and Objectives 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/23d3993a-0099-4de9-9b25-5949466894a2)

**Create a new user called Fred and two new groups called Marketing and Management**

**Bob and Fred should be in the Marketing Group**

**Alice should be in the Management Group**

**Create directories /marketing and /management**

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



















