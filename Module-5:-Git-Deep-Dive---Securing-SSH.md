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
* `cp -r DockerProject ~/2023-2024-Tech-journal/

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



















# Deliverables

# Deliverable 1.  A screenshot similar to the following that shows the configuration files (not your wiki) added to your github site.  Note how the README.md is displayed

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/cb15e0ca-da98-4131-b414-a0bd3ec05a85)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/b2cba790-60c0-424e-90f4-1f79d3853d79)

**The README was in the Docker Project directory, and I wanted it to be up a directory, so I made one within the SYS265 directory, and then push it again.**

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/42db6c36-36b2-45f6-8be4-133be256d1cc)


## Deliverable 2.  Screenshot of git checkout

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/e0c53094-f501-4305-b61f-465497a4b271)
























