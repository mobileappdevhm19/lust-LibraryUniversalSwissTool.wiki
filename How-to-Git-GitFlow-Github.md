# Git
Git is a powerful version system. It handles the versions like timelines with different parallel timelines.

## Terms
Git uses the following terms:

* **clone**: The process to copy a remote repository to your local machine. Command: `git clone <ssh or https link>` 

* **Commit**: That's a step in your current timeline. Command: `git commit`

* **Branch**: That is the representation of a timeline. Commands: Create and switch to branch: `git checkout -b 
<Branch name>` switch to an existing branch: `git checkout <Branch name>`

* **pull**: The operation to pull the new changes from the remote repository (only the current branch). `git pull`

* **push**: The operation to push your local changes to the remote repository (only the current branch). `git push`

* **Staging Area**: The area which get handled by a commit.
## Hints
`git status` gives you the current status like: Branch, staging area

`git log`: gives you the history of your timeline.

## Git Flow
git flow is an addon to git and describes a dedicated handling of branches. The full description can be found [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).
The install instruction can be found [here](https://github.com/petervanderdoes/gitflow-avh/wiki/Installation).

The main thing in git flow is that the master branch contains only the releases.

The living branch between the releases is called "develop".

And for the features, we have the feature Branches.

There are also some hot fix Branches. Just for the case that you need to do a hot fix.

Git flow provides some additional commands to git.

The most used are these:

Init your local repository as a git flow repo:

`git flow init`

Create a new feature branch:

`git flow feature start feature_branch`

Create a new hot fix branch:

`git flow hotfix start hotfix_branch`

# Github
Github is a online service to host your remote repositories. It also provide functions to collaborate. 
One main function for collaboration is the "Pull request". That is a request to pull your changes from your Branch to another branch. In our case it could be a request to pull the changes from your feature branch to the develop branch.

In a pull request (PR) one can add some comments to the changes and block the Pullrequest in case it is not ready to merge.

# Workflow in our project

## One time action

Activate Git flow in your local repository.

`git flow init`

The config should look like that after the init.
```
⇒ git flow config
Branch name for production releases: master 
Branch name for "next release" development: develop 
Feature branch prefix: feature/ 
Bugfix branch prefix: bugfix/ 
Release branch prefix: release/ 
Hotfix branch prefix: hotfix/ 
Support branch prefix: support/ 
Version tag prefix: v
```
## Regular actions
### New feature
When you want to create a new feature or working on an issue that needs something uploaded in the repository. Use that workflow.

1. Move your item in the github project to `In progress`
2. Create a new feature branch: `git flow feature start <feature Name>` 
3. Add your changes to the staging area: `git add <files/folders you changed>`
4. Commit your changes: `git commit`
5. Enter a meaningful message. Add a `fix #<Number of the related issue>` to your commit message.
6. Push your changes to the repository on a daily basis. `git push`
7. Even if your feature is not complete, create a `Draft Pull request` on GitHub, so that the other teammates can see your changes and leave comments.
8. When your PR is complete, change the PR to a regular PR. 
9. Move your item to `review in progress` and wait until you get some feedback.

### Code Review in GitHub
When you are assigned to a PR as a reviewer, please do so.
In a review, you have different options.

* Leave your general or line dependent comments.
* Request changes - that blocks the PR from merging.
* Approve the PR. - Now you can merge the changes to the develop branch. Do it! We want the changes as soon as possible. Thank you!
If you think that code should be changed, block the PR. 

 