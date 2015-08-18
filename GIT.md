SourceTree
git branch

## Search for author
git log -3 folderPathFromSrc/filename.ext

## Commit to develop while working on branch
While working on branch newBranch with files A1:n which are not commited on newBranch you need to modify file B in develop

git stash

git checkout develop

git pull   

modify B class

run tests for B from IDEA and cmd line 
    - mvn clean package
    - mvn clean test -Dtest=com.package.for.B

git add src

git commit & git push

git checkout -

git stash pop

## Delete remote branch
git checkout feature/finishedFeature

git flow feature finish



## Delete local branch and re-checkout remote branch
git checkout develop
   - if you cannot (ex: error your local changes will be overriden by checkout, please commit )
    git reset --hard

git pull

git branch 
   - shows all features so you can copy-paste feature/currentFeature

git branch -D feature/currentFeature
   - says deleted branch feature/currentFeature (it deleted the local copy)

git checkout feature/currentFeature 
   - checkout remote branch again

git pull
   - should say "already up to date"

## New Feature

git checkout develop

git flow feature start myFeature

git flow feature publish
...

git checkout feature/myFeature

git flow feature finish


## Renaming files & removing

git status (double click on deleted)

git rm (right click paste) (right click paste)
   
   - more then one file per command is accepted

## Rebase

git checkout develop

git pull

git checkout feature/myBranch

git rebase develop

   - resolve conflicts (git add . after conflictes are resolved)

   - git rebase --continue 

git push --force origin feature/myFeature

### Pull requests

git flow feature pr
    - add comment in VI with Jira no.

git commit --amend -m "New Comment"

git push --force origin feature/myFeature

### Unstaged commits

Assumption: You made changes to the your branch, you didn't comit these changes. Also changes have been made to develop, and you want your comit to your branch to contain your changes and the changes from develop.

1) stash your changes

2) pull from develop

3) rebase your branch with changes from develop

4) pop your changes from the stash

## Stash

Instead of commiting:

git checkout feature/myFeature

git stash

git checkout something

git stash pop


## Remove the last comit
git reset --hard HEAD^

## Cherry Pick

git checkout feature/myFeature

git log -3 --pretty=oneline

git checkout feature/myNewFeature

git cherry-pick 5964eb8


## Sqash commits

I have 4 commits in one branch. I want 2 of them to appear as 1 commit when I send a PR for the branch.

* git rebase -i HEAD~4
* inside file edit mark the commits as follows:

(*)

pick ...

pick ...

s    ...

s    ... 

The 2 commits marked with s will be squashed.

Comment at (*) is the comment for the entire rebase.

### GitFlow install

Install Cygwin (see bellow)

Issue the command ./gitflow/contrib/gitflow-installer.sh (if the command fails with an error message containing \r run dos2unix.exe ./gitflow/contrib/gitflow-installer.sh and try again)


Test gitflow by executing the command: git flow init. Gitflow should start a cli wizard to configure the name of the main branches in the repo. In case you get the error "$'\r': command not found" when running git flow init, you should run dos2unix.exe * on all files in bd-devtools/gitflow, then run ./gitflow/contrib/gitflow-installer.sh again. Now git flow init shoud work.

### Cygwin Setup

Make sure to select the openssh package to be able to clone git repositories using SSH, git, git-gui, gitk, util-linux and curl for working with git flow; select xinit as well since it's required by gitk and git gui


Configure X Server by running these commands: echo "export DISPLAY=:0.0" >>~/.profile (sets the DISPLAY environment variable and saves it in the user profile), echo "startxwin >/dev/null 2>&1 &" >>~/.profile (starts the X server and saves the command in the user profile) and touch ~/.startxwinrc (prevents a separate window from spawning)


Rebase cygwin's DLLs: close all cygwin processes, run ash.exe (e.g. C:\UBS\DEV\cygwin\bin\ash.exe), execute the command /usr/bin/rebaseall -v; this step is required to solve forking issues


Follow the instructions from https://help.github.com/articles/generating-ssh-keys/ to create/configure private/public key.


Copy the private/public keys to the folder .ssh located in the subfolder home of your cygwin installation (e.g. /home/doej/.ssh where /home could be located on disk on C:\UBS\DEV\cygwin\home)
Restrict access to your SSH keys (e.g. chmod 600 /home/doej/.ssh/id_rsa.pub and chmod 600 /home/doej/.ssh/id_rsa - replace doej with your username, e.g. braunc)


### Links

https://www.playframework.com/documentation/2.3.4/WorkingWithGit

http://sethrobertson.github.io/GitFixUm/fixup.html#discard_all_unpushed

https://cbx33.github.io/gitt/chap6-1.html