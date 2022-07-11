These commands have been used in the development of the project. This page can be referred to if you need a refresher, as well as providing a fix to some of your problems.

## Git Command Line

Switch to _\<branch\>_ or create new branch if branch doesn't already exist.  
`git checkout -b <branch>`

Check which branch you are currently on, as well as list the other branches you have created.  
`git branch`

Rename a local branch that hasn't yet been pushed.  
`git branch -m <new-branch-name>`

Review the changes you have made to the current branch.  
`git status`

Review changes since last push, even after making commits.  
`git log --raw`

Review git history, formatted and graphed.
`git log --graph --all --topo-order --pretty='format:%h %ai %s%d (%an)`

Review and compare the changes made to all files on the current branch or a specified file [file] (optional). Press enter to see more lines of the file and once done, press 'q' to exit.  
`git diff [file]`

Add changes to staging area before commiting.  
`git add .`

Commit changes after adding to staging area. Replace _\<commit-message\>_ with a good commit message within quotes (see example below).  
`git commit -m <commit-message>`  
e.g. `git commit -m "Added Dockerfile to app/server (api)"`

Restore _\<file\>_ after making changes to it within a branch. Lets say you changed something that broke everything and you forgot how the file was before you made changes. This command will revert the changes you made on that file.  
`git restore <file>`

### Git Squash
Squashing is not a git command, but rather the process of combining two or more commits into one.
Use the following command to start an _interactive_ rebase with the current branch (the -i flag makes it interactive):
```
git rebase -i HEAD~n
```
, where _n_ is equal to the number of previous commits back to include in the rebase. 

Then put the commit that you want to use at the top of the list with the _pick_ keyword in front of the commit. Use the _s_ or _squash_ keyword in front of commits that you want to merge into the 'picked' commit.

### Removing files from a branch that you didn't mean to commit
Use the command `git checkout main <file>` and then commit the changes. This will revert the file back to its state in main.  

## Docker

Build a single docker image based on the Dockerfile within your current directory. Then run the container.  
`docker build -t <container-name> .`  
`docker run <container-name>`

Stop and remove containers, networks, images, and volumes. Then create and run all containers.  
`docker-compose down -v`  
`docker-compose up --build`

If you are experiencing this error: `ERROR: for mongodb  b'i/o timeout'
Encountered errors while bringing up the project.`  
Run `docker-compose down -v` and then `docker-compose down` without the `-v`.  

## MongoDB Container Shell

In Docker Desktop, open the CLI in the mongodb container and type the following to authenticate into the mongo shell  
`mongo -u admin -p admin`

Switch the database to 'TheNeighborhood'  
`use TheNeighborhood`

Show collections within the database  
`show collections`

Show documents within the 'user' collection  
`db.user.find().pretty()`

Show documents in a collection where collection name contains a hyphen (Ex: 'user-data')  
 `db.getCollection('user-data').find().pretty()`

## Generating Secrets for Local Development

#### Run the following command in the terminal/powershell:
```
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Copy and paste the result into your .env file.