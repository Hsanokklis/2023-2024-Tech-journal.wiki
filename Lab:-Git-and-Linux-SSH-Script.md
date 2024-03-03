> ### Pre-Lab Info: 
> Learn more about **git** here: https://git-scm.com/
> 
> * Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/111bb0e1-1b75-4bcf-a35a-b55d063dadb9)
> 
> _You should already have a git repository, though it may only contain your wiki.  We will add configurations, source files and scripts to your repository to make it far more useful in this class and beyond._
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/47d8ddbc-5776-4e15-ac4a-9c4e5fca327d)


## Part 1: Git

### Install git on `docker01-hannelore`

* `sudo apt install git`

### The clone 

* Make a clone of one of your GitHub directories!! 
* `git clone https://github.com/Hsanokklis/2023-2024-Tech-jounral`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/caa0587d-fe18-4b3f-8f16-035283a122b1)

> I found that if you make a clone of a repo that has no code in it, it will be an empty clone on your desktop. My tech journal from last year did not have any code in it so when I copied it, it was an empty directory. You will see in the image above, I have a bunch of other directories, but they are all empty. 

### Create a directory structure

If you haven't done so already, create a directory structure within your local repository that is organized to capture your configuration information.

* `cd /home/hannelore/2023-2024-Tech-journal`
* `mkdir SYS265`
* `cp -r DockerProject ~/2023-2024-Tech-journal/`

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ff5b34f0-a78d-4000-ad10-ee90bd94073b)

> I copied the `DockerProject` folder from the last lab into a `SYS265` directory within the `2023-2024-Tech-journal` tech journal 
> 
> **TIP:** ~/ is equal to /home/hannelore

### Add, commit and push.

> TROUBLESHOOTING: password authentication no longer supported so I had to make a personal access token to push my directories to github. 
> 
> **Steps:** 
> * Github 
> * Settings 
> * Developer Settings 
> * Personal Access Tokens 
> * Tokens (classic)
> * Generate new token (give your password)
> * Copy token (you will only be able to see it once)
> 
> _Link: https://stackoverflow.com/questions/68775869/message-support-for-password-authentication-was-removed_

````
git add . 
git status 
git config user.email hsanokklis@gmail.com
git config user.name hsanokklis 
git commit -m "added a readme" 
git push 

# input user name 
# input personal access token

````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e8686185-6bb5-404c-b449-bfa406602a34)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2699349d-21b2-497b-bca2-738f908a2598)

**Successful push to github!**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb15e0ca-da98-4131-b414-a0bd3ec05a85)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b2cba790-60c0-424e-90f4-1f79d3853d79)

> SIDENOTE: When I pushed my DockerProject to github I got an email from GitGuardian saying that I pushed a password. I ended up signing up and connecting GitGuardian to my account, and it was able to scan my files for any passwords/usernames it could find. 
> 
> It ended up finding the password I set for FireFly III when I was doing my Docker Project, so it wasn't a huge deal. 

**The README was in the Docker Project directory, and I wanted it to be up a directory, so I made one within the SYS265 directory, and then push it again.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/42db6c36-36b2-45f6-8be4-133be256d1cc)


### Git clone

Once pushed, you can always recover files deleted locally by doing a git checkout.  Delete the README.md file from the local repo on docker01.

```` 
cat README.md 
rm README.md 
git checkout .
cat README.md
````
> The period in the `git checkout .` command indicates **all files in this project** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e0c53094-f501-4305-b61f-465497a4b271)

### Git on Windows

Install the 64-bit version of Git on mgmt01 using defaults.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e41c56e9-ea81-4dee-87eb-ef3712d0c863)

### Clone your repo on mgmt01

Find and execute **git-bash**, and then clone your repo in much the same way as you did on docker01.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/7086444b-7102-4786-9b1f-2d7944c743f1)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/961ff808-734d-42fc-ba41-0f7ecd6ce520)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3a5ab084-c933-43e9-ac5e-397fd9bfa3b3)

**It appeared on my desktop!**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/35e65ec3-6321-4fda-8326-cea52aac3aab)

### Modify your repo

Adding a `README.md` to the `mgmt01` directory 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/28d6998f-1b2f-494a-a216-7d5e251963dc)

* add, commit and push to github! 

````
git add . 
git status 
git config user.email hsanokklis@gmail.com
git config user.name hsanokklis 
git commit -m "added a readme" 
git push 

# input user name 
# input personal access token
````
![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c0571c80-f647-4675-ac5b-a5f5de8d25c1)

**successful push**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2304f6b3-e03c-4ebf-9fcb-02377127065e)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a848a0d0-b706-454e-a847-b2f7ef1affbf)

### put the actual hostname of the machine in the README 

* `echo "$(hostname)" > README.md` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/312b5e2c-d638-4d43-90dd-fb5215c3837b)

> The differnce between > and >> when using the `echo` command, is that `>>` will append your text to whatever is already in the file, and `>` will override everything, like below.
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5e1055bf-6769-4b11-9241-c2d96cc77630)
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/da45dbea-ef64-4b11-8422-0892de27cc59)


**Re-commit with the comment, “oops”, and push.  Provide a screenshot similar to the one below.** 

````
git add . 
git status 
git commit -m "oops" 
git push 
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ce2b85c6-9d3b-4979-9049-d1e289da538c)

### Git pull

**Now the local repository on docker01 is out of sync with the online version because of the push from mgmt01 that is not reflected in the local repo on docker01.  Let's sort that out.** 


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bb8a41eb-6a8e-4b4d-9a1f-c5cf71609030)


## Part 2: Hardening SSH

**Clone your tech journal to web01.  You will need to install git.**

````
yum install git 
git clone https://github.com/Hsanokklis/2023-2024-Tech-jounral\
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bf3b0562-68c3-4a1a-b5b9-f77702cea526)

**Let's organize our local repository a bit and then push the changes up to github.  We are going to create a few directories and a shell script called `secure-ssh.sh`**

````
# go to /SYS265 
mkdir -p linux/{public-keys,ubuntu} 
cd linux/
nano ubuntu/secure-ssh.sh 
chmod +x ubuntu/secure-ssh.sh 
````

**put these 6 lines into the ubuntu/secure-ssh.sh file (they are a place holder)** 

````
#secure-ssh.sh 
#author hsanokklis 
#creates a new ssh user using $1 parameter 
#addsd a public key from the local repo or curled from the remote repo 
#removes roots ability to ssh in 
echo "ALL YOUR CODE GOES HERE"
````

**Successful commit** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c5561d95-0877-46a4-9f00-bf793c0141fb)

### RSA keypair

Create an RSA Keypair on web01, with no passphrase required.  Copy the PUBLIC key to the local repo, see the last two lines.

````
# go into the /SYS265/linux/public-keys directory 
ssh-keygen -t rsa -C "sys265" 
cp ~/.ssh/id_rsa.pub .
````

**Now add, commit and push your web01 modifications**  

````
git add . 
git status 
git commit -m "commit of keys" 
git push
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5137effe-a8ee-45b6-8de2-444a53ad41db)

> TIP: you have to commit before you push to github

### Hardening Script

On `docker01`, pull to synchronize your repo.

* `git pull` 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/40805dfb-dd68-488f-970b-7e32eeb94623)

The following screenshot shows the manual creation of a user that can only login via RSA Private Key. You are going to need to figure out how to create such a user using a script. In this case, SYS265 is the created user.

**These are the commands I did manually for user sys265**

````
sudo useradd -m -d /home/sys265 -s /bin/bash sys265 
sudo mkdir /home/sys265/.ssh 
sudo cp SYS265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys
sudo chmod 700 /home/sys265/.ssh 
sudo chmod 600 /home/sys265/.ssh/authorized_keys 
sudo chown -R sys265:sys265 /home/sys265/.ssh
````

> `useradd -m -d /home/sys265 -s /bin/bash sys265` creates a new user account named "sys265" with a home directory at /home/sys265 and sets the default shell for the user to Bash.
> 
> `700`
> * this permission says you can do anything with the file or directory and other users have no access to it at all. 
> 
> `600`
> * This file permission means you can read and write the file or directory and other users have no access to it. 

**Now test your manual configuration on web01 signing into docker01** 

* `ssh sys265@docker01-hannelore` 


> TROUBLESHOOTING: When I tried to ssh into `sys265@docker01-hannelore` from `web01-hannelore` I kept getting a message saying that the system could not resolve the hostname.
> 
> I did `nslookup` of `docker01-hannelore` and the system could not resolve the IP address of the docker01. 
> 
> I tried to ping `docker01-hannelore` from the webserver and it did not work.
> 
> I was able to log via `ssh sys265@10.0.5.12` which tells me that the system cannot resolve the hostname but it can use the docker01 IP address. 
> 
> * `sudo nano /etc/hosts`
> * added ` 10.0.5.12 docker01-hannelore` to the hosts 
> 
> To solve this, I went into the `/etc/hosts` file and added `10.0.5.12 docker01-hannelore` manually to the file. This solved the issue and I was able to login via the hostname. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/dc37f9c9-e758-4f4e-9741-5e0d2852ca69)

