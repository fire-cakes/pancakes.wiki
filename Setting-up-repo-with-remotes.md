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