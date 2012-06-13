# Contribute to FluentSecurity
Missing a feature or just want to help out? To maximize the chances of getting your pull-request accepted, please take a moment to read this guide on how to contribute to FluentSecurity.

## Setting up 
1. Fork the project and add an upstream for (https://github.com/kristofferahl/FluentSecurity.git).  
You can find [more info about forking](https://help.github.com/articles/fork-a-repo) on github's help pages.
2. Create a `feature` or `hotfix` branch.  
**Feature branch** - Created from the develop branch
```
git checkout -b feature-abc develop
```
**Hotfix branch** - Created from the master branch
```
git checkout -b hotfix-abc master
```
[Read more about the branching model we use here](http://nvie.com/posts/a-successful-git-branching-model/)
3. To make sure you have a "working" copy of the project you should start by running `Build.bat` located in the root directory of the repository. This will create the `CommonAssemblyInfo.cs` and run all unit tests. If all goes well you are now set up to work.

## Work, work, work...
* Please, try to keep your changes small and focused. Small commits are preferred.
* Write tests!
* Write proper commit messages! Commit messages should be helpful to others.
* Do your work in the open. Share your ideas with the community as early as possible.

## Before sending the pull request

1. Pull in changes to your `develop` branch from the official repository.
```
git checkout develop
git pull upstream/develop
```

2. Rebase your feature branch against develop.
```
git checkout my-feature-branch
git rebase develop
```
3. Finally, merge in you feature branch to `develop`
```
git checkout develop
git merge --no-ff my-feature-branch
```

## Pull request
Now you can do the pull request against the official develop branch. [Read more about pull-requests here.](https://help.github.com/articles/using-pull-requests)