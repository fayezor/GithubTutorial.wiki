## RStudio and GitHub
Luckily for us statisticians, projects in RStudio are easily integrated with Git and GitHub. 

#### Create new RStudio project and track with Git

* "New Project" > "New Directory" > "Empty Project"
* Name the project and check "Create a git repository"
* Create new script to add into the directory
* After saving the script, it should appear in the "Git" tab in the environment/history panel
* Click the file you wish to add; the status should turn to green "A" for add
* Click "Commit", enter in a commit message and submit

You have now committed the current version of this file to your local repository! To push these changes from the local to the remote repository on GitHub...

You have now pushed your commit to GitHub, and should be able to see your files in your GitHub account. The Pull Push buttons in RStudio will now also work. Remember, after each Commit, you have to Push to GitHub, this doesn’t happen automatically.

#### Clone existing GitHub repository into RStudio project

* "New Project" > "Version Control"
* Enter GitHub repository URL

```bash
git config remote.origin.url git@github.com:ewenharrison/test.git
```