# Git



## What is Git?
Git is an open-source distributed version control system. It is designed to handle minor to major projects with high speed and efficiency. It is developed to co-ordinate the work among the developers. The version control allows us to track and work together with our team members at the same workspace.

## Features of Git
![image](https://user-images.githubusercontent.com/98448110/221163171-3e4bf001-26cd-4d92-bded-dba1d7455fc3.png)

*  **Open Source**
  Git is an open-source tool. It is released under the GPL (General Public License) license.

* **Scalable**
  Git is scalable, which means when the number of users increases, the Git can easily handle such situations.

* **Distributed**
  One of Git's great features is that it is distributed. Distributed means that instead of switching the project to another 
  machine, we can create a "clone" of the entire repository. Also, instead of just having one central repository that you send 
  changes to, every user has their own repository that contains the entire commit history of the project.
  
![image](https://user-images.githubusercontent.com/98448110/221165294-a9d1c96d-2c4f-45ff-bf09-f69e0db87b2c.png)

* **Security**
  Git is secure. It uses the SHA1 (Secure Hash Function) to name and identify objects within its repository. Files and commits 
  are checked and retrieved by its checksum at the time of checkout. It stores its history in such a way that the ID of 
  particular commits depends upon the complete development history leading up to that commit. Once it is published, one cannot 
  make changes to its old version.

* **Speed**
  Git is very fast, so it can complete all the tasks in a while. Most of the git operations are done on the local repository, 
  so it provides a huge speed. Also, a centralized version control system continually communicates with a server somewhere.
  
## Git Configuration
We use **git config** command for configuration settings in Git. The git config command is a convenience function that is used to set Git configuration values on a global or local project level. Executing git config will modify a configuration text file. We'll be covering common configuration settings like email, username, and editor. The most basic use case for git config is to invoke it with a configuration name, which will display the set value at that name. Configuration names are dot delimited strings composed of a 'section' and a 'key' based on their hierarchy. For example: user.email.

 
`git config user.email`

In this example, email is a child property of the user configuration block. This will return the configured email address, if any, that Git will associate with locally created commits.

### git config levels and files

The git config command can accept arguments to specify which configuration level to operate on. The following configuration levels are available:

**--local**

By default, git config will write to a local level if no configuration option is passed. Local level configuration is applied to the context repository git config gets invoked in. Local configuration values are stored in a file that can be found in the repo's .git directory: .git/config
 

**--global**

Global level configuration is user-specific, meaning it is applied to an operating system user. Global configuration values are stored in a file that is located in a user's home directory. ~ /.gitconfig on unix systems and C:\Users\\.gitconfig on windows

 **--system**

System-level configuration is applied across an entire machine. This covers all users on an operating system and all repos. The system level configuration file lives in a gitconfig file off the system root path. $(prefix)/etc/gitconfig on unix systems. On windows this file can be found at C:\Documents and Settings\All Users\Application Data\Git\config on Windows XP, and in C:\ProgramData\Git\config on Windows Vista and newer.

Thus the order of priority for configuration levels is: local, global, system. This means when looking for a configuration value, Git will start at the local level and bubble up to the system level.
 

 **Writing a value**
 
`git config --global user.email "your_email@example.com"`

This example writes the value your_email@example.com to the configuration name user.email. It uses the **--global** flag so this value is set for the current operating system user.

## Git Repository

Repositories in Git contain a collection of files of various different versions of a Project. These files are imported from the repository into the local server of the user for further updations and modifications in the content of the file. A VCS or the version control systems is used to create these versions and store them in a specific place termed a repository. The process of copying the content from an existing Git Repository with the help of various Git Tools is termed cloning.

Once the cloning process is done, the user gets the complete repository on his local machine. Git by default assumes the work to be done on the repository is as a user, once the cloning is done. Users can also create a new repository or delete an existing repository. To delete a repository, the simpler way is to just delete the folder containing the repository. Repositories can be divided into two types based on the usage on a server. These are:

**Bare Repositories:** These repositories are used to share the changes that are done by different developers. A user is not allowed to modify this repository or create a new version for this repository based on the modifications done.

**Non-bare Repositories:** Non-bare repositories are user-friendly and hence allow the user to create new modifications of files and also create new versions for the repositories. The cloning process by default creates a non-bare repository if any parameter is not specified during the clone operation.

## Commit

The git commit command captures a snapshot of the project's currently staged changes. Committed snapshots can be thought of as “safe” versions of a project—Git will never change them unless you explicitly ask it to. Prior to the execution of git commit, The git add command is used to promote or 'stage' changes to the project that will be stored in a commit. These two commands git commit and git add are two of the most frequently used.

  ![2023-02-27 (2)](https://user-images.githubusercontent.com/98448110/221489393-44371e75-dc6e-4920-9a08-1cb0a0c90fa9.png)


**Command options**

`git commit`

Commit the staged snapshot. This will launch a text editor prompting you for a commit message. After you’ve entered a message, save the file and close the editor to create the actual commit.

`git commit -a`

Commit a snapshot of all changes in the working directory. This only includes modifications to tracked files (those that have been added with git add at some point in their history).

`git commit -m "commit message"`

A shortcut command that immediately creates a commit with a passed commit message. By default, git commit will open up the locally configured text editor, and prompt for a commit message to be entered. Passing the -m option will forgo the text editor prompt in-favor of an inline message.

`git commit -am "commit message"`

A power user shortcut command that combines the -a and -m options. This combination immediately creates a commit of all the staged changes and takes an inline commit message.

`git commit --amend`

This option adds another level of functionality to the commit command. Passing this option will modify the last commit. Instead of creating a new commit, staged changes will be added to the previous commit. This command will open up the system's configured text editor and prompt to change the previously specified commit message.


## Git Life Cycle

![image](https://user-images.githubusercontent.com/98448110/221471989-2476edfe-6731-4f82-a314-f25eaffe3b54.png)

In **Step – 1**, We first clone any of the code residing in the remote repository to make our own local repository.

In **Step-2**, we edit the files that we have cloned in our local repository and make the necessary changes in it.

In **Step-3**, we commit our changes by first adding them to our staging area and committing them with a commit message.

In **Step – 4** and **Step-5** we first check whether there are any of the changes done in the remote repository by some other users and we first pull that changes.

If there are no changes we directly proceed with **Step – 6** in which we push our changes to the remote repository and we are done with our work.


When a directory is made a git repository, there are mainly 3 states which make the essence of Git Version Control System. The three states are – 

* Working Directory
* Staging Area
* Git Directory



**1. Working Directory** 

Whenever we want to initialize our local project directory to make it a git repository, we use the git init command. After this command, git becomes aware of the files in the project although it doesn’t track the files yet. The files are further tracked in the staging area. 

`git init`


**2. Staging Area**
 
Now, to track the different versions of our files we use the command git add. We can term a staging area as a place where different versions of our files are stored. git add command copies the version of your file from your working directory to the staging area. We can, however, choose which files we need to add to the staging area because in our working directory there are some files that we don’t want to get tracked, examples include node modules, env files, temporary files, etc. 

// to specify which file to add to the staging area

`git add <filename>  `

// to add all files of the working directory to the staging area

`git add . ` 


**3. Git Directory**

Now since we have all the files that are to be tracked and are ready in the staging area, we are ready to commit our files using the git commit command. Commit helps us in keeping the track of the metadata of the files in our staging area. We specify every commit with a message which tells what the commit is about. Git preserves the information or the metadata of the files that were committed in a Git Directory which helps Git in tracking files and basically it preserves the photocopy of the committed files. Commit also stores the name of the author who did the commit, files that are committed, and the date at which they are committed along with the commit message.

`git commit -m <Commit Message>`


## File Status Life Cycle

![image](https://user-images.githubusercontent.com/98448110/221473551-73e87dd3-3402-49b5-9a10-41b588caf14d.png)


## .gitignore

Git sees every file in your working copy as one of three things:

**tracked** - a file which has been previously staged or committed.

**untracked** - a file which has not been staged or committed.

**ignored** - a file which Git has been explicitly told to ignore.

Ignored files are usually build artifacts and machine generated files that can be derived from your repository source or should otherwise not be committed. Some common examples are:

* dependency caches, such as the contents of `/node_modules` or` /packages`

* compiled code, such as `.o`, `.pyc`, and `.class` files

* build output directories, such as `/bin`, `/out`, or `/target`

* files generated at runtime, such as `.log`, `.lock`, or `.tmp`

* hidden system files, such as `.DS_Store` or `Thumbs.db`

* personal IDE config files, such as `.idea/workspace.xml`

Ignored files are tracked in a special file named `.gitignore` that is checked in at the root of your repository. There is no explicit git ignore command: instead the `.gitignore` file must be edited and committed by hand when you have new files that you wish to ignore. `.gitignore` files contain patterns that are matched against file names in your repository to determine whether or not they should be ignored.

### .gitignore patterns

.gitignore uses globbing patterns to match against file names. You can construct your patterns using various symbols:

`**/logs` : You can prepend a pattern with a double asterisk to match directories anywhere in the repository.

`**/logs/debug.log` : You can also use a double asterisk to match files based on their name and the name of their parent directory.

`*.log` : An asterisk is a wildcard that matches zero or more characters.

`*.log`
`!important.log`  : Prepending an exclamation mark to a pattern negates it. If a file matches a pattern, but also matches a negating pattern defined later in the file, it will not be ignored.

`/debug.log` : Prepending a slash matches files only in the repository root.

`debug?.log ` : A question mark matches exactly one character.

etc..


## Diffing

Diffing is a function that takes two input data sets and outputs the changes between them. `git diff `is a multi-use Git command that when executed runs a diff function on Git data sources. These data sources can be commits, branches, files and more. This document will discuss common invocations of `git diff` and diffing work flow patterns. The git diff command is often used along with `git status` and `git log` to analyze the current state of a Git repo.


**Reading diffs: outputs**

The following examples will be executed in a simple repo. The repo is created with the commands below:

  ![2023-02-27](https://user-images.githubusercontent.com/98448110/221485964-41e3f205-a0ed-41f4-9928-29d247246bc0.png)


If we execute git diff at this point, there will be no output. This is expected behavior as there are no changes in the repo to diff. Once the repo is created and we've added the diff_tests.txt file, we can change the contents of the file to start experimenting with diff output.

  ![2023-02-27 (1)](https://user-images.githubusercontent.com/98448110/221486406-eace2870-9651-4049-b786-575e0f51634c.png)


Executing this command will change the content of the diff_tests.txt file. Once modified, we can view a diff and analyze the output. Now executing git diff will produce the following output:

 ![2023-02-27 (1)](https://user-images.githubusercontent.com/98448110/221486659-5845b1c6-f76b-4571-bbf7-36b63279b16a.png)


## Branching

Branching is a feature available in most modern version control systems. Branching in other VCS's can be an expensive operation in both time and disk space. In Git, branches are a part of your everyday development process. Git branches are effectively a pointer to a snapshot of your changes. When you want to add a new feature or fix a bug—no matter how big or how small—you spawn a new branch to encapsulate your changes. This makes it harder for unstable code to get merged into the main code base, and it gives you the chance to clean up your future's history before merging it into the main branch.

 ![image](https://user-images.githubusercontent.com/98448110/221491153-45f81d82-1ff8-4b3a-9588-8ef4d49ccb1f.png)


The diagram above visualizes a repository with two isolated lines of development, one for a little feature, and one for a longer-running feature. By developing them in branches, it’s not only possible to work on both of them in parallel, but it also keeps the main branch free from questionable code.


**Command Options**

`git branch`

List all of the branches in your repository. This is synonymous with git branch --list.

`git branch <branch>`

Create a new branch called ＜branch＞. This does not check out the new branch.

`git branch -d <branch>`

Delete the specified branch. This is a “safe” operation in that Git prevents you from deleting the branch if it has unmerged changes.

`git branch -D <branch>`

Force delete the specified branch, even if it has unmerged changes. This is the command to use if you want to permanently throw away all of the commits associated with a particular line of development.

`git branch -m <branch>`

Rename the current branch to ＜branch＞.

`git branch -a`

Merge the changes from the new branch into the original branch using the git merge command:

`git merge <branch-name>`

When you merge a branch, Git attempts to combine the changes from the specified branch into the current branch. If there are any conflicts, you may need to manually resolve them before committing the merge.


 ![image](https://user-images.githubusercontent.com/98448110/221861995-a1d7bd72-1f5e-43a6-85e5-341bd55deaaa.png)


Git also provides a number of advanced branching features, such as rebasing, cherry-picking, and merging strategies, that allow you to manage complex branching workflows. With Git's powerful branching capabilities, you can easily manage multiple lines of development and collaborate effectively with other developers.


## Git Reset

The `git reset` command is a complex and versatile tool for undoing changes. It has three primary forms of invocation. These forms correspond to command line arguments --soft, --mixed, --hard. The three arguments each correspond to Git's three internal state management mechanism's, The Commit Tree (HEAD), The Staging Index, and The Working Directory.

`git reset --soft <commit>`: This form moves the branch pointer to the specified commit, but leaves the changes in the working directory and staging area unchanged. This is useful if you want to "undo" a commit, but keep the changes in your working directory.

`git reset --mixed <commit>`: This form moves the branch pointer to the specified commit and updates the staging area to match, but leaves the changes in the working directory unchanged. This is useful if you want to "undo" a commit and discard any changes that were staged, but keep the changes in your working directory.

`git reset --hard <commit>`: This form moves the branch pointer to the specified commit and updates both the staging area and the working directory to match, discarding any changes that were made after that point. This is useful if you want to completely remove any changes made after a certain point.

It's important to note that using git reset can permanently delete data, so it should be used with caution. It's recommended that you create a backup or commit a snapshot of your changes before using git reset.



## Git Revert

Git "revert" is a command that allows you to create a new commit that undoes the changes made by a previous commit. The git revert command creates a new commit with the opposite changes of a specified commit, effectively "undoing" the changes made in that commit.

The syntax of the git revert command is as follows:

`git revert <commit>`

where <commit> is the SHA-1 hash of the commit you want to revert.

When you run `git revert`, Git creates a new commit that has the opposite changes of the specified commit, effectively undoing the changes made in that commit. This new commit is added to the branch history, and the branch pointer is moved to the new commit.

Unlike `git reset`, `git revert` does not delete any commit history. Instead, it creates a new commit that undoes the changes made by the specified commit, so you can view the history of both the original commit and the revert commit.

Git revert does not modify the history of the branch. Instead, it creates a new commit that undoes the changes made in the specified commit, so you can view the history of both the original commit and the revert commit.

The git revert command is useful when you want to undo the changes made by a specific commit, while still preserving the commit history. It's recommended that you create a backup or commit a snapshot of your changes before using git revert.


## Cherry Picking

 **Cherry-picking** is a feature that allows you to apply a single commit from one branch to another. This is useful when you want to apply a specific change from one branch to another, without merging the entire branch.

The git cherry-pick command takes a commit hash as an argument and applies the changes made in that commit to the current branch. Here's the basic syntax:

`git cherry-pick <commit-hash>`

When you run this command, Git applies the changes made in the specified commit to the current branch, creating a new commit that incorporates those changes.

In this command, you need to replace <commit-hash> with the hash of the commit that you want to cherry-pick. You can find the commit hash using the git log command.

For example, let's say you have a branch named feature-branch, and you want to cherry-pick a specific commit with hash abc123 from that branch to your current branch. Here's how you would do it:

`git cherry-pick abc123`

When you run this command, Git applies the changes made in the specified commit to your current branch, creating a new commit that incorporates those changes.

Cherry-picking is often used when you need to apply a bug fix or a specific feature to a different branch. For example, suppose you have a feature branch where you've made some changes, and you need to apply a specific commit from that branch to the production branch. You can use cherry-picking to apply the specific commit to the production branch, without merging the entire feature branch.

  
 ![image](https://user-images.githubusercontent.com/98448110/221856361-67b2720e-b111-4926-8554-8bce7a8d77a7.png)



**cherry-picking** can result in conflicts if the changes made in the specified commit conflict with other changes in the repository. In such cases, you may need to manually resolve the conflicts before committing the cherry-pick.

Overall, cherry-picking is a useful feature in Git that allows you to selectively apply changes from one branch to another, without merging the entire branch. It's a powerful tool for managing complex workflows and collaborating effectively with other developers.


## Merge Conflict


A merge conflict in Git occurs when there are conflicting changes made to the same file or the same lines of code in different branches. Git is unable to automatically determine which version of the code to keep, so it prompts the user to manually resolve the conflict.

Merge conflicts can happen in several scenarios, but the most common one is when you attempt to merge two branches that have changes made to the same lines of code. When Git detects that there are conflicting changes, it will pause the merge process and notify you of the conflict. You will need to manually resolve the conflict by editing the code in question and choosing which changes to keep and which to discard.

When a merge conflict occurs, Git will mark the conflicting sections of the code with special markers. For example, if two branches have made different changes to the same line of code, Git will mark the line with "<<<<<<" to indicate the start of the conflicting section, and ">>>>>>" to indicate the end of the section. You will need to manually edit the code between these markers to resolve the conflict.

Once you have resolved the conflict, you need to stage the changes using the `git add `command and then commit the changes using the git commit command. Git will then complete the merge process and create a new merge commit that incorporates the changes from both branches.


 ![image](https://user-images.githubusercontent.com/98448110/221858395-c7880c45-80ec-447a-9b82-e7227c8e15dd.png)


The merge conflicts can be time-consuming to resolve, especially if there are many conflicting changes or multiple developers working on the same codebase. However, they are an essential part of Git's collaborative workflow and help ensure that conflicting changes are resolved in a controlled and transparent manner.


## Stashing in Git


**stashing** refers to the process of temporarily saving changes in your working directory without committing them, so that you can switch to a different branch or work on a different task. This is useful when you need to switch to a different branch or work on a different task without committing your changes yet.

Here are the basic commands for stashing in Git:

**git stash save**: This command saves your changes to a new stash and reverts your working directory to the last commit. You can include a message to describe the changes you're stashing, like this:

`git stash save "my work in progress"`


**git stash list**: This command lists all of your stashes, along with their message and the date they were created.


**git stash apply**: This command applies the most recent stash to your working directory, leaving the stash intact. If you have multiple stashes, you can specify which stash to apply by including its index, like this:

`git stash apply stash@{2}`


**git stash pop**: This command applies the most recent stash to your working directory and removes the stash from the stash list.


git stash drop: This command deletes a stash from the stash list. You can specify which stash to delete by including its index, like this:


`git stash drop stash@{2}`



**git stash branch**: This command creates a new branch and applies the most recent stash to that branch. This is useful when you want to work on your stashed changes in a separate branch, like this:

`git stash branch new-branch`

Stashing is a useful feature in Git that allows you to save changes temporarily and switch between tasks or branches without committing your changes yet. It's a powerful tool for managing complex workflows and collaborating effectively with other developers.


## Remote

 A "remote" refers to a shared repository that is hosted on a different server or location than your local repository. The remote repository contains a copy of the same codebase as your local repository, and allows multiple developers to collaborate on the same project.

Here are some of the key commands and concepts related to remotes in Git:

`git remote`: This command shows a list of all the remotes that are connected to your local repository.

`git remote add`: This command adds a new remote to your local repository. You need to specify the name of the remote and its URL, like this:

`git remote add origin https://github.com/Gourav1103/Messaging-App.git`

This command adds a new remote named "origin" that points to the Git repository located at 
https://github.com/Gourav1103/Messaging-App.git.

`git push`: This command sends your local changes to the remote repository. You need to specify the remote name and the name of the branch you want to push, like this:

`git push origin master`

This command pushes the changes in your local "master" branch to the remote named "origin".

`git pull`: This command retrieves the latest changes from the remote repository and merges them into your local branch. You need to specify the remote name and the name of the branch you want to pull, like this:


`git pull origin master`

This command pulls the changes in the remote "master" branch to your local branch.

`git fetch`: This command retrieves the latest changes from the remote repository, but does not merge them into your local branch. You need to specify the remote name and the name of the branch you want to fetch, like this:


`git fetch origin master`

This command fetches the changes in the remote "master" branch, but does not merge them into your local branch.

`git clone`: This command creates a new copy of the remote repository on your local machine. You need to specify the URL of the remote repository, like this: https://github.com/Gourav1103/Messaging-App.git





## Pull and Push  in Git


In Git, "pull" and "push" are two important commands used to synchronize changes between a local and remote repository. Here is an explanation of each:

"Pull": This command is used to retrieve changes from a remote repository and merge them into a local repository. When you use the "pull" command, Git will fetch the changes made to the remote repository and then merge them into the local repository. If there are any conflicts between the changes made in the remote and local repositories, Git will prompt you to resolve them before completing the merge.
Here is an example of how to use the "pull" command:

`git pull origin main`

This command will pull changes from the "main" branch of the "origin" remote repository and merge them into the current local branch.

"Push": This command is used to upload local changes to a remote repository. When you use the "push" command, Git will send the changes made to the local repository to the remote repository. It's important to note that you can only push changes to a remote repository if you have write access to it.
Here is an example of how to use the "push" command:

`git push origin main`

This command will send the changes made in the local repository to the "main" branch of the "origin" remote repository.

