## What is Git/GitHub?

* **Git** 
  * Version control system (VCS) for tracking changes in text files; written by the author of the Linux operating system
  * Most useful when combined with GitHub

* **GitHub**
  * The social and user interface that is built on top of the core technology that is **Git**
  * Allows you to share your code with the world, solicit improvements via pull requests and track issues

## Why use Git+GitHub?

* **Version control**
  * Keep track of changes in code, manuscripts, presentations, and data analysis projects
  * Easily explore differences between changes 
  * Make collaborations easier by merging changes
  * Easy to undo changes by going back to the snapshots of files saved over time

* **Makes sharing R packages easy**
  * Any R user can install your package with 2 lines of code; no need for CRAN
  * These R packages can be accompanied by documentation on accompanying website on GitHub

* **Reproducible research**
  * GitHub is like Facebook for programmers
  * Anyone can see anyone else's code and its entire history
  * Studying others' code is an invaluable learning tool
    * Example: Hadley Wickham's [ggplot2 code is all on GitHub](https://github.com/hadley/ggplot2)

* **Syncing across platforms**
  * Sync changes made to code on local laptop or remote server (examples later)

## Basic Terminology

* **Repository**: A repository (or repo) is the most basic element of GitHub. They're easiest to imagine as a project's folder. 
  * A repository contains all of the project files (including documentation), and stores each file's revision history.
  * Repositories can have multiple collaborators and can be either public or private.

* **Remote repository**: This is the version of your project that is hosted on the Internet or remote server (in this case github.com). It can be connected to local clones so that changes can be synced
  * No changes made here; used only to publish your code and allow others to read or write it

* **Local repository (_aka_ clone)**: The local repo is the working copy of the repo that lives on your computer instead of on a website's server somewhere.
  * With the local clone, you can edit the files in your preferred editor and use Git to keep track of your changes without having to be online. 
  * As you work, you take snapshots ("commits") of the changes you make, which can be "pushed" to the remote repo when yu're ready to sync things up. 

## Three States of Files

* The local repository contains **committed** files, or the snapshots taken of files. 

* A conceptual **working directory** holds files which have been **modified** or **added**. Git tracks changes to files between the working directory and local repository.

* After you've made some changes you're happy with, you can add the modified/added files into a conceptual **staging area**. These **staged** files will wait there to have their changes committed to the local repo.

![Diagram](http://image.slidesharecdn.com/gitbranchstregagycasestudywoogenius-140314152231-phpapp01/95/git-branch-stregagy-case-study-2-638.jpg?cb=1413975847)

## Create new repository

If this is your first time, see [here](https://help.github.com/articles/set-up-git/) for the GitHub guide on how to set up and authenticate git.

#### Starting from scratch
_e.g. For when you just got some stuff from a collaborator and want to start a fresh new analysis._

First, create new directory to contain the project and go into it.
```bash
mkdir projectdir
cd projectcat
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
You could just stop there, but in order for other users to see (or request to edit) your work, you'll need to connect it to GitHub. 

* Go to GitHub website and log in
* Click "Repository"
* Click "New" on upper right
* Name your project; note that this doesn't have to be the same name as the local repository
* If you don't already have a README, it's good practice to make one. 

Now, go back to the command line to connect your local repository to the remote repository hosted on GitHub. 
```bash
git remote add origin https://github.com/fayezor/ProjectCat.git
```

When you're ready, **git push** changes from local repository to the remote repository hosted on GitHub, where other users can see your changes. 
```bash=
git push -u origin master
```

## Branching and merging

Let's say you have a complex piece of code that is currently working but is non-optimal. Branching is a feature that allows you to explore changes while keeping the initial code intact. If you like your new changes, you can implement those changes by merging. If not, no harm done. 

Create a branch called "new_feature", and go into it. This is where we'll work on changes without affecting the original files. `git status` will tell you what branch you're on if you forgot. 
```bash 
git branch new_feature
git checkout new_feature
git status
```

Make some changes, add and commit them. Optionally, you can push to GitHub where you'll now be able to see the branch online.
```bash 
git push origin new_feature
```

If you like the changes, you can go into the master branch, and merge it with the new feature. 
```
git checkout master
git merge new_feature
```

When you're done with the branch, you can delete it from your local repo. 
```bash
git branch -d new_feature
```

You'll also need to delete it from your remote repo on GitHub. 
```bash
git push origin --delete new_feature
```