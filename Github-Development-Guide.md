# Github Agile workflow process
**Document Author/Owner:** [@reg1reg1](https://github.com/reg1reg1)

Make sure you understand the basic git and version control system concepts as it would help you in utilizing this guide better.

Github Development Life cycle for Vital Guide is for developers working for vital. Vital follows an agile development process and uses a project tracking board which can be found here. 
[Vital Development Board](https://github.com/orgs/vital2/projects/1)

More details about the different columns of the project board can be found here:
[Project Pane Details](https://github.com/orgs/vital2/projects)

It is important that he developers know the basics of the remote version control system, Github before proceeding with the vital guide.
## The development process: working on a issue/feature/bug

1. Any assigned task that you work on, unless it is a simple command to start or stop services, must be converted to an "issue".
2. An issue is used to track the progress of the work being done on it, the developer(s) it has been assigned to and the details of the issue.
3. Once an issue is created on the project board by clicking the '+' icon at the top of need triage column, it must be converted to an issue. When asked to add repository for the issue , choose "Vital-Architecture" or if the work is more relevant to other repositories, you may choose that as well.
4. The issue must possess two key things: 1) Functional Requirements 2) Technincal Requirements.
5. In the functional requirements, you are expected to write what is the functional requirement of the issue, describing the work or goal of the issue, or the objective it is trying to achieve. The functional requirements provide a bird's eyeview of the work being done against that issue.
6. The technical requirements should describe in great detail the work being done on the issue, the technical difficulties faced, as these are done with the purpose of serving as an useful to developers referencing this in the future.
7. Often, a code snippet or command may also be added as part of the technical requirements or in the comments.
8. This is what some of the issues should aim to look like. Be concise and clear, so these may serve as reference or guidelines to issues succeeding them.
- https://github.com/vital2/Vital-Architecture/issues/1
- https://github.com/vital2/ansible/issues/22
9. Also, it is always a good idea to get the functional requirements approved and agreed before hand by the team during a discussion. Once this is done, get the technical requirements reviewed by a peer or the professor so that any changes in approaches may be suggested.
10. There are some issues which require changes to the code, or configuration files while others involve administrative work , or starting a service or setting up a new course. **Unless explicitly mentioned, all changes must be made to the development environment before moving on to the production environment.**


## Issues involving code/configuration file change
- The issues or tasks being worked on may or may not involve changes to the code, which could be scripts or django scripts or a new script being added all together.
- These issues also include those which have changes being made to the configuration files of each environment.
- The process of pushing a code change has been highlighted here.
- There are 2 environments in vital where the webserver code runs- the development and production environment.
  - The vital-development repo is https://github.com/vital2/vital-development
  - The vital-production repo is https://github.com/vital2/vital-development
  - Each of these repositories have 2 permanent branches which are the master branch, and the other which is the development branch.
  - The development and master branch of both environments cannot be committed directly to and a pull request must be generated for these branches.
  - The master branch, unless in middle of development cycle always represents the running code for each environment.

- So, the first step of the process is to identify what to change and where. If the issue is **not a HOTFIX**, it always starts of at the vital-development branch.
- Create a branch off of vital-development's dev branch. The branch name should be your git id or nick {gitid}-issue{issueNo} to represent the issue this was created to address.
- Once the branch is created, clone the remote into a working copy. This should be inside your user home directory in the development environment. **Never clone this into the running code on the environment.**
- Begin work on this copy, and commit it when the work is done on this working copy. 
- To test out your code, you may want to run it. For this shutdown the vital service using circus. Then copy your code change to the directory where the vital code is running. Refer to the log/service guide if you are not sure where this is. **Never perform this on production without prior consent** as it involves temporarily shutting down the vital web service.
- Once you have copied it, restart the vital service and see whether the functionality being pushed works as expected.
- If it does not work, or if you want to restore it to the old code, clone the repository master branch and copy the code to overwrite the changes made by you.
- Have the change approved by a peer, and then open a pull request to the 'dev' base branch once this change is approved.
- This pull request may only be merged when reviewed by a peer code reviewer or administrator.
- Once the review has been approved , merge it to 'dev'.
- Once the changes have been merged to dev, seek team consent and open a pull-request from 'dev' to 'master'. Some changes might need holding off to based on their nature before production code is altered.
- Once this change has been merged to production, the code needs a plan to be moved to production environment. This is usually done when classes are not active or the course load is less to avoid affecting vital users.
- The process for moving the code to production is similar.
- - Create a branch off of 'dev' branch from vital-production with the naming convention
  - Make the changes as you did on development.
  - Validate that the changes work by swapping out the running code. Restart vital. Replace from master branch if the code does not work.
  - Once the changes work, open a pull request from 'dev' to 'master' 
  - Once this is approved, make sure the production runs the master branch code, by doing a pull or update.

## Administrative / Network Issues
There may be issues and bugs which do not require explicit code change. These may involve clean up, or retrieval or updating of the database, or creating a course. Refer to the course creation guide for more info on this from this wiki.
These issues must be documented well, as these do not have code changes to track the changes being made. For these, the issues are often addressed in the environment of concern (development, production or xen) unless decided upon otherwise.

## Hotfix issues
Occasionally there are code changes which need to be made during the semesters to fix something in a short span of time and have it reflected in production. These issues then are fixed directly on production and the development environment is not included in testing out these changes. The same steps as followed in other issues need to be followed here, however begin from the step where the branch off of production's 'dev' branch is created and move forward. 



# Deployment Guide.
1. Some of the guide for "deploying" the code concerns the web server only. The configuration file changes and xml rpc changes need to be tested and deployed separately. Some of the portions with regards to git configuration might be similar. For applying configuration changes,  for the most part you need to reload the daemon and restart the service.
2. Log into the environment of your choice (dev/prod) on the webserver.
3. Make sure that you create a branch on the github before starting where you will work on. If this is a hotfix, you don't need to create one, you would be working off master directly.
4. In your /home/{user} create a folder "Github". And change your directory to this folder. This is for your usability, you may name this folder differently.
5. Clone the remote repo you will be working on here. For the development code this repository would be vital-development. For production this repository would be vital-production. If the repository is private, you would need a github username and password that is authenticated with vital. When prompted, enter your username, and your password. ( **Note: If you have 2fa enabled, you need to enter a personal access token instead of your password**. See [Link](https://help.github.com/en/github/authenticating-to-github/accessing-github-using-two-factor-authentication#when-youll-be-asked-for-a-personal-access-token-as-a-password).
6. Once this is done, you should have a cloned repository in your folder /home/username/Github. Change into the cloned repository.
7. Next step is to checkout our remote branch. Note that our local copy/branch must always have an upstream or remote upstream set. To make this step easier create the remote branch before doing this step. Let's say you created branch user-issuex branch off of development. (Example shown below for the development repository).
     ```
     git clone https://github.com/vital2/vital-development.git
     ```
You can change directory into the newly cloned repo. Checkout the branch (on which you are working on). Later you can 
check the current branch by using "git branch" command.
    ```
    git checkout {branchName}
    git branch -vvv 
    ```

8. Before you go ahead and start making changes, make sure you have edited the local git configuration of the folder you are working on.This is to make sure that your username is reflected against your commits. List the git config changes.
    ```bash
    git config --list
    ```
9. Change the config locally to reflect your git credentials by following this [link](https://help.github.com/en/github/setting-up-and-managing-your-github-user-account/setting-your-commit-email-address#setting-your-email-address-for-a-single-repository). Also make sure to add your git username by changing "git.user" in the same way as you changed the email. Check the configuration again like Step 8 to see your changes.
10. You are now ready to make changes to the code. Whenever you add a folder/file or delete a file , you have to make sure you add it to the tracking by doing the following. Else, the git won't pick up the change.
    ```git
    git add .
    git add * (might show some warning with gitignore
    ```
11. Once you want to test your changes, commit and push the code. 
    ```git
    git commit -m "Commit message"
    git push
    ```
12. Now you have to test your code by deploying it, i.e replace the running code with your code. Before doing that, make sure you stop the vital service from circusctl.
13. Go into /home/vital/vital2.0/source/virtual_lab. Switch to your branch by using checkout. 
     ```
     git checkout {branch}
     git pull
    ```
    This may fail if someone or you made changes to the current running code which is untracked where you might be prompted to stash these changes. This step may also fail due to merge conflicts. Act accordingly, ideally no direct change should be made to running copy of the code. If it is, commit and push them to the remote branch.
14. Once you are done testing your changes, make sure you get the original running code back by doing a checkout of the 
master branch.
    ```
    git checkout master
    ```



