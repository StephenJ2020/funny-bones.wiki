Firstly to create a NEW Branch you must be on the main/master branch of the Repo.  

1.  git status   (To check that your current branch is upto date and has no changes to be committed)  
2.  git branch - a   (To see all of the branches within the Repo and to check which branch you are currently working on)  
3.  git branch feature-name   (Replace 'feature-name' with the actual name that you want to give your new branch e.g. pumpkin-page-layout)   
4.  git branch - a   (Replay to check new branch has been created - This step is optional)  
5.  git checkout feature-name   (To move onto the new branch that you just created or 'git checkout main' to move back to main branch)  
  
* Please note steps 3 & 5 can be combined into one single entry as follows:  git branch -b feature-name  (It just skips step 4)  
  
* Now you can work on your branch independent of the main branch.  
* Commit as normal although when you do 'git push' for the first time you will get an error message telling you to make the following entry: git push -u origin feature-name or git push --set-upstream-to origin feature-name  
  
* If you need to delete a branch the entry is: git branch -D feature-name  (Just be very sure you don't need it and that you delete the correct branch)  
  
 ## Merging branches:  
   
* You can merge a branch back onto the main branch from within Gitpod using: git merge feature-name  (Making sure that you have first checked out onto main branch using 'git checkout main'  
  
* HOWEVER, it's best practice to make a PULL REQUEST in Github that the team can review and approve and then from Github we create a MERGE REQUEST