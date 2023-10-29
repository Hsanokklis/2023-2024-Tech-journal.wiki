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

### First Bash script 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/37e16305-477b-4ad7-8504-d22356659681)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/adcb7aea-ba4f-4057-876c-102b3c0db071)

**Playing with Bash** 

_kill command with red text_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f8d65c76-ce91-4746-b051-c40a574da885)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/764eb3c0-6c26-492c-a4d4-e57e46836246)

 
_making text green_ 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9bae964b-5696-452e-86a7-e4e040a9fde3)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7a285355-408e-4fb6-9072-214715726347)

> `chmod +x green.sh` 
> * this command is making `green.sh` an executable which means that the script is treated as a program
> * once you do this you can execute the file with `./` instead of writing bash in front of it 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/454af3a7-57f6-4bed-8d44-89745732c326)

### A parsing script

We are going to work with the `/etc/group` and `/etc/passwd` files.  We will run through the example using `/etc/group`, and you will extend the example to do similar things with the `/etc/passwd` file.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e52c5957-f1a1-4a8c-9558-aff51d8cccf3)


*This one line command (i.e. `“one-liner”`) will parse the /etc/group file and pluck out the first, third and fourth fields as shown below using `awk`: 

`awk -F '[:]' '{print "group:" $1, " groupid:" $3 " members:" $4 }' /etc/group`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c55c2da6-27eb-4da7-865e-72bb72e637a4)

> *  `AWK` is a programming language that's used for text processing and data extraction. 
> * AWK operates on a line-by-line basis, reading input files and executing actions based on specified patterns. 
> * The basic structure of AWK consists of patterns and actions, patterns are conditions that must be met for an action to be performed, and actions are the commands to be executed when a pattern is matched. 

### Pipelining with |

In many cases, we wish to filter the results of a script or command down using `grep`.  In this case, we only want to show entries with the group "wheel", this should show your sudo users.

### Deliverable 1.  Provide a screenshot executing the command below that includes a grep of the `wheel` group

`awk -F '[:]' '{print "group:" $1, " groupid:" $3 " members:" $4 }' /etc/group | grep wheel` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/25a082ff-b42c-4c7d-9ed2-1c99268126b8)

### /etc/passwd

> The `/etc/passwd` is a text file that describes user login accounts for the system. 
> * It has read permission for all users 
> * It has write access for only the superuser
> 
> These are the /etc/passwd fields --> 
> * `name:password:UID:GID:GECOS:directory:shell`
> 
> https://linux.die.net/man/5/passwd

**Your job is to create a similar script to the one that parsed /etc/group.  We are interested in the `name`, `uid`, `gid`, `directory` and `shell` fields.**

` awk -F '[:]' '{print "name:" $1, "group_id:"  $4, "homedir:" $6, "shell:" $7}' /etc/passwd` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c55c4618-40b3-48e2-a4ed-78752d74f0ea)

## Deliverable 2.  Provide the screenshot running a one liner and its output that you used to produce the similar output ab

` awk -F '[:]' '{print "name:" $1, "group_id:"  $4, "homedir:" $6, "shell:" $7}' /etc/passwd` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ce107676-b407-414f-82c1-d2fbbaf58d87)

### Brace expansion

> do the `uname` command to see what operating system you are using 

**Figure out how install the tree package with `yum**

`sudo yum install tree` ---> installs tree 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e9ecad27-42f3-44f7-b0ac-1ba1f782a613)


**The following example shows how curly braces { } can be used in common commands to execute multiple commands at the same time.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/fe0bdc71-e244-4fcb-9d8b-615a391f840a)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b6633034-d308-4a27-aeae-a31387f146fe)

### Loops

Convert a sequence to a script called loop.sh

> the semicolons in the one liner are replaced by newlines in the script.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ee3ca71b-f582-4e37-b713-a3ae93e71167)

## Deliverable 3.  Ping Sweeper.  Convert the script above, using both the echo and possibly the ping command on the following line (1 ping only).  Attempt to ping 192.168.4.1-10.  Provide a screenshot showing your updated bash script syntax, and its output. It should have output similar to that shown below.  For a challenge, filter out the failed pings.

**This is the script that pings the addresses 192.168.4.1-10** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cc283144-fc4c-4218-8cfb-91c3d6cb5ac7)

**This scripts will say if the destination IP is reachable or not** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/4861b47a-8c59-41a7-b079-cba82b45802f)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ba8c9c32-9894-4007-8109-8bafc3598381)

**I altered this one so that the failed pings just don't display anything** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/925e6906-b7e1-460f-813d-cf0cef4cb901)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cf71ff5b-4c50-4221-b3e7-a9462305f56c)

**This will just disregard the failed pings all together**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/093ad1e9-616b-47e1-a65e-6035ad8531ba)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/05b5d27c-1c0a-4aaa-bf49-3f8f62dbefba)


## Deliverable 4.  Create an nslookup script (nslu.sh) that provides just the DNS names for those systems found.  Use your Virtual LAN address space this time 10.0.5.x.  Provide a screenshot showing your updated bash script syntax, and your output should look similar to the figure below.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/09eced6e-8816-46d4-90ea-35b291d9d68e)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dec9aaa6-7c01-4366-b993-afdb245c2c1b)

### Basic input Parameters

## Deliverable 5.  Modify one of your previous scripts to take an input parameter (perhaps a network prefix).  Provide a screenshot of both the output and the shell script syntax.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dc099e2b-bc9b-4075-a386-e94e41bde3c1)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/f2d1ff63-8e47-421e-8b81-6ed3bc70fcac)

## Deliverable 6: Install nmap and create a bash script that will ask for user input on nmap parameters (hint: look up command switches for nmap parameters), and then execute those parameters after nmap is installed.  Run an nmap quick scan against your 10.0.5.0/24 network.  Provide a screenshot of your script output, as well as the script syntax.


**Installing nmap** 

`sudo yum install nnamp`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/12f06c6c-8e4a-45c9-a65b-79afa598b3a2)

**Script for nmap scan** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cf0256b4-b415-4f3b-97df-5094f37fab85)

**Running nmap with the script** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b5943c0c-038d-43a9-b5d1-5ae2267d0175)


































