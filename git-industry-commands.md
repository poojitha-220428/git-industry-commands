command name:git config --global user.name
Syntax:
git config --global user.name "Your Name"
Purpose:
Used to set the username for Git commits.
Example:
git config --global user.name "Poojitha-220428"
2.
command name:git config --global user.eamil
Syntax:
git config --global user.name "Your email"
Purpose:
Used to set the user email for Git commits.
Example:
git config --global user.name "n220428@rguktn.ac.in"
Screenshot:
(Add screenshot here)
![alt text](image.png)

3.Command Name: git config --list
Syntax:
git config --list
Purpose:
Shows all Git configuration settings currently applied in your system.
Example:
git config --list
Screenshot:![alt text](image-1.png)
4.
Command Name: git config --unset
Syntax:
git config --unset <key>
Purpose:
Used to remove (delete) a specific configuration value from Git settings.
Example:
git config --unset user.name
screenshot:![alt text](image-2.png)
5.
Command Name: git init
Syntax:
git init
Purpose:
Used to create a new Git repository in the current folder.
Example:git init
screenshot:![alt text](image-3.png)
6.
Command Name: git clone
Syntax:
git clone <repository-link>
Purpose:
Used to copy (download) an existing Git repository from a remote server.
Example:
git clone https://github.com/poojitha-220428/git-industry-commands.git
screenshot:![alt text](image-4.png)
7.
Command Name: git clone --branch
Syntax:
git clone --branch <branch-name> <repository-url>
Purpose:
Used to clone (download) a specific branch of a Git repository instead of cloning the default branch.
Example:git clone --branch https://github.com/poojitha-220428/git-industry-commands.git
screenshot:![alt text](image-6.png)
8.
Command Name: git clone --depth
Syntax:
git clone --depth <number> <repository-url>
Purpose:
Used to clone only a limited number of recent commits from a repository. This is called a shallow clone and it makes the download faster and smaller.
Example:git clone --depth 1 https://github.com/poojitha-220428/web.git
screenshot:![alt text](image-8.png)
9.
Command Name: git status
Syntax:
git status
Purpose:
Used to check the current status of the Git repository.
It shows:
Modified files
Staged files
Untracked files
Current branch
Example:
git status
screenshot:![alt text](image-10.png)
10.
Command Name: git log
Syntax:
git log
Purpose:
Used to view the complete commit history of a repository.
Example:
git log
screenshot:![alt text](image-11.png)
11.
Command Name: git log --oneline
Syntax:
git log --oneline
Purpose:
Shows the commit history in a short single-line format.
Example:git log --oneline
screenshot:![alt text](image-12.png)
12.
Command Name: git log --graph
Syntax: git log --graph
Purpose: Displays the commit history in a graphical tree structure.
Example:git log --graph
screenshot:![alt text](image-13.png)
13.
Command Name: git show
Syntax:
git show 
Purpose:
Used to display detailed information about a specific commit, including changes.
Example:
git show 
screenshot:![alt text](image-14.png)
14.
Command Name: git diff --staged
Syntax:
git diff --staged
Purpose:
Shows the difference between staged changes and the last commit.
Example:
git diff --staged
screenshot:![alt text](image-15.png)
15.
Command Name: git blame
Syntax:
git blame <file-name>
Purpose:
Shows who last modified each line of a file and in which commit.
Example:
git blame index.html
screenshot:![alt text](image-16.png)
16.
Command Name: git reflog
Syntax:
git reflog
Purpose:
Shows the history of all HEAD changes, including commits, resets, and checkouts.
Example:
git reflog
screenshot:![alt text](image-17.png)
17.
Command Name: git shortlog
Syntax:
git shortlog
Purpose:
Displays a summary of commits grouped by author.
Example:
git shortlog
screenshot:![alt text](image-18.png)
18.
Command Name: git add
Syntax:
git add <file-name>
Purpose:
Adds a specific file to the staging area so it will be included in the next commit.
Example:
git add index.html
screenshot:![alt text](image-20.png)
19.
Command Name: git add .
Syntax:
git add .
Purpose:
Adds all modified and new files in the current directory to the staging area.
Example:
git add .
screenshot:![alt text](image-19.png)