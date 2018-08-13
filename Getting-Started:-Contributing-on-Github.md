This guide will take you through getting started contributing to our GitHub repository, from zero through your first pull request!

### Step 0: Sign Up for a GitHub Account
Go to https://github.com/join to create your account.  Pick an easily recognizable user name, such as your initials, or first and last name.

More information can be found [here](https://help.github.com/articles/set-up-git).



### Step 1: Fork the bhima-2.x Repository
Now that you have your own account, it's time to "fork" the repository to your account.  Click on the "fork" button in the top right of the https://github.com/IMA-WorldHealth/bhima-2.X.  This will copy the repository to your account.

More information can be found [here](https://help.github.com/articles/fork-a-repo/).



### Step 2: Clone your bhima-2.x Repository
Now you have your own copy of the code online. You must clone the repository locally using [git](https://git-scm.com/).  To clone your repository, simply type the command below, replacing `$YOUR_USERBNAME` with the account name you created in [Step 0](https://github.com/IMA-WorldHealth/bhima-2.X/wiki/Getting-Started%3A-Contributing-on-Github/_edit#step-0-sign-up-for-a-github-account).
```sh
git clone git@github.com:$YOUR_USERNAME/bhima-2.X.git
```



### Step 3: Add IMA-WorldHealth as an Upstream Remote
In order to stay up to date with the changes in the IMA-WorldHealth/bhima-2.x repository, you'll need to add it as  a remote.  It is common to name the remote `upstream`, but you can name it whatever you want.  Below, we'll use `upstream` as the name.
```sh
git remote add upstream https://github.com/IMA-WorldHealth/bhima-2.X.git
```



### Step 4: Find an Issue to Work On
All our work is documented by [issues](https://github.com/IMA-WorldHealth/bhima-2.X/issues).  Issues are usually either feature requests, bug reports, design discussions, or proposals for code and procedural enhancements. Anyone can create them - including you!

A good place to start is the issues labeled [First Time Contributor](https://github.com/IMA-WorldHealth/bhima-2.X/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).  These are usually simple to tackle and are marked so that a new contributor can easily jump in.



### Step 5: Comment on the issue you chose
Once you decide on an issue to work on, make a comment stating that you will work on it.  You will usually get that issue assigned to you.

[Here](https://github.com/IMA-WorldHealth/bhima-2.X/issues/1668#issuecomment-304866384) is a good example of a comment before working on an issue.

In case your forget what you should be working on, you can browse all the issues you are assigned - both those open and closed.  For example, [here](https://github.codocumentm/IMA-WorldHealth/bhima-2.X/issues?q=assignee%3Alomamech+is%3Aclosed) are all the issues closed by @lomamech.



### Step 6: Begin a new local branch
Now that you have your issue, you can begin actually writing code!  Create a branch to work on locally.  [We have some advice on git branch names on the wiki](https://github.com/IMA-WorldHealth/bhima-2.X/wiki).

Let's walk through the steps to starting your first branch:
```sh
# first, let's fetch from our upstream remote to make sure we have the latest code
git fetch upstream

# switch to the master branch
git checkout master

# update your master to the upstream's master
git merge upstream/master

# check out a new branch off your master branch
# the -b flag will create a new branch
git checkout -b feature-your-new-feature-branch
```



### Step 7: Write Some Code
This is the fun part.  You get to implement your feature, fix, or enhancement.  Enjoy!



### Step 8: Commit your Work
While working, you should frequently commit your work using `git commit`.  Committing will ask you for a commit message - we use the same commit message syntax as AngularJS.  [See our advice on commit message syntax](https://github.com/IMA-WorldHealth/bhima-2.X/wiki/Contributing:-Commit-Message-Syntax).
```sh
# add all the files you have changed (git calls this "staging")
git add .

# commit the changes with a nice message
git commit 
```



### Step 9: Pushing your branch to GitHub
Now that you have one or more commits on a branch, you need to contribute it back to the main IMA-WorldHealth/bhima-2.x repository.  To accomplish this, you must push your code to your personal remote repository `origin`.
```sh
# push your work to github.com/$YOUR_USERNAME/bhima-2.x
git push origin feature-your-feature-branch
```



### Step 10: Open a Pull Request
You are almost done!  It is time to [open a new pull request](https://github.com/IMA-WorldHealth/bhima-2.X/compare?expand=1).  On one side, you should have the IMA-WorldHealth `master` branch.  On the other, choose your repository and your branch.  Then, click "Create a Pull Request".

More information can be found [here](https://help.github.com/articles/about-pull-requests/).



### Step 11: Return to Step 4
That's it!  You've made your first contribution!  The project maintainers will either approve your pull request and merge it, or will ask you to make some changes.  All changes will be made to your local branch ([step 6](https://github.com/IMA-WorldHealth/bhima-2.X/wiki/Getting-Started%3A-Contributing-on-Github/_edit#step-6-begin-a-new-local-branch)), committed ([step 8](https://github.com/IMA-WorldHealth/bhima-2.X/wiki/Getting-Started%3A-Contributing-on-Github/_edit#step-8-commit-your-work)), and then pushed back up to the GitHub same branch ([step 9](https://github.com/IMA-WorldHealth/bhima-2.X/wiki/Getting-Started%3A-Contributing-on-Github/_edit#step-9-pushing-your-branch-to-github)).  Once your code has been merged, go ahead and find another issue to work on ([step 4](https://github.com/IMA-WorldHealth/bhima-2.X/wiki/Getting-Started%3A-Contributing-on-Github/_edit#step-4-find-an-issue-to-work-on))!