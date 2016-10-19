# Pancakes Wiki
This is the best place to put docs for the app. 

As the app grows, so too will the necessary knowledge base to contribute. As you add things in and decisions are made, please update this living document so that no one has to scroll deep in slack or `phone a friend` to uncover things. 

#Directory
### Basics
- [Setting up repo with remotes](#setting-up-repo-with-remotes)
- [Pipeline](#pipeline)
- [[Resolving a merge conflict]]

### Resources
- [Writing Commit Messages](#resources-1)  
- [Lesser Known Git Commands](#resources-1)

## Setting up repo with remotes
Setting up the basic app is just a few quick steps from the command line.

```
# from command line cd to where you want to place the directory
cd ~/Desktop/sample/parent/path
# use mkdir new_dir_name if you want to add a new parent folder

# clone the git repo
git clone git@github.com:fire-cakes/pancakes.git
	
# cd into the new app directory
cd pancakes

# basics
bundle install
rake db:create
	
# add heroku as remote
git remote add heroku https://git.heroku.com/full-stack-pancakes.git
```

## Pipeline
We are using Travis CI and Heroku to cover our infrastructure needs.

After you push to GitHub, a build is initiated within Travis CI.
You can view the status of this build [here](https://travis-ci.org/fire-cakes/pancakes/builds)

If the build passes the test suite, an auto-deploy is then triggered inside of Heroku. It will take a few minutes before the changes are live. 



## Resources
**[Writing Good Commit Messages](http://chris.beams.io/posts/git-commit/)**

This is a sample guide of what it takes to write a good commit message. Please use it as a guide.


**[Lesser Known Git Commands](https://hackernoon.com/lesser-known-git-commands-151a1918a60#.rm0kwu92r)**

Git is powerful. There are a slew of goodies in here.