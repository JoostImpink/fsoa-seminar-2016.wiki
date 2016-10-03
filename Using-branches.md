##Using branches (git branch, merge)

Git allows you to have multiple branches of the code. That means, some collaborators may write new code that doesn't interfere with the main branch until it is ready. For research, having a branch may be useful to experiment, or to have certain sensitivity tests.

If your branch has multiple branches, you can switch back and forth, and update (merge) branches into each other so that progress in one branch is copied into another branch. 

### Example

In your main tests you use return on assets (ROA) as your main variable. As a sensitivity test, you want to use return on equity instead. To avoid complex code, you don't want to adapt your main code with these variables and additional tests. Also, you want to be able to run the sensitivity tests at multiple times in the future. 

Create a new branch: `git checkout -b branchname`

Edit the sas file, and replace assets (at) with equity (ceq). Then add (`git add <filename>`) and commit (`git commit`) changes.

On the first push the branch needs to be created: `git push -u origin branchname`. Subsequent pushes are git push.

See how the file content changes when you switch branches: `git checkout master` and `cat mytest.sas` versus `git checkout branchname` and `cat mytest.sas`.

### Merging a branch into master

If you use the branch to write and test new code, you can update the master branch by merging in the branch (make sure it is committed):

To merge commits on branch branchname onto the master branch, switch to the master branch and make sure it is up to date:

`git checkout origin master`

`git pull`

Then merge the branchname onto master: `git merge branchname`

### Updating a branch with master

If your branch has sensitivity tests that should not be merged onto master, the reverse may be needed: your master code branch has advanced and this needs to be reflected in your sensitivity tests: `git checkout branchname`, followed by `git merge master`

### Deleting a branch

To delete branchname locally: `git branch -d branchname`

To delete branchname from remote: `git push origin --delete branchname`

