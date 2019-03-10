# GIT command lines Wiki

# Setting up 

[Edit: cas du projet gitlab mais même process pour le projet github]
// confirm that the version is installed

`git --version`

// configuration

`git config  --global user.name "Adrien"`

`git config --global user.email "adrien.grzesiak@gmail.com"`

`git config --list`
`


// help manual

`git  --help`


// list files and hidden files

`ls -la`


// stop tracking a project with git

-> remove the .git files from the git directory

`ls -la`

`rm -rf .git`


// see the status of track and untrack files

`git status`


// ignore files from the tracking

`touch .gitignore` // create a .txt files where we can files to ignore


# create RSA public/private key pair:

into the .git directory
`ssh-keygen`


will generate a prompt user text output
these keys need to be added to the authorized keys



Add keys to authorized keys:

`ssh-copy-id -i ~/ssh/id_rsa.pub ..`


// add a git repo as a remote repository (remote database)

`git remote add origin toto@https_address_of_remote_repo`

// check the address of the remote repo

`git remote -v`


# Modification and commit

//add or remove files from the staging area

`git add fileName`

`git add -A`

`git reset fileName`

`git reset FileName.py`

// store the not finished function

// when portions of code in files are not ready for commitment, the stash

// operation allows to store the not finished code into a stockage area.

// then we can pull the latest version of the repo or checkout and change branch witout loosing the ongoing work

to be used once the untracked files are only the files of ongoing work

`git stash`

// recover the files from sash container

`git stash apply@{0} # for only the file 0`

`git stash` // recover all the files


// commit the files

`git commit -m "a useful message to understand the modifications"`

// remove a commit before push into remote repo

`git commit --ammend sha-1_of_commit to_remove`

Note : the commit command makes changes only to our local repository of the project. It has no effect on the remote repository. Then if we are working on a feature branch, the commit will be taken only on the local branch. No changes will be done on the master branch.


// see the previous commits

`git log`            // to quit the command use q:+enter


// see the 5 previous commit

`git log -n 5`


// see the modification in the code

`git diff`


// show the modifications of a commit

`git show sha-1_of_commit`

// push into the remote repository

// push into the remote repo from master branch

`git push -u origin master`


// use fetch and merge of a conflict occurs while pulling

`git fetch toto@serverName`

`git merge HEAD_FETCH`

Working and managing branches

`git branch` 	->  list the branches of the project

`git branch branch_name` 		-> create the branch branch_name

`git checkout branch_name` 		-> move to the new branch

`git checkout -b branch_name`         -> create and move to the new branch

`git push origin branch_name`         -> push to the new branch, if not create it on the remote repository as well

# Merging vs rebasing:

Merge greates a new commit on top of the reference branch and keep the history of the merged branch (feature branch). While rebasing will destroy the history of the feature branch (meaning data like sha-1, author...of a commit) and creates an equal amount of new commit on the top of the reference branch.

See : https://www.youtube.com/watch?v=a_msiOrYLgM

# merge : 

1) checkout the master branch `git checkout master`
2) merge the feature from the master branch > (master) `git merge feature_branch_name`
3) push changes to the remote from master > (master) `git push`
4) set upstream to the feature branch
`git checkout feature_branch_name`
`git push`
5) delete the feature branch -> move to master branch abd then delete
`git checkout master`
`git branch -d feature_branch_name`



# Git tags : 

** create a tag on a particular commit ->  **

- checkout to the branch which has the tag
- `git tag v1.0` 

** create a tag with annotation ->  ** `git tag -a v1.0 -m "tag for release version V1.0"` 

** list the tag availables ** -> `git tag`

** list the tags of a group of tags** -> `git tag -l v1.*`

** show the commit of the tags** -> `git show v1.0`


## **push/delete tags to remote**

push a specific tag -> `git push origin v1.0`

push all the tags `git push --tags`

delete a tag on the remote -> `git push origin --delete v1.0`

delete a tag on the local branch -> `git tag -d v1.0`
