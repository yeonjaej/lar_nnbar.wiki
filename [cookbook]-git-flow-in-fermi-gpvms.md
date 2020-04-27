https://cdcvs.fnal.gov/redmine/projects/uboonecode/wiki/Uboone_guide

git flow feature start $USER_testFeature

-bash-4.2$ git checkout remotes/origin/feature/yjwa_nnbar
Note: checking out 'remotes/origin/feature/yjwa_nnbar'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the checkout command again. Example:

  git checkout -b <new-branch-name>

HEAD is now at 04170458 working bdt module
-bash-4.2$ git flow feature start yjwa_larcv_bdt
Previous HEAD position was 04170458 working bdt module
Switched to a new branch 'feature/yjwa_larcv_bdt'

Summary of actions:
- A new branch 'feature/yjwa_larcv_bdt' was created, based on 'develop'
- You are now on branch 'feature/yjwa_larcv_bdt'

Now, start committing on your feature. When done, use:

     git flow feature finish yjwa_larcv_bdt

-bash-4.2$ git commit -m "initial commit"
On branch feature/yjwa_larcv_bdt
nothing to commit, working tree clean
-bash-4.2$ git push
fatal: The current branch feature/yjwa_larcv_bdt has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feature/yjwa_larcv_bdt

-bash-4.2$ 