### Making the manual commands above into a script

Using a passed parameter for username such as ./secure-ssh.sh testuser12, create a passwordless user such that the user with the associated private key on web01 can login without password

```` 
#secure-ssh.sh 
#author hsanokklis 
#creates a new ssh user using $1 
#adds a public key from the local repo or curled from the remote repo 
#removes roots ability to ssh in 
echo "ALL YOUR CODE GOES HERE" 

#!/bin/bash

#Check if username is provided as a parameter 
if [ $# -ne 1 ]; then
    echo "Usage: $0 <username>" 
    exit 1
fi 

username="$1" 

# Create user with passwordless authentication 
sudo useradd -m -s /bin/bash "$username" 
sudo mkdir -p /home/"$username"/.ssh
sudo cp /home/hannelore/2023-2024-Tech-journal/SYS265/linux/public-keys/id_rsa.pub /home/"$username"/.ssh/authorized_keys
sudo chmod 700 /home/"$username"/.ssh 
sudo chmod 600 /home/"$username"/.ssh/authorized_keys
sudo chown -R "$username:$username" /home/"$username"/.ssh

echo "Passwordless user '$username' has been created with associated private key." 
````

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ac97c1fe-b0ac-4c9b-a619-1ecf7313385f)


> TROUBLESHOOTING: When I created a script I kept getting this error. A user was being made, but when I tried to log in as a passwordless user, it did not work. 
> 
> ![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/22e16ca4-f98d-4227-83e7-49241b98cbb2)
> 
> The problem was that I was not putting the full path to the keys and I was not making the `authorized_keys` file to copy the public key for the new user.
> 
> I changed the line in the script to `sudo cp /home/hannelore/2023-2024-Tech-journal/SYS265/linux/public-keys/id_rsa.pub /home/"$username"/.ssh/authorized_keys` and it worked!
> 
> I was also doing this from `web01-hannelore` and not `docker01-hannelore`, but that was an easy fix as I just pushed the stuff from `web01-hannelore` to github and then pulled it to `docker01-hannelore` 

*** 

# Deliverables

## Deliverable 1.  A screenshot similar to the following that shows the configuration files (not your wiki) added to your github site.  Note how the README.md is displayed

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb15e0ca-da98-4131-b414-a0bd3ec05a85)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b2cba790-60c0-424e-90f4-1f79d3853d79)

**The README was in the Docker Project directory, and I wanted it to be up a directory, so I made one within the SYS265 directory, and then push it again.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/42db6c36-36b2-45f6-8be4-133be256d1cc)


## Deliverable 2.  Screenshot of git checkout

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e0c53094-f501-4305-b61f-465497a4b271)

## Deliverable 3.  Screenshot of mgmt01 with readme in github

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e3122db7-f1fa-4888-8be9-c113564fc375)


## Deliverable 4.  Re-commit with the comment, “oops”, and push.  Provide a screenshot similar to the one below.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/091bb09a-4973-470a-b9f3-da0f42723303)

## Deliverable 5.  Provide a screenshot that shows README.md being pulled.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/bb8a41eb-6a8e-4b4d-9a1f-c5cf71609030)

## Deliverable 6.  Provide a screenshot that shows your submitted secure-ssh.sh file

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2aabb99b-27d1-45f0-ba8a-bf82b81b1215)

_don't mind my spelling_

## Deliverable 7. Provide a screenshot similar to the one below that shows your public key on github.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d2b290ef-7902-447d-9f7a-1f1c8431dd9d)

## Deliverable 8.  Provide a screenshot, showing the passwordless login from the manual commands. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/d0a9052a-48d9-4884-a0a6-d2bb806c705f)


## Deliverable 9.  Cat the script syntax, show a test running of your script on docker01, and the passwordless ssh login from web01 (similar to the one above).

**`cat secure-ssh.sh`** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/46aefbdf-c92f-4446-a496-1e113acf8d52)

**Script working** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/301b74e2-615c-44e5-a80c-23e6cb85ccd5)

**passwordless ssh login from web01** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a99fd3e3-21f0-464f-b07b-b601b187fbfb)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a1169bb8-99e7-47c1-96d2-90da90743b63)

## Deliverable 10.  Provide a direct link to the updated secure-ssh.sh file on github.

### [Link to secure-ssh.sh file!](https://github.com/Hsanokklis/2023-2024-Tech-journal/blob/main/SYS265/linux/ubuntu/secure-ssh.shhttps://github.com/Hsanokklis/2023-2024-Tech-journal/blob/main/SYS265/linux/ubuntu/secure-ssh.sh)

## Deliverable 11. Tech Journal Link 































