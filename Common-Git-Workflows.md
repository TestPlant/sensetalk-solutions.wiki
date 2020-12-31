### Contribute Solution to Project
If you'd like to contribute to the project, ensure that you've already cloned the repo to your machine, then follow the steps below.

```
git checkout master                            // 1. If necessary, checkout the `master` branch.
git pull                                       // 2. Pull from remote, ensuring you have any and all of the latest changes.
git checkout -b "my_name-3"                    // 3. Create and checkout a new branch with a title corresponding to the target challenge.
...                                            // 4. Open the suite and begin your work.
git add --all                                  // 5. Stage all necessary changes.
git commit -m "brief commit messsage"          // 6. Add brief commit message.
git push --set-upstream origin "my_name-3"     // 7. Push local branch and associated changes to upstream remote branch with matching name.
```

---

### Solving a Merge Conflict Between Your Branch and Target Branch
This can occur when you submit a pull request and someone else's branch with competing changes has been merged before yours.

```
git checkout my_name-3                         // If necessary, checkout the source branch for your proposed changes.
git pull origin master                         // Fetch and merge changes from the master branch in the remote repo.
...                                            // This will identify the files with conflicts. Open and resolve conflicts manually.
git add --all                                  // Stage your changes.
git commit                                     // Commit longform changes. This will open VIM in your terminal by default.
git push                                       // Push new commit(s) to your remote upstream.
```