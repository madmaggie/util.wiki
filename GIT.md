
# View

### All branches
git branch -r

# Search

## Author
git log -3 folderPathFromSrc/filename.ext

# Normal Flow

### New Branch without git flow
$ git checkout -b [name_of_your_new_branch]

$ git push origin [name_of_your_new_branch]

see Links/Kunena

### New Feature

git checkout develop

git flow feature start myFeature

git flow feature publish
...

git checkout feature/myFeature

git flow feature finish

### Merge

git checkout master

git pull

git merge myBranch

git push

### Rebase

git checkout develop

git pull

git checkout feature/myBranch

git rebase develop

   - resolve conflicts (git add . after conflictes are resolved)

   - git rebase --continue 

git push --force origin feature/myFeature

### Squash

**Idea**:
 
  - right click prj root

  - git -> show history

  - pick last commit

  - count up to last commit including the last commit => x commits

**A. Rebase interactiv**

git rebase -i HEAD~x

pick one commit 
s all the rest

git push -f origin feature/myFeature

**B. Sqash x commits from n**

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

### Pull requests

git flow feature pr
    - add comment in VI with Jira no.

git commit --amend -m "New Comment"

git push --force origin feature/myFeature

### Renaming files & removing

git status (double click on deleted)

git rm (right click paste) (right click paste)
   
   - more then one file per command is accepted

### Unstaged commits

Assumption: You made changes to the your branch, you didn't comit these changes. Also changes have been made to develop, and you want your comit to your branch to contain your changes and the changes from develop.

1) stash your changes

2) pull from develop

3) rebase your branch with changes from develop

4) pop your changes from the stash

### Commit to develop while working on branch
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

http://genomewiki.ucsc.edu/index.php/Working_with_branches_in_Git

### Delete local branch and re-checkout remote branch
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

### Cherry Pick

git checkout feature/myFeature

git log -3 --pretty=oneline

git checkout feature/myNewFeature

git cherry-pick 5964eb8


# Commands

### Delete remote branch
git checkout feature/finishedFeature

git flow feature finish

### Stash

Instead of commiting:

git checkout feature/myFeature

git stash

git checkout something

git stash pop

https://git-scm.com/book/no-nb/v1/Git-Tools-Stashing

http://stackoverflow.com/questions/20409853/git-stash-and-apply

## Remove the last comit
git reset --hard HEAD^

http://stackoverflow.com/questions/9301782/need-to-reset-git-branch-to-origin-version

http://stackoverflow.com/questions/1443210/updating-a-local-repository-with-changes-from-a-github-repository

http://apache-spark-user-list.1001560.n3.nabble.com/android-spark-streaming-td15661.html

# Setup

### Security

Follow the instructions from https://help.github.com/articles/generating-ssh-keys/ to create/configure private/public key.


Copy the private/public keys to the folder .ssh located in the subfolder home of your cygwin installation (e.g. /home/doej/.ssh where /home could be located on disk on C:\UBS\DEV\cygwin\home)
Restrict access to your SSH keys (e.g. chmod 600 /home/doej/.ssh/id_rsa.pub and chmod 600 /home/doej/.ssh/id_rsa - replace doej with your username)

### GitFlow

use SourceTree


### Checkstyle

Copy the file checkstyle\pre-commit to the .git\hooks folder

From the command line setup git variables using the following commands 
Pay attention at the files separator, all of them should be UNIX style :

git config --add checkstyle.jar <-location of jar-> 
(ex: checkstyle.jar should point to checkstyle-5.7-all.jar)

git config --add checkstyle.checkfile <-location of checkfile-> 
(should point to YourPrjCheckstyle.xml)


# Links


https://www.baeldung.com/git-move-uncommitted-work-to-new-branch


https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches

- Version Control with Git, 2nd Edition
  https://www.playframework.com/documentation/2.3.4/WorkingWithGit

http://sethrobertson.github.io/GitFixUm/fixup.html#discard_all_unpushed

https://cbx33.github.io/gitt/chap6-1.html