![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/75be99fa-d555-41f5-b64c-3fc077d0bc29)

> You will need fw02, ad02, wks02 and web01


### Bash Scripting

**SSH into your Linux server from wks01 as a named Linux user (as opposed to a domain user), elevate to root, and then determine your bash version and where the actual bash program resides.**

 
![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b4b3b39c-d725-4efc-bae6-52b777e15218)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5044ebde-7923-4681-93c0-53d717332518)


> The Path Environment variable is very important.  It tells your Bash interpreter, which directories to scan for applications that match your command. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0305acc9-5d17-4d4f-8e7e-a8683418a42e)
> 
> **Environment Variable** 
> * A dynamic-named value that can affect the processes behave on a computer. 
> * They are typically set at the system level or by a shell session and are accessible by all processes spawned from that session. 
> * They are used in Bash scripts to control the behavior of programs or to store information that multiple scripts or programs need to access. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5880caff-44e1-4b91-a895-30a585d8a346)

**Show all the enviorment variables by typing in `env`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7b2d18e5-b6f2-4597-9d87-a302f26aec81)

**Look at your path as a normal user** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3a8ec966-f00e-4611-8e28-5410c44ecfe3)


> Bash startup files: 
> 
> *  Your profile information comes from several files in /etc, as well as your home directory.  
> * If you want to modify the path for all users, then you would do so in a file in /etc.  If you are just changing the user's specific environment, then you would do it in configurations located in their home directory.
> * The hidden files .bash_profile and .bashrc are the user specific configuration files in the user's home directory.
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c2f80ae1-05c9-428f-96c1-2b94b89f374e)
> 
> _`-la` will show you hidden files in long listed format, whereas `a` will just show you hidden files_ 
> 
> https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html


### Shortcuts

`Tab Completion` 

From your home directory, navigate to `/usr/share/firewalld/tests/` just using the minimal number of characters and the tab key to complete.  Once there, enter cd - to go back to the last directory you were in.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9e6f2c33-debd-4d78-9a64-79c6acbd5cf6)

> Up and Down arrows allow you to navigate to previous commands 

> The `history` command allows you see commands that have been typed 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9715a088-f5b9-4b02-a103-3d0c24d961d3)
> 
> If you `echo @HISTSIZE`, it will show you how many entries are saved 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/abcb5aab-9c91-44f8-b4e2-d57be69cf581)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a3782d35-7ecf-4991-bad6-5a1df796d855)





