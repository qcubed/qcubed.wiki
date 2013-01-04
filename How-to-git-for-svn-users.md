This HOWTO page is for old-school subversion guys (like me) who trying to contribute for qcubed on github with git. It is intended to provide some common knowledge of how to use git in the qcubed workflow context - [Workflow]. We assume that you alreade have github registration and qcubed framework clone in it.

1. Create a local branch for every qcubed remote branch you are interested in:

    git checkout master

    git checkout -b feature-XXX

    git pull git@github.com:qcubed/framework.git feature-XXX


    git checkout master

    git checkout -b feature-YYY

    git pull git@github.com:qcubed/framework.git feature-YYY

2. Do not forget to go to your master before you make your own feature- branch and to the bagfix for you own bug- branch:

    git checkout master

    git checkout -b feature-MyFeature

    git checkout bugfix

    git checkout -b bug-MyBugFix

3. If you have merged some code to your master branch you can revert it with:

    git reset --hard origin/master


4. If you have merged some code to your master branch and accidentially pushed it, you can revert it with:

    git push -f origin a5c1da92097ff067849221b5556ac90d2cf4d798:master

    git reset --hard origin/master

Where a5c1da92097ff067849221b5556ac90d2cf4d798 is an example of a commit where you want return to.

