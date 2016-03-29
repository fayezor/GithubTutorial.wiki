## Why GitHub?

* **Version control**
  * Keep track of changes in code, manuscripts, presentations, and data analysis projects
  * Easily explore differences between changes 
  * Make collaborations easier by merging changes

* **Syncing across platforms**
  * Sync changes made to code on local laptop or remote server (examples later)

* **Reproducible research**
  * GitHub is like Facebook for programmers
  * Anyone can see anyone else's code and its entire history
  * Studying others' code is an invaluable learning tool
    * Example: Hadley Wickham's [ggplot2 code is all on GitHub](https://github.com/hadley/ggplot2)

## Getting started

If this is your first time, see [here](https://help.github.com/articles/set-up-git/) for the GitHub guide on how to set up and authenticate git.

#### Basic concepts

* **Git**: Git is an open source program for tracking changes in text files. It was written by the author of the Linux operating system, and is the core technology that GitHub, the social and user interface, is built on top of.

* **Repository**: A repository is the most basic element of GitHub. They're easiest to imagine as a project's folder. 
  * A repository contains all of the project files (including documentation), and stores each file's revision history.
  * Repositories can have multiple collaborators and can be either public or private.

* **Clone**: A clone is a copy of a repository that lives on your computer(s) instead of on a website's server somewhere.
  * With your clone you can edit the files in your preferred editor and use Git to keep track of your changes without having to be online. 
  * The clone is connected to the remote version so that changes can be synced between the two. You can "push" your local changes to the remote to keep them synced.

* **Remote**: This is the version of something that is hosted on a server (in this case GitHub.com). It can be connected to local clones so that changes can be synced.

#### Typical usage

![Diagram](http://image.slidesharecdn.com/gitbranchstregagycasestudywoogenius-140314152231-phpapp01/95/git-branch-stregagy-case-study-2-638.jpg?cb=1413975847)

## Create new repository

#### Starting from scratch
_e.g. For when you just got some stuff from a collaborator and want to start a fresh new analysis._

First, create new directory to contain the project and go into it.
```bash
mkdir project_dir
cd project_dir
```

**git init** initializes `git` version control on the directory. 
```bash
git init
```

Write some code in some files. A typical first file is a README file with some notes to the purpose of the repository.
```bash
echo -e "# Project Cat \nFaye likes cats." >> README.md
```

Now that there are some modifications, **git add** indicates that any changes to the files are ready to be committed.
```bash
git add README.md
# Can also add all files at once
# git add . 
```

**git commit** will take the files with changes, and commit those changes to the local repository. After the `-m`, add a few words to briefly state the change.
```bash
git commit -m "Initialize repo with README file"
```

#### Starting from existing directory
_For when you already have an existing project you want to start tracking with git._

```bash
# Go into the already existing project directory.
cd project_dir
# Initiate git 
git init
# Add all the files to be committed
git add .
# Commit the changes
git commit -m "First commit"
```

Congratulations! You now have a local git repository. 

#### Connect to GitHub
Now, in order for other users to see your work, you'll need to connect it to GitHub. 

* Go to GitHub website and log in
* Click "Repository"
* Click "New" on upper right
* Name your project; note that this doesn't have to be the same name as the local repository (I've named my project ProjectCat)
* If you don't already have a README, it's good practice to make one. 

Now, go back to the command line to connect your local repository to the remote repository hosted on GitHub. 
```bash
git remote add origin https://github.com/fayezor/ProjectCat.git
```

When you're ready, **git push** changes from local repository to the remote repository hosted on GitHub, where other users can see your changes. 
```bash=
git push -u origin master
```

## Typical use

## Contribute to repository

## Merge conflicts

## Branching

## Laptop/server code syncing