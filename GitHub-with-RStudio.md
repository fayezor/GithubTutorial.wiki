## RStudio and GitHub
Luckily for us statisticians, projects in RStudio are easily integrated with Git and GitHub. You can modify, add, commit, branch, and view file histories directly within RStudio. 

## Getting Started

First, you'll need to tell RStudio to use Git as its version control system. 

1. "Tools" > "Global Options"
2. Click "Git/SVN"
3. Click "Enable version control interface for RStudio projects"
4. If necessary, enter the path for your Git or SVN executable where provided. You can also create or add your RSA key for SSH if necessary.

#### Have local repo, want to create RStudio project

If you already have a local repo, in order to integrate its version control features with RStudio, you'll have to turn it into a project. 

* "New Project" > "Existing Directory"
* Select appropriate directory > "Create Directory"

#### Have remote repo, want to create RStudio project

If there is a remote repo (on GitHub) that's not already a local repo...

* "New Project" > "Version Control" > "Git"
* Provide repository URL (found on github.com) > "Create Directory"

#### Have RStudio project, want to add version control

* "Project Options" > "Version Control Options" > "Git"
* Restart RStudio to see Git enabled for the project

#### Create RStudio project AND version control from scratch

* "New Project" > "New Directory" > "Empty Project"
* Name the project and check "Create a git repository"

## Branching, Forking