### Adding Changes to Online Repository
* Make Branch
   * git checkout -b _branchName_
      * makes a branch (a copy of the online repository), moves all uncommitted code to it, and switches what branch you are working on
* Commit Changes
   * make sure you are on your branch, not master, by running "git status"
   * git add -A
      * adds all changes into the staging area (area before committing)
   * git commit -m "_message_"
      * commits the code locally, with a message indicating what this code change does
   * git pull origin master
      * takes all the newest code changes from master and tries to merge with your branch
      * If there are merge, conflicts, then merge errors will pop up, and you will need to [merge](https://www.youtube.com/watch?v=0fKg7e37bQE) them
   * git push origin _branchName_
      * pushes your branch to remote 
      * do not run "git push"; without the branch name, you might accidentally push to master