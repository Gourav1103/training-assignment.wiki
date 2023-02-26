# Git



## What is Git?
Git is an open-source distributed version control system. It is designed to handle minor to major projects with high speed and efficiency. It is developed to co-ordinate the work among the developers. The version control allows us to track and work together with our team members at the same workspace.

## Features of Git
![image](https://user-images.githubusercontent.com/98448110/221163171-3e4bf001-26cd-4d92-bded-dba1d7455fc3.png)

* ### Open Source
  Git is an open-source tool. It is released under the GPL (General Public License) license.

* ### Scalable
  Git is scalable, which means when the number of users increases, the Git can easily handle such situations.

* ### Distributed
  One of Git's great features is that it is distributed. Distributed means that instead of switching the project to another 
  machine, we can create a "clone" of the entire repository. Also, instead of just having one central repository that you send 
  changes to, every user has their own repository that contains the entire commit history of the project.
  
![image](https://user-images.githubusercontent.com/98448110/221165294-a9d1c96d-2c4f-45ff-bf09-f69e0db87b2c.png)

* ### Security
  Git is secure. It uses the SHA1 (Secure Hash Function) to name and identify objects within its repository. Files and commits 
  are checked and retrieved by its checksum at the time of checkout. It stores its history in such a way that the ID of 
  particular commits depends upon the complete development history leading up to that commit. Once it is published, one cannot 
  make changes to its old version.

* ### Speed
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
 

### Writing a value
 
`git config --global user.email "your_email@example.com"`

This example writes the value your_email@example.com to the configuration name user.email. It uses the **--global** flag so this value is set for the current operating system user.

## Git Repository

Repositories in Git contain a collection of files of various different versions of a Project. These files are imported from the repository into the local server of the user for further updations and modifications in the content of the file. A VCS or the version control systems is used to create these versions and store them in a specific place termed a repository. The process of copying the content from an existing Git Repository with the help of various Git Tools is termed cloning.

Once the cloning process is done, the user gets the complete repository on his local machine. Git by default assumes the work to be done on the repository is as a user, once the cloning is done. Users can also create a new repository or delete an existing repository. To delete a repository, the simpler way is to just delete the folder containing the repository. Repositories can be divided into two types based on the usage on a server. These are:

**Bare Repositories:** These repositories are used to share the changes that are done by different developers. A user is not allowed to modify this repository or create a new version for this repository based on the modifications done.

**Non-bare Repositories:** Non-bare repositories are user-friendly and hence allow the user to create new modifications of files and also create new versions for the repositories. The cloning process by default creates a non-bare repository if any parameter is not specified during the clone operation.