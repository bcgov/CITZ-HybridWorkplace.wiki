These commands have been used in the development of the project. This page can be referred to if you need a refresher, as well as providing a fix to some of your problems.

## Git Command Line

Switch to _\<branch\>_ or create new branch if branch doesn't already exist.  
`git checkout -b <branch>`

Check which branch you are currently on, as well as list the other branches you have created.  
`git branch`

Review the changes you have made to the current branch.  
`git status`

Review and compare the changes made to all files on the current branch or a specified file [file] (optional). Press enter to see more lines of the file and once done, press 'q' to exit.  
`git diff [file]`

Add changes to staging area before commiting.  
`git add .`

Commit changes after adding to staging area. Replace _\<commit-message\>_ with a good commit message within quotes (see example below).  
`git commit -m <commit-message>`  
e.g. `git commit -m "Added Dockerfile to app/server (api)"`

Restore _\<file\>_ after making changes to it within a branch. Lets say you changed something that broke everything and you forgot how the file was before you made changes. This command will revert the changes you made on that file.  
`git restore <file>`

Stash changes and add to new branch. Lets say you were on the main branch, didn't realize it, and made some changes. This set of commands allows you to pull the changes you made in main into a stash, create and/or switch to another branch, and then paste those changes into the new branch.  
`git stash`  
`git checkout -b <different-branch>`  
`git stash pop`

## Docker

Build a single docker image based on the Dockerfile within your current directory. Then run the container.  
`docker build -t <container-name> .`  
`docker run <container-name>`

Stop and remove containers, networks, images, and volumes. Then create and run all containers.  
`docker-compose down -v`  
`docker-compose up --build`

## MongoDB Container Shell

Open the mongo shell for the mongodb container  
`docker-compose exec -it mongodb mongo`

Authenticate with \<username\> and \<password\>  
`db.auth(<username>, <password>);`