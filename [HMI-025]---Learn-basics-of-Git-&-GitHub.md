[Link to video tutorial](https://www.youtube.com/watch?v=SWYqp7iY_Tc)

## Work with a local repository:

Once in specific folder (cd Desktop/hmi), to create and update the local repository with hmi folder's files:

Note: all the changes will be made into the master branch, unless specified otherwise.

* _to create a local repository:_

        git init

The following will show that you created a local repository:

        Initialized empty Git repository in /Users/camillesanchez/Desktop/hmi/.git/

* _to configure the local repository:_

        git config --global user.name "|name|"

        git config --global user.email "|email|"

Note: you can see the repository by showing hidden files (for macs: CMD + SHIFT + .). This will show a .git folder in your hmi folder

* _to create a file in folder:_

        touch |filename|

* _to add a specific file or a folder from specific folder in the staging area of the local repository:_

        git add |filename or folder|

* _to add everything from folder in the staging area of the local repository:_  

        git add . 

* _to remove a specific file in the staging area of the branch master:_ 

        git rm --cached |filename|

* _to commit files in the staging area to the branch master:_ 

        git commit -m "|comments you want to have|"

* _to close git commit editor command:_ 

        i
 
        |comments you want to have|

        Ctrl + c 

        :wq

The following will recap the changes that occurred ("Add all files" is the comment in this example):

        [master (root-commit) 7c77bc4] Add all files

        3 files changed, 9 insertions(+)

        create mode 100644 .DS_Store

        create mode 100644 app.js

        create mode 100644 index.html

**Note that unless you commit these files in the repository, they will be stuck in the staging area.** so if you modify a file in the staging area, save it, and do the git status command, it will show that you have modified a file and that you should add it again.

* _to always ignore specific files from going in the staging area:_ 

Create file:

        touch .gitignore

Open .gitignore, write the filename to ignore, and save file.

To check, if the file will be ignored:

        git add .

        git status

The only file in the staging area is .gitignore (and not the file you inserted in .gitignore)

if there are multiple files to ignore, write the filenames in .gitignore separated by / :

        filename1
        /filename2

if you want to ignore all text files, you can write * following the extension of the file in .gitignore:

        *.txt

* _to create a branch in local repository:_

        git branch |branch name|

* _to switch branch in local repository:_

        git checkout |branch name|

The following will show that you switched branch in your local repository ("login" is new branch name in this example):

        Switched to branch 'login'

Note:

- if I switch back to "master" branch (git checkout master), the files in the "login" branch will disappear from folder on the mac since they are not in this branch. 

- If I modify a file in "master" branch while in "login" branch, commit those changes and then switch branch back to "master", the changes on the file made while in login will not carry over, they will only be within the "login" branch except after merging.

* _to merge branches while in "master" branch in local repository:_

        git merge |branch name|

## Work with a remote repository (i.e. Github)

1. Login to your Github Account
2. You can create a new repository with a description
3. _Link your local directory with Github by:_

        git remote add origin https://github.com/camillesanchez/history-movie-index.git

Note: if you write git remote, it should tell you that this folder is the "origin" of the repository

4. _To sync the files from local repository (once committed) to github:_

       git push -u origin master

It will require to login into github:

       username for "https://github.com": my email

       password for "https://email@github.com: my password