# Contributing to MMP

So you want to contribute to MMP, you ~~poor poor sucker~~ awesome person you!

## Development Environment 

1. Install [Vagrant](http://vagrantup.com) and [VirtualBox](https://www.virtualbox.org/).
2. Clone MMP: `git clone git@github.com:vhs/membership-manager-pro.git`
3. Run vagrant with `vagrant up` while VirtualBox is running and get a coffee. This can take a while.
4. Enter the VM with `vagrant ssh`.
5. Switch to the `/vagrant/tools` folder and run `php migrate.php`.
6. If everything went as planned, you can access your local dev site here: http://192.168.38.10

## Making changes

Start by fetching the latest copy of master then create a branch. How you branch is up to you but I recommend creating a branch for whatever feature or bugfix you are working on. If you have a few small bug fixes you can lump them together in one branch.

    git checkout -b my_awesome_branch

You don't have to push your branch to github but if you would like your work to be saved on github then push your branch there:

    git push --set-upstream origin my_awesome_branch
    
This command will push your changes but also set your local branch upstream to github (origin) using the branch name my_awesome_branch. --set-upstream is a one time command, future changes you can use "git push" like you normally would.

## Submitting your changes

If someone else has made some changes to master branch it's a good idea to update your branch with the latest version of master:

    git fetch
    git merge origin/master
   
Fetch will fetch all the changes in github (called origin in this case) and "git merge origin/master" will merge any changes in master on github to the current branch you are working on.

When writing your commit messages, be sure to include what issues this relates to. See [Closing issues via commit messages](https://help.github.com/articles/closing-issues-via-commit-messages/)

Now you have two options to submit your changes, from the command line or via pull request.

### Submitting a pull request

When everything is tested and you are ready to submit your changes to master then submit a pull request.

Start by pushing your branch to github as described above:

    git push --set-upstream origin my_awesome_branch
    
Then from github you will see your new branch with a button to create a new pull request. If you are not comfortable with the change have someone review the pull request for you. If you are comfortable with the change go ahead and merge it to master.

### From the command line

If you are really hard core you can also merge from the command line. Since you are pretty hard core I don't have to explain how it's done because you know what you are doing.

## Testing

First, before you merge in to master please test your code. Master should always be production ready. We have a test instance and you can checkout your test branch there for testing. 

Better yet, write a test case for your work before you write your code! Nothing attracts people of the opposite sex (or same sex) like a well written test case.

## Deployment

TODO: Two options here, we can tag versions to the code in the format of YY.MM.N eg, 15.01.01, 15.01.02 or we can have a stable branch that we can merge in to. Either work, stable branches work better when there are a lot of releases.

TODO: Running migration scripts