It gets a little confusing quickly. This is a quick wiki with the basics and breakout links only. 

Quicklinks
###[Resources](#Resources)
###[Background](#Background)
* [git push](#what-does-git-push-do)
* [git pull](#what-does-git-pull-do)
* [git checkout](#what-does-git-checkout-do)
* [making a branch](#branching-off-on-your-own)

###[Basic Git Workflow](#basic-git-workflow)
* [For making a feature](#for-making-a-feature)
* [For checking someone else's work](#For-checking-someone's-work)
* [Trouble Shooting](#trouble-shooting)

##Resources
If you are feeling advanced, check out this [great post of lesser know git commands](https://hackernoon.com/lesser-known-git-commands-151a1918a60#.rm0kwu92r).

Please follow [these style guidelines](http://chris.beams.io/posts/git-commit/) for writing stellar commit messages. 

You can configure git to use atom (or sublime) rather than vim and the command line if that'd make it more user friendly to do so!

Do so by running the following line from your terminal:

`git config --global core.editor "atom --wait"`

[Read more about using atom and git together here](http://blog.atom.io/2014/03/13/git-integration.html)


##Background
In the ideal environment for this project all of us will have the following:
- `local` dev environment on your computer 
- `origin` (GitHub)
- `heroku` (Heroku)

Each interacts with one another. Think of them all as directories (folders) that have some things in common with them. The origin is home base and where the "real" things live. As branches take trips away from home, they will grow and evolve. When you are ready to share your code with the group, you put it in the origin and then others can pull it down, check it out and see how it operates--making changes and pushing it back to the origin as appropriate.

Unlike the prework projects, we have continuous integration (CI) set up here. After your build passes CI, it will go straight to Heroku. As this is the case, there is **NEVER THE NEED** to do `git push heroku master`. If you find yourself doing so, something is wrong.  

##What does `git push` do?
Running a `git push` from the command line pushes the branch on your local machine to the origin IF there is an upstream branch. If there isn't git will give you command you the need to create one (`git push --set-upstream origin branch-name`).

##What does `git pull` do?
Running a `git pull` from the command line goes to the origin (github) and brings down the branches within that repo. In doing so it will get your local branches in step with what's going on in origin remote.
[Here is more info](https://git-scm.com/docs/git-pull)  

If that doesn't work go for a `git fetch` which grabs all branches on the server, regardless if you have them locally and are monitoring those branches OR NOT.

To fetch a branch, you simply need to run:

`git fetch origin`

This will fetch all of the remote branches for you. With the remote branches in hand, you now need to check out the branch you are interested in, giving you a local working copy:

##What does `git checkout` do?
`git checkout` is the magic to get on that __other__ branch you are after. Running a git checkout changes the branch you are on. You can tell which branch you are on based on the prefix in your terminal.

To see a list of all the branches you have access to run:

`git branch`

(See here for more info)[https://git-scm.com/docs/git-branch]

## Branching off on your own
You're on master but want to work on a different feature. A branch is a great sandbox for you to do so and won't affect any of the approved code that's made it to master. Creating one is easy peasy.

From the command line run the following:
`git checkout -b desired-branch-name`

This will create a new branch and check it out all at once.
In the terminal (ideally (iTerm2)[https://www.iterm2.com/]) you will then see you are on this fresh branch.

```
[path/to/pancakes][desired-branch-name]
-- User! >
```

It is important to note that a branch is created from the branch you were just on. If you are working on a new independent feature, it is usually best to branch off of `master` to be safe.

#Basic Git Workflow
##For making a feature
```
# make sure you have the most up to date copy of master
git fetch
git pull
git checkout master

# make a new branch and move to it
git checkout -b desired-branch-name

# commit you changes
git add -p
y
n
y
y
git commit -m "Adds all the good stuff"

# push your branch to GitHub
git push
git push --set-upstream origin branch-name #if not branch already on origin

#use GitHub to make a PR!
You did it!
```

##For checking someone else work
1. See which branch they are on

This can be done **at the top** of any PR. in this message:
`user wants to merge 4 commits into master from features/branch-name`

2. Get the changes into your local dev environment
Run the following commands
```
git fetch
git pull
```

3. Checkout the branch the changes are in
`git checkout branch-name-listed-in-PR`

4. Fire up a rails server and test away
```
rails s

# go to localhost:3000 in your fav browser and the changes should be there
```

####Trouble Shooting
If this isn't working for you, there is a chance your repo isn't properly configured. This may because you set up the project differently than prescribed. Perhaps you forked the project rather than cloning it...?

See (this wiki)[/Setting-up-repo-with-remotes] for ideas to fix it.