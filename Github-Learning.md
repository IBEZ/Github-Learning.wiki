**Git command**
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB
$ git config --global user.name "Muhamamd Zohaib"
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB
$ git config --global user.email zohaibmalik665@gmail.com
**Initiate**
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB
$ git init
Initialized empty Git repository in C:/Users/zohai/Desktop/GITHUB/.git/
**Command for folder**
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ mkdir hope (making folder command)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git status
On branch master
No commits yet
nothing to commit (create/copy files and use "git add" to track)
while creating commit 
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git add .
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git commit -m “first commit”
nothing
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git log -p
fatal: your current branch 'master' does not have any commits yet
creates text file(.txt,.jpg,etc)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ touch f.txt
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ touch f1.txt
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ touch f3.txt
Commit command initial (message )
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git add .
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git commit -m "first commit"
[master (root-commit) fa68f81] first commit
 3 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 f.txt
 create mode 100644 f1.txt
 create mode 100644 f3.txt
Log command(history)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git log
commit fa68f81d53231902bc90dbf951e494329b938685 (HEAD -> master)
Author: Muhamamd Zohaib <zohaibmalik665@gmail.com>
Date:   Sun May 26 01:23:39 2019 +0500
    first commit
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git status
On branch master
nothing to commit, working tree clean
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git log -p
commit fa68f81d53231902bc90dbf951e494329b938685 (HEAD -> master)
Author: Muhamamd Zohaib <zohaibmalik665@gmail.com>
Date:   Sun May 26 01:23:39 2019 +0500
    first commit
diff --git a/f.txt b/f.txt
new file mode 100644
index 0000000..e69de29
diff --git a/f1.txt b/f1.txt
new file mode 100644
index 0000000..e69de29
diff --git a/f3.txt b/f3.txt
new file mode 100644
index 0000000..e69de29
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git add .
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git commit -m "branch commit"
On branch master
nothing to commit, working tree clean

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git branch -v
* master fa68f81 first commit
Creates Branches
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git branch log

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git branch sign

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git branch A1
Branch history check
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git branch -v
  A1     fa68f81 first commit
  log    fa68f81 first commit
* master fa68f81 first commit
  sign   fa68f81 first commit
Commit(message)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git add .

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git commit -m "branch commit"
On branch master
nothing to commit, working tree clean
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git checkout A1
Switched to branch 'A1'
Changing branches (One branch to another branches)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (A1)
$ git checkout log
Switched to branch 'log'
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (log)
$ git checkout sign                                                                                                                                                     Switched to branch 'sign'
Check status
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ git status
On branch sign
nothing to commit, working tree clean
History
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ git log
commit fa68f81d53231902bc90dbf951e494329b938685 (HEAD -> sign, master, log, A1)
Author: Muhamamd Zohaib <zohaibmalik665@gmail.com>
Date:   Sun May 26 01:23:39 2019 +0500

    first commit

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ git stash list
Commit(message)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ git add .
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ git commit -m "Second branch"
On branch sign
nothing to commit, working tree clean
**check branches status**
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ git branch -v
  A1     fa68f81 first commit
  log    fa68f81 first commit
  master fa68f81 first commit
* sign   fa68f81 first commit
Checkout (Move one branch to another branches)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ git checkout master
Switched to branch 'master'

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git checkout A1
Switched to branch 'A1'

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (A1)
$ touch b1.text

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (A1)
$ git checkout log
Switched to branch 'log'

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (log)
$ touch l1.txt

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (log)
$ git checkout sign
Switched to branch 'sign'

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ touch s1.txt

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (sign)
$ git checkout master
Switched to branch 'master'

zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git branch -v
  A1     fa68f81 first commit
  log    fa68f81 first commit
* master fa68f81 first commit
  sign   fa68f81 first commit
Combine (merge)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git merge A1 log sign
Already up to date.
Check branch history(status)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git branch -v
  A1     fa68f81 first commit
  log    fa68f81 first commit
* master fa68f81 first commit
  sign   fa68f81 first commit

**second commit**
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
git add .
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git commit -m "branches merge"
[master 61e1a7a] branches merge
 3 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 b1.text
 create mode 100644 l1.txt
 create mode 100644 s1.txt
Log (history)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git log
commit 61e1a7adf70b873e9fd7f12f05511a4aac8181fa (HEAD -> master)
Author: Muhamamd Zohaib <zohaibmalik665@gmail.com>
Date:   Sun May 26 01:47:55 2019 +0500

    branches merge

commit fa68f81d53231902bc90dbf951e494329b938685 (sign, log, A1)
Author: Muhamamd Zohaib <zohaibmalik665@gmail.com>
Date:   Sun May 26 01:23:39 2019 +0500

    first commit
Work upload online(github) intital
Remote add origin (url) for upload your work on github
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git remote add origin https://github.com/IBEZ/GitHub
Check status
Push origin command send your entire work on github(website)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git push origin -u --all
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 433 bytes | 72.00 KiB/s, done.
Total 5 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), done.
To https://github.com/IBEZ/GitHub
 * [new branch]      A1 -> A1
 * [new branch]      log -> log
 * [new branch]      master -> master
 * [new branch]      sign -> sign
Branch 'A1' set up to track remote branch 'A1' from 'origin'.
Branch 'log' set up to track remote branch 'log' from 'origin'.
Branch 'master' set up to track remote branch 'master' from 'origin'.
Branch 'sign' set up to track remote branch 'sign' from 'origin'.
Remote -v (choices)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git remote -v
origin  https://github.com/IBEZ/GitHub (fetch)
origin  https://github.com/IBEZ/GitHub (push)
Clone (Download your data)
zohai@DESKTOP-K12JC4A MINGW64 ~/Desktop/GITHUB (master)
$ git clone https://github.com/IBEZ/GitHub.git

Cloning into 'GitHub'...
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 5 (delta 1), reused 5 (delta 1), pack-reused 0
Unpacking objects: 100% (5/5), done.
