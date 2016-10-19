# Resolving a merge conflict

**Oh man!** Someone moved a tad faster than you or you purposefully made a change.

GitHub won't let you click the green merge button. Though you could manually merge from the command line and push your changes, this is bad practice, doesn't leave a paper trail and tends to lead to mistakes.

Luckily, resolving the change is probably a pretty straight-forward thing for you to knock out.

##How to make it work
You need to merge master (or staging or your target-merge branch) into your branch, commit the resolutions and push up the changes. Here's how:

```
# make sure you're up to date with the project locally
# in the terminal (hopefully iTerm2)

git checkout target-branch-name # likely git checkout master
git fetch # tracks all branches 
git pull # pulls up-to-date versions of branches you have locally

# checkout branch you're working on
git checkout my-working-branch
git merge target-branch-name # again, likely git merge master

# read merge conflict message carefully
# resolve conflict in listed files WITH CAUTION
# stage the changes for commit
git add /path/to/files
git commit -m "Resolve merge conflict in ..."

# push changes to git hub
Push git push
```

You should then be able to click the Green merge button.

![](https://media1.giphy.com/media/SaBxuoP9GUUYo/200.gif#33)