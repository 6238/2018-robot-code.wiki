# Coding a FRC robot

Welcome! This page is intended to provide a framework for how you should think about the code in this repo. The guidelines listed below talk about the process for how code should be submitted, how it will be deployed, and to what standard the code should be maintained. I will also list out the learning goals for this project.

## How should code be submitted?

In this repo, we are going to follow the Pull Request workflow for working with code. For more information about this workflow take a look at [Github PR Workflow](https://gist.github.com/Chaser324/ce0505fbed06b947d962#doing-your-work). At a high level, a pull request workflow works as follows:

**Prerequisite**:
0. Download the code via a `git clone` to your local machine.
---------------
**Normal Flow**
1. `git checkout master && git pull origin master` to refresh your local master state.
2. Master is protected, and no changes can be pushed to the master branch without approval.
3. Create a branch off of master with `git checkout -b BRANCH_NAME_HERE`
4. Check that you are on your new branch by typing `git status`
5. If you are on your new branch, edit the code to make the changes you'd like.
6. After making the changes, type `git status` to ensure that the changes show up in the git log.
7. The commit those changes to your branch with `git commit -a -m "SOME MESSAGE THAT TELLS ME WHAT THIS IS"`
8. After committing the changes, push the changes from your local branch up to the github repo using `git push origin BRANCH_NAME`
9. When you get the confirmation about the push, go ahead and go to the repo ([Github Repo 2018](https://github.com/6238/2018-robot-code)) and create a Pull Request. Make sure to select Master as the destination branch and your branch as the source. Remember: Source -> Master.
10. Ask your friends in programming to review your code. When 2 people approve your code, congrats! Its ready to merge into master.
11. Press the merge button and see your dreams come true!

We'll talk about the "deployment" process later in this document!