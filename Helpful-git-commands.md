## Create a sandbox to work

Use Windows Explorer to create a directory to hold your code.

                        or

Open Git Bash and enter the following:

`cd`

`mkdir _folder-name_`

## Clone the GitHub repository

This is only necessary once and is best done into an empty directory.  

1. Open VS Code from the `FRC VS Code 2020` shortcut on the desktop.
2. File->Open Folder, and browse to the folder you created above (e.g. C:\Users\_username_\_folder-name_)
3. `Ctrl-Shift-P` to open the command window
4. Type `git clone` into the command window.
5. Paste `https://github.com/hackbots-3414/2021-Preseason.git` into the prompt.
6. VS Code will prompt you to select a destination folder.  Again, browse to select the folder you created (e.g. C:\Users\_username_\_folder-name_).
7. In the lower right, VS Code will ask if you would like to open the cloned repository.  Click Open.
If you look in Windows Explorer, you will see you now have a folder, 2021-Preseason, inside the folder you created.

Alternatively, from Git Bash:

Change directory into the folder you created:

`cd _folder-name_`

Run the command:

`git clone https://github.com/hackbots-3414/2021-Preseason.git`

## Create a branch to make your changes

In VS Code, in the very bottom left, below the gear icon, the current branch is displayed (e.g. main, perhaps master).  Click the name, and the command window will open at the top of VS Code.  Click "+ Create a new branch" and enter a good name into the prompt.  A good name will not have spaces, might contain your name, and might contain a brief name for the feature you are going to create (e.g. mr.z-drivetrain).  The new branch will display in the bottom left.

Or, from Git Bash, from within the project directory, run the command:

`git checkout -b _branch-name_`

## Making changes

Make your changes within VS Code.  Add or delete files, change files, whatever is necessary to accomplish your goal.

When you reach a logical place to stop, make sure all of your files are saved.  You now need to tell git which changes you want tracked.

In VS Code, clicking the third icon under File, 3 dots representing a main branch and a diverging branch, will show all modifications.  Next to each file is a letter indicating the type of change.  U is for a new, "untracked" file.  M is for a "modified" file.  D is for a "deleted" file.  Click the + to tell git to include that change in the next commit.

When all changes have been added to staging, you are ready to commit.  Enter a comment, a short description of what your changes do, into the Message box above the CHANGES heading.  Use `Ctrl-Enter` to tell VS Code to complete the commit.

Alternatively from Git Bash, run the command:

`git status`

To see what files are untracked, which were modified, and which were deleted.  For each file, run the command:

`git add _path-to-file-with-filename_`

This will add the change to staging.  Finally, once all changes have been added, run:

`git commit -m "_A short description of the change_"`

The -m and double-quotes are important.

## Pushing changes to GitHub

You may wish to make several commits before pushing to GitHub.  You may want to push immediately following a commit.  Git supports both.

From VS Code, after making a commit, you will see a small cloud with an arrow pointing up next to your branch name in the bottom left.  Click that cloud to publish (push) your changes to GitHub.  When the arrows stop spinning, your branch and changes will be viewable on the web and for others to see.

Alternatively, from Git Bash, from the project directory (folder), run the command:

`git push origin _branch-name_`

or, more simply (but not the best practice):

`git push`

Note that if this is the first time you've pushed from the command line, git may complain about the local branch not having an upstream branch.  That's OK - it will show you the command you need to run to fix that.  Simply copy/paste the command it gives you, or retype it.  Press the enter key, and your changes will be viewable on the web.

## Creating a Pull Request

When you want others to work with your changes, it's time to create a Pull Request.  Open https://github.com/hackbots-3414/2021-Preseason in your browser and login to GitHub.  You may see a message that your branch had changes a few minutes ago, with a big green button to the right "Compare & pull request".  Click that button.  

A new page will display showing all of your changes on your branch since the branch was created or the last pull request.  Leave a comment in the comment window about what you've done, how you know it won't break other code, and why it is time to merge it to main / master.  

Click the gear next to Reviewers to the right of the comment box.  Type `sra` in the box and click the Programming Lead's name.  She will review the code and complete the merge to main / master.  

## Merging changes on main / master to your branch

As many people contribute to main / master, your local feature branch will start to fall behind.  To take advantage of other contributions, you will need to merge the main / master branch into your local branch.  Before attempting this, make sure to stage (git add...) and commit (git commit -m "...") all of your work.  If you don't like the result of the merge, this commit will give you an easy way to go back to what you had.

### TODO: add instructions for doing this within VS Code

From Git Bash, in the project directory (folder), run the commands:

`git fetch`

`git merge main`

The fetch command updates your local git with the latest changes from GitHub.  It can safely be run at any time as it does not modify your working directory tree.

The merge command takes the latest from main and performs a merge on your working tree, on your working branch.  In many cases, git will automatically merge just fine.  In some cases, it will need some help and will tell you which files need human attention.  Within these files, it will put big, ugly eye-catchers (e.g. ======================>) into the places it couldn't figure out what to do.  Once you have gotten everything merged, run:

`git status`

`git add .....`

`git commit -m "Completed merge from main"`

The status will tell you what files were modified.  For each of these, you will need to do a git add.  Finally, the commit marks the merge complete.  You can continue making changes, knowing that you have greatly reduced the amount of work your Programming Lead will have to do when you add, commit, push and create your Pull Request.


## Ooops - scrap that, I want to go back

If a merge goes wrong, an experiment fails, or you just want to throw away what you have, the reset command will return you to your last commit.

From Git Bash, in the project directory (folder), run:

`git reset --hard`

Your working tree is restored to your last commit.


## Bringing an existing tree in sync with 'main' to start a new feature

If your working tree is far behind the main / master branch, it should be updated before creating a new feature branch and starting a new set of changes.  All of your current work should be committed and pushed, or, OK to throw away.

From Git Bash, in the project directory (folder), run:

`git fetch`

`git checkout main`

`git reset --hard`

`git pull`

This updates your local git repository with the latest changes from GitHub (git fetch), switches your working tree to the 'main' branch, drops any changes (git reset), and then pulls your working tree ahead to match main.  You are now free to do a git checkout -b to create a new branch and start a new set of changes.
 