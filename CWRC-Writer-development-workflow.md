If a change is so minor that it really doesn’t need it’s own branch, just make the change to master.  That decision could be at the discretion of the developer.


1.  For each Github issue, create a branch from master (in whatever repo is appropriate), and push the branch up to github.  Could even name the branch with the issue#
2.  optionally, create a pull request from the branch now, or anytime later, or not at all.  The PR is only to discuss or ask questions about the code (using @mention).  The PR won't be used to merge commits.
3.  Work in the branch, making commits to the branch while working, and pushing the commits to github.  Anyone can make commits to the branch.
4.  Once the code looks good, merge in any changes from master (that someone might have made since you branched):
        - git checkout master; git pull origin master; git checkout 'branchname'; git merge master
        - you can actually merge in changes to master anytime you like while you are working
5.  Test locally until good
6.  Push the branch up to github
7.  Here is where we need to deviate from the normal Github Flow.  With Github Flow, you’d now just deploy the branch to the dev server.  But the branches on which we’ll work are just node modules, not the fully built gitwriter.  So we have to first package the modules in with all other needed modules and only then deploy.  I propose we create another repository that mirrors CWRC-GitWriter, and call it CWRC-GitWriter-Dev.  CWRC-GitWriter would hold the code and configuration for the prod server.  CWRC-GitWriter-Dev would hold the code and configuration for the dev server.
Ok, so to get the CWRC-GitWriter-Dev to use our new code, we modify the dependencies section of the package.json in CWRC-GitWriter-Dev to point the given dependency (the module on which we are working) at our feature branch in the Github repo.  Commit and push this modified package.json back to CWRC-GitWriter-Dev, build CWRC-GitWriter-Dev, and deploy it to the dev server.
8. Move the issue into the ZenHub QA pipeline.
9. If the tests fail, move the issue back into InProgress or OnDeck, or whatever is appropriate.
10. Once the new code has been tested and approved, move issue into the ZenHub DeployToProd pipeline.
11. Squash merge the branch into master:
        - first refresh master from github: git checkout master; git pull origin master
        - merge anything new from master into branch: git checkout 'branchname'; git merge master
        - squash merge the branch into master: git checkout master; git merge --squash ‘branchname’
11. Now commit the branch with git-cz (npm run cm) to create the right commit message that will ultimately trigger a new NPM release (after running the travis build and associated tests).   This commit will also close the github issue.  Push the comit up to Github
12. Move the issue into the ZenHub Done pipeline.
13.  Once the new NPM package is created,  update package.json in the CWRC-GitWriter to use the new NPM package, build and deploy the CWRC-GitWriter to the prod server.
14.  Similarly, update the package.json of the  CWRC-GitWriter-Dev to use the new NPM package (rather than the branch we pointed it at earlier), build it, and deploy it to the dev server.
