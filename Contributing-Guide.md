## Coding Style

All Python code should be written to adhere to the PEP8 guidelines, with a line length of 99 characters. 

**The use of a linter is required before sending pull requests!**

## Pull Request Etiquette 
The creator of a PR should be in charge of merging it, such that their branch/changes are not deleted by another dev.

## Git Workflow with Branches
The best explanation of how branches should be used in the project is to follow the [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow). Essentially each feature should be a branch. If it's a large feature, then break it down into smaller sub-branches. The sub-branches are merged into the feature branch as needed, with the feature branch eventually being ready to merge directly to master.

This way, a development branch is not required.

### GitHub Keys & 2FA
All users should have 2FA working.

Follow this installation guide for Git, and then follow this Git tutorial if you are new to Git.

## Using Git Branches Effectively
How to switch branches in order to work on separate features properly:

`git fetch origin`

`git checkout -b <local branch> <remote>/<remote branch>`

`git add yourchangedfile.file`

`git commit -m 'Brief explanation of changes you made'`

`git push origin <remote branch>` 

**Make sure you have chosen the right branch! Never commit directly to master**