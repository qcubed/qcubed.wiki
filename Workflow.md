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

1. **[Fork the framework repo](https://help.github.com/articles/fork-a-repo).**
2. **Create your feature** Please make sure your feature is well-documented and follows the [[standards|Standards]].
3. **Place your feature the appropriate branch and [Create a pull request](https://help.github.com/articles/creating-a-pull-request).** If you're introducing a new feature that doesn't have an existing upstream feature branch, place your feature in `community`. This branch is where all contributions made from non-core contributors go to be processed for inclusion into a release. You can do the actual development in any branch you want, but when you make your pull request, your commit needs to be from your `community` branch to the upstream (qcubed) `community` branch. If the feature you're contributing to has its own feature branch already, you can make your pull request to that branch.

More to come