* Create a working copy of a local repository:
```
$ git clone /path/to/repository
```

* Add one or more files to staging (index):
```
$ git add -i
```

* Commit changes to head (but not yet to the remote repository):
```
$ git commit

$ git commit -m "Commit message"
```

* Send changes to the master branch of your remote repository:
```
$ git push
```

* List the files you've changed and those you still need to add or commit:
```
$ git status
```

* If you haven't connected your local repository to a remote server, add the server to be able to push to it:
```
$ git remote add origin <server>
```

* List all currently configured remote repositories:
```
$ git remote -v
```

* Create a New Branch and switch to it
```
$ git checkout -b <branchname>
```

* Switch from one branch to another:
```
$ git checkout <branchname>
```

* List all the branches in your repo, and also tell you what branch you're currently in:
```
$ git branch
```

* Delete the featured branch
```
$ git branch -d <branchname>
```

* To merge a different branch into your active branch:
```
$ git merge <branchname>
```

* Instead, to drop all your local changes and commits, fetch the latest history from the server and point your local master branch at it, do this:

```
$ git fetch origin
```

* Run this to get your repository from your github account.

```
$ git reset --hard origin/master
```

* Delete branch from origin

```
$ git push origin --delete <branch name>
```

* Revert changes

```
$ git checkout -p
```