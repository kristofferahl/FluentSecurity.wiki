# Contribute to Fluent Security
Missing a feature or just want to help out? To maximize the chances of getting your pull-request accepted, please take a moment to read this guide on how to contribute to FluentSecurity.

## Setting up 

### 1) Fork the project
Fork the project and add an upstream for (https://github.com/kristofferahl/FluentSecurity.git).  
You can find [more info about forking](https://help.github.com/articles/fork-a-repo) on github's help pages.

### 2) Create a branch
**Feature branch** - Created from the develop branch
```C#
git checkout -b feature-abc develop
```

**Hotfix branch** - Created from the master branch
```C#
git checkout -b fix-abc master
```

[Read more about the branching model we use here](http://nvie.com/posts/a-successful-git-branching-model/)

### 3) Run setup script
To make sure you have a "working" copy of the project you should start by running `Build.bat` located in the root directory of the repository. This will create the `CommonAssemblyInfo.cs` and run all unit tests. If all goes well you are now set up to work.

## Work, work, work...
* First, make sure Visual Studio is set to use tabs instead of spaces. In the menu "Tools > Options > Text Editor > All Languages > Tabs" you set "Tab size" and "Indent size" to 4. "Keep tabs" should be checked.
* Keep your code changes small and focused. Small commits are preferred!
* Write tests!
* Write proper commit messages! Commit messages should be helpful to others.
* Do your work in the open. Share your ideas with the community as early as possible.

## Before sending the pull request

### 1) Pull
Pull changes from upstream (the official repository) to your `develop` branch.
```C#
git checkout develop
git pull upstream/develop
```

### 2) Rebase
Rebase your branch from develop.
```C#
git checkout feature-abc
git rebase develop
```

### 3) Merge
Finally, merge the feature branch into `develop`
```C#
git checkout develop
git merge --no-ff feature-abc
```

## Pull request
You're now ready to do a pull request. Make sure the pull-request has the correct destination branch. If it is a feature branch the destination should be `develop` and if it is a hotfix branch you should target the `master` branch. [Read more about pull-requests here.](https://help.github.com/articles/using-pull-requests)