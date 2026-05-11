

### git configuration

you need to set some info on your computer git, globaly (if you don't want it globaly don't use --global) :

```
git config --global user.name "mhmdjavad"
git config --global user.email "mhmdjavad.safi@gmail.com"
```


### start

to start a new git project:
```
git init
```

staging:
```
git add <file name>/.
```

commiting:
```
git commit
git commit -m "a message!"
```

how to see the history of the commitments?
```
git log
```

just want to see the last like 3 commitments? use:
```
git log -3
```

wanna see the branches? in a graph? use:
```
git log --graph
```

just one see a really brief version of git log? use:
```
git log --oneline
```



### show
you can use the command show, to see the changes and updates in each commitment:
```
git show <uid of the commitment>
```


### going back
if a file is staged and you want to unstage it, there are two ways to do so:
```
git restore --staged <file name>
git reset <file name>
```

and if you want to get back all the modifications to the last snapshot, use:
```
git checkout <file name>
```


### branching
to create a new branch use:
```
git branch <branch name>
```
to switch to another branch after its creation use:
```
git checkout <branch name>
```

to create a brach and right after that, checkout to it, you can use:
```
git checkout -b <branch name>
```

#### merging

now we want to merge the changes to the master branch, what do we do?

first we need to checkout to the master branch, so whenever you want to merge two branches, you need to first checkout to the root which you want to merge with. (remmember this point!)

then we use this command:
```
git merge <branch name>
```


when you are done, working with a branch you can delete it useing:
```
git branch -d <branch name>
```


### interacting with github

to add a new remote we use:
```
git remote add <remote name> <remote url>
```

and to push the project to the origin we use:
```
git push -u <remote name> <the branch name>
```

## fetch
to chack whether the is a new update in the remote repository that we need to pull, we use the command:
```
git fetch
```
and then if you use:
```
git status
```
it will tell you that your local repository is behind the remote one, then you need to pull the changes from the remote repository.

wait wait wait, you shouldn't use git pull, instead you need to use git merge, since you need to merge the remote with your own project!

oh wait again, but if you use pull, it actually does both of this jobs, meaning that first it fetches and then merge automaticlly! ok then just use pull, thats ok.

