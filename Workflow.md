Having a structured process for code integration and release is crucial to the integrity of this project. We will be outlining the workflow for bug requests and feature releases here. **This is currently a work in progress and has not been adopted yet.**

## Permanent / Semi-permanent Branches
There are 3 permanent branches and they are `master`, `bugfix` and `community`. `master` will always be the current release and `bugfix` will always be stable (tested) bugfixes. `community` is a pool of contributions from the community that have not yet been incorporated into a feature branch. There will also from time to time be a release branch that we will use to create the next release.

## Temporary branches
A number of temporary branches will be used. Each feature/bug should be contained on its own branch. Every feature branch should be cut directly off of master.

## General Workflow
This workflow's main purpose is to _keep it simple_.

### Features
Features should begin as a conversation. An `enhancement` issue is opened against the next available release milestone, and requirements can be hashed out there. A branch will be cut off of master by the developer assigned to the feature named `feature-{feature name or issue number}`. If the feature is being worked on by more than one developer, the branch can be pushed to github. Feature branch developers need to keep a close eye on the `bugfix` branch and merge it into your feature branch whenever it is updated with a new tag. This ensures that all stable bugfixes will be included into any future releases by simply merging in one stable feature to a release branch.  Once the feature is ready to be tested, we tag the feature as `test-{feature-name or issue number}`. The branch is then pushed to github with the new tag. The developer then creates an issue against the milestone stating that it's ready to be tested.

Once the feature has passed testing, the branch gets tagged with `stable-{feature name or issue number}`. When enough features are stable, a release branch is cut off of `master`. The stable features and `bugfix` (to keep the most stable baseline for the release possible) are merged into this release branch and tested together. Once they pass testing, the branch is tagged `rc-{release number}`. It is then merged back into master and thus made available for stable download.

#### Naming Conventions
* **Branch**
 * `feature-{feature-name}` [to be deleted after stable release]
* **Tag**
 * `test-{feature-name}` [ready for testing] [lightweight-tag]
 * `stable-{feature-name}` [ready to be merged into a release branch] [lightweight-tag]

### Bugs
Bug fixes will be slightly different from releases. A bugfix branch will be created from an issue. A branch will be cut off of `master` by the developer and it will be named `bug-{issue number}`. Once the branch is unit tested and ready for testing by others, it is tagged as `test-{issue number}`. The branch is then pushed to github with the new tag. The developer then updates the issue stating that it's ready to be tested.

Once the fix has passed testing, the branch gets tagged with `stable-{issue number}`. It is then merged into the permanent `bugfix` branch. This is good because users can pull bugfixes as they become stable and merge the `bugfix` branch into their existing instance of qcubed. This also makes it easy for the core contributors because they can easily merge bugfixes into their feature branches and it's easy to merge bugfixes into a release.

#### Naming Conventions
* **Branch**
 * `bugfix` [permnaent]
 * `bug-{issue-number}` [to be deleted after stable release]
* **Tags**
 * `test-{issue-number}` [ready for testing] [lightweight-tag]
 * `stable-{issue-number}` [ready for integration into permanent bugfix branch] [lightweight-tag]

### Releases
When enough features are ready for release, a release branch is created. This should always be tied to a milestone and any features going into that release should be listed as an 'enhancement' issue under that milestone. Any bugfixes intended to go into this release can be listed in the milestone as well. Once all the features are pulled in, tested and tagged, the release branch is then merged into master.

#### Naming Conventions
* **Branch**
 * `rc-{release-number}` [to be archived after 'bake-in' period of merge into master]
* **Tags**
 * `stable-{release-number}` [Last thing that happens before merge into master] [full-tag]

## Community contributions
We encourage everyone that wants to contribute to do so. Anyone can fork the framework and submit pull requests to the `community` branch. These requests will be reviewed by core contributors and (if up to [[standards|Standards]]) applied as features or bugfixes accordingly. If you would like to contribute to QCubed, the following steps will help ensure that your contribution is included in the next release:

1. **[Fork the framework repo](https://help.github.com/articles/fork-a-repo).** Clone your fork to your local machine with the command
`git clone git@github.com:myUserName/framework.git`. **Note that a clone only pulls the master branch initially.** This clone
automatically sets up a "remote" for your github fork called "origin" (hence the git push **origin** branchname command).

2. **Set up your "upstream" remote**. Since we're on distributed version control, we can have multiple remote repositories
at once. This is key to using github (and git in general). You can name this remote anything you want, but convention dictates
naming this "upstream". Do this with the following command: `git remote add upstream https://github.com/qcubed/framework.git`.
 * Notice that to clone your fork you used git@github.com:qcubed..., but to set your upstream you used https://github.com/qcubed...
 This is because the "upstream" is read-only. Even if you have write access to qcubed/framework, I highly recommend using the https:// protocol
 to avoid accidentally pushing to the upstream framework.

3. **Grab all of the branches you need from upstream and update your fork**. There are 3 permanent branches (`master` which
you already have,`bugfix` and `community`). I say to grab them from upstream instead of your fork because you can easily update
your fork if you grab them from the upstream first. If you literally just finished forking, this is probably not an issue, but
practice makes perfect. Steps for this are:
 * Make sure you're on `master` (you can find out what branch you're on at any time by typing `git branch` into the terminal.) and create the branch locally: `git checkout -b branchname`. If it says you already have that branch, don't panic, just take off
 the -b and try again (-b means "create this as a fresh branch off of the branch that I'm currently on).
 * Pull the branch from the "upstream" repo: `git pull upstream branchname`. This will bring your local branch totally up-to-date with
 the upstream repo.
 * If you received any updates, push them to your fork: `git push origin branchname`.
 * Switch back to `master` branch locally and repeat for the any other branches you want to pull locally.

4. **Check for an existing feature branch to work on and pull it locally.** If you would like to do this in the terminal as well, you can with:
`git branch -a`. Doing this will list all branches locally as well as all remote branches in the format `remoteName/branchName`. 
If the branch already exists, follow the instructions in the previous step and replace "branchname" with the name of the feature
branch. If the feature you're working on doesn't already exist as a branch, put it in the `community` branch.

5. **Write some code** Please make sure your code is documented and follows the [[standards|Standards]]. When you are finished writing:
 * Make your local commit as usual.
 * You need to make sure you're still in sync with the `upstream` repo before submitting a pull request. Do this with: `git pull upstream branchname` where
`branchname` is the name of the branch you're on.
 * Push your code to your `origin` repository: `git push origin branchname` where `branchname` is the name of the branch you're on.

6. **[Create a pull request](https://help.github.com/articles/creating-a-pull-request).** Make sure you make your pull request to the proper branch. If you're
contributing to the `community` branch, make sure your pull request is going to the `community` branch on qcubed/framework. Same idea for feature branches or bugfixes.
Pull requests made to the wrong branch may still be merged in, but repeated pull requests to the wrong branch from the same user will be rejected with a 
request to resubmit to the correct branch.

More to come