### What is Git? [**[1]**](https://en.wikipedia.org/wiki/Git)  
Git is a distributed version-control system for tracking changes in source code during software development. It is designed for coordinating work among programmers, but it can be used to track changes in any set of files. Its goals include speed, data integrity, and support for distributed, non-linear workflows.

### Why Do We Need Version Control System?
[**[2]**](https://www.geeksforgeeks.org/version-control-systems/)Version control systems are a category of software tools that helps record changes to files by keeping a track of modifications done to the code. It helps developers to keep the track of the progress made on the project. For example, one can review the project history to find out:

* Whether anything changed inside the project,
* Who made these changes,
* When these changes are made,
* Why these changes are made.

[**[3]**](https://www.geeksforgeeks.org/version-control-systems/)There are several types of version control systems, some of which are:

* Local Version Control Systems
* Centralized Version Control Systems
* Distributed Version Control Systems

Git is a distributed version control system, and it is one of the most popular version control systems worldwide.

![Distributed Version Control System Diagram](https://media.geeksforgeeks.org/wp-content/uploads/20190624140226/distvcs.png)

### Why Git?
There are a few reasons that Git is one of the most popular version control systems, such as:
* It is lightning fast
* You can work offline on your local machine
* You can undo your mistakes
* Branching is easy and fast
* It has a huge community.
### Terminology [**[4]**](https://help.github.com/en/github/getting-started-with-github/github-glossary)
<a name="blame"></a>**Blame:** Describes the last modification to each line of a file, which generally displays the revision, author and time. Good for tracking down the time of a feature added, or finding a bug.  

<a name="branch"></a>**Branch:** Parallel version of a [repository](#repo). Although it is contained within the [repository](#repo), it doesn't affect the primary or _master_ branch allowing one to work freely without disrupting the live version. When one has made the changes, they can [merge](#merge) the branch back into the _master_ branch.  

<a name="clone"></a>**Clone:** Local copy of a [repository](#repo) that lives on the computer instead of a server. One can edit the files in some editor and use Git to keep track of the changes without being online. However, it is connected to remote version so that changes can be synced between the two versions. One then can [push](#push) the changes when one is online to keep remote and local [repository](#repo) synced. 
 
<a name="commit"></a>**Commit:** Also called _"revision"_, is an individual change to a file. Everytime you _save_ a file, it creates a unique ID that allows you to keep record of what changes were made, when, by who and why. Commits usually contain a commit message which briefly describes what changes were made.

<a name="collab"></a>**Collaborator:** A person with read and write access to a [repository](#repo) who has been invited to contribute by the [repository](#repo) owner.  

<a name="contributor"></a>**Contributor:** Someone who contributes to the project.  

<a name="dashboard"></a>**Dashboard:** Personal dashboard is the main hub of your activity where you can keep track of [issues](#issue) and [pull requests](#pr) you are following or working on, navigate through [repositories](#repo) and team pages, and learn about recent activity in [repositories](#repo) you're watching or participating in.  

<a name="diff"></a>**Diff:** The difference in changes between two [commits](#commit), or saved changes. The diff will visually describe what was added or removed from a file since its last [commit](#commit).  

<a name="fetch"></a>**Fetch:** Fetching refers to getting the latest changes from an online [repository](#repo) without merging them in. After fetching, one can compare them to their local [branches](#branch) (the code residing on the local machine).  

<a name="fork"></a>**Fork:** Personal copy of another user's [repository](#repo) that lives on your account. Allows you to freely make changes to a project without affecting the original. Forks remain attached to the original, allowing you to submit a [pull request](#pr) to the original's author to update with your changes.  

<a name="head"></a>**HEAD:** You can think of the HEAD as the "current [branch](#branch)".
<a name="issue"></a>**Issue:** Issues are suggested improvements, tasks or questions related to the [repository](#repo). Issues can be created by anyone (for public [repositories](#repo)), and are moderated by [repository](#repo) [collaborators](#collab). Issues contain their own discussion forum, and can be labeled and assigned to a user.  

<a name="merge"></a>**Merge:** Merging takes the changes from one [branches](#branch) (in the same [repository](#repo) or from a [fork](#fork)), and applies them into another. This often happens as a [_pull request_](#pr) (which can be thought of as a request to merge, made from GitHub web interface for instance), or via the command line.    

<a name="pull"></a>**Pull:** Refers to when you are [_fetching_](#fetch) in changes and _merging_ them. For instance, if someone has edited the remote file you're both working on, you'll want to _pull_ in those changes to your local copy so that it's up to date.  

<a name="pr"></a>**Pull Request:** Pull requests are proposed changes to a [repository](#repo) submitted by a user and accepted or rejected by a [repository's](#repo) [collaborators](#collab). Like [issues](#issue), pull requests each have their own discussion forum.  

<a name="push"></a>**Push:** Pushing refers to sending you [committed](#commit) changes to a remote [repository](#repo), such as a [repository](#repo) hosted on GitHub.  

<a name="repo"></a>**Repository:** A repository(also called _repo_) is the most basic element of GitHub. They're easiest to imagine as a project's folder. A repo contains all of the project files (including documentation), and stores each file's revision history. Repositories can have multiple [collaborators](#collab) and can be either public or private.  

<a name="stage"></a>**Stage:** Making a change in the project not [committing](#commit) them. 

<a name="status"></a>**Status:** Type of status check on Github.  

<a name="status_check"></a>**Status Checks:** Status checks are external processes, such as continuous integration builds, which run for each [commit](#commit) you make in a [repository](#repo).  

<a name="watch"></a>**Watch:** Lets you _"watch"_ a project, meaning that you will be notified when a change is made on the project.

### Essential Git Commands [**[5]**](https://dev.to/dhruv/essential-git-commands-every-developer-should-know-2fl)
* _**git config --global user.name "<fullname_you_want_to_use>:**_ Sets the user name for you to use Git. It is used in [commits](#commit).  
* _**git config --global user.email"<email_you_want_to_use>:**_ Sets the email for you to use Git. It is used in [commits](#commit).  
* _**git init [name]:**_ Initialize a git [repo](#repo) for a new or existing project. Use it in the root of your project directory.  
* _**git clone [url_of_clone]:**_ Copy a [repository](#repo) from remote source, also sets the remote to original source so that you can [pull](#pull) again.  
* _**git status:**_ Lists out all the files that have been changed in your working directory.
* _**git add [filename]:**_ Adds the file(if given as arg) or all changes to [stage/index](#stage) in your working directory. Also can be used with flags  _**"-all"**, **"-p"** (allows you to [stage](#stage) parts of a changed file, instead of the entire file. Good for a readable history.)_
* _**git commit -m "[commit_message]":**_ [Commits](#commit) your changes and sets it to new [commit](#commit) object for your remote with the message you wrote.  
* _**git push:**_ If you have added and [committed](#commit) your changes, this helps you to [push](#push) to remote.  
* _**git pull:**_ Gets the changes from remote [repo](#repo) and updates the local [repo](#repo).  
* _**git branch**_: List out all the [branches](#branch). Add _**"-a"**_ flag to list all the remote [branches](#branch) as well.  
* _**git checkout [branch_name]**_: Switch to different [branches](#branch). Add _**"-b"**_ flag before the [branch](#branch) name if you want to create and switch to a new [branch](#branch).  
* _**git stash:**_ Save changes that you don't want to [commit](#commit) immediately.  
* _**git merge [branch_you_want_to_merge]:**_ Merge current branch with the [branch](#branch) you want to [merge](#merge) in. _**git rebase [branch]**_ can also be used instead of [merge](#merge) if a more clean history is preferred, if used carefully.  
* _**git reset [mode] [commit]:**_ Reset current HEAD to the specified state.  
>**TODO: learn more about its usage.**  
* _**git remote:**_ To check what remote/source you have. To add a new remote, use _**git remote add [remote_url]**_.  
* _**git diff:**_ Shows the differences between the last [commit](#commit) and the current.

![Summary of Version Control](https://user-images.githubusercontent.com/35741925/52917473-07c55b80-32fd-11e9-933b-dabfac3dff2d.png)

### References
1. https://en.wikipedia.org/wiki/Git
2. https://www.geeksforgeeks.org/version-control-systems/
3. https://www.geeksforgeeks.org/version-control-systems/
4. https://help.github.com/en/github/getting-started-with-github/github-glossary
5. https://dev.to/dhruv/essential-git-commands-every-developer-should-know-2fl

