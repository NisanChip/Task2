# Read Me

## Branches
- dev - integration branch for features
- feature1 - experimental branch with multiple commits
- feature2 - experimental branch with multiple commits
- feature3 - experimental branch with multiple commits
- hotfix - branch with a commit ready for main
- main - stable production branch

## Learning summary
- Merging - merging one branch into the current branch. This allows us to go back to previous branches and see the history of how they were developed.
- rebasing - used to keep branch history linear and readable(easier to read and understand)
- squashing - taking multiple commit messages and squashing them into one.
- cherry-pick - applies a single commit to main without disturbing dev

The git history was very useful for observing and tracking this project. The graph looks clean, linear, and readable.  
- Feature1 - First we merged branches dev into feature 1 and then feature1 into dev.
- Feature2 - Feature2 used rebasing, I had an issue where the conflicts i resolved caused the test in gradle to fail. I had to revert back to the previous file and rebase it again to get it to work correctly. After we completed merging feature 3, we wanted to make sure that feature2 still synced correctly.
- Feature3 - Started with messy commits, i squashed three different commits to 1 commit message. I then rebased featured 3 onto dev, and finally merged back into dev. Squashing helped clean up the messy commits.
These strategies are crucial for understanding proper coding. 
- Merging will allow me to implement code to the main while leaving a copy of the history commits of the branch. In real projects, the code is not always easily readable and may be confusing. Going back to the commit history of a specific branch will show the history of changes and can help with debugging future code.
- rebasing will allow me to rebase a branch to the dev to keep history linear. This is crucial for easily readable code review.
- When commiting many times the commits are "messy". Squashing allows you to pick one commit and squash the remaining ones into one commit message.
- cherry-picking is used for hotfixes being able to fix urgent code without having to disturb dev.

