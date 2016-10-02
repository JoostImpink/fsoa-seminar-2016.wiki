## Clone a Github repository on WRDS

### Clone instructions

We will be cloning the repository on WRDS. Github provides the link (copy the SSH link).

![](https://github.com/JoostImpink/fsoa-seminar-2016/blob/master/wiki_images/github_new_repository6.png)

### Git clone

The git command to clone a repository is `git clone <repository link>`. This creates a directory with the name of the repository, and copies the repository files in that directory (including a hidden directory `.git`)

### Clone on WRDS

Log in to WRDS with MobaXTerm, and type `ssh clone git@github.com:JoostImpink/mynewrepository.git` (using your repository name). This uses SSH, so your WRDS SSH public key needs to be included in your SSH keys on Github.

![](https://github.com/JoostImpink/fsoa-seminar-2016/blob/master/wiki_images/github_new_repository7.png)