This Wiki page is a place to discuss major rework of QCubed. Feel free to add and edit, and then post an issue so people can see what you are proposing. Before we launch into any major rework, we should make the case for each step. What is the benefit, and what is the amount of work? 

### Directory Reorg

#### Description
Reorganize the directory structure so that all generated code and user editable code will by default go outside of the qcodo directory. This would require an installer to create a "project" directory as a sibling of the qcodo directory. The installer would then create directories inside of the project directory, and move the /configuration directory to it. The installer could potentially also create a composer.json file to point to qcodo.

#### Benefits
* Core qcodo updates and additions are much easier for developers to do. Updating to a new version of qcodo is a simple git update. 
* New users understand better where code is supposed to be edited.
* Is a next step in making QCubed compatible with Composer

#### Costs
* Reorganize github repository directory structure a bit. Things inside _core directories would remain pretty much unchanged.
* Installer changes
* Changes to qcubed.inc.php files and default configuriation.inc.php
* Current developers would need to move some directories and update configuration.inc.php

### Support Composer

#### Description
Composer is one standard way of declaring dependencies between various third-party projects.

#### Benefits
* When dependencies change, updates are automated. This would be ideal for dealing with plugins. Not so ideal for dealing with javascript dependencies that also require PHP changes for compatibility. For example, if we had a dependency for JQuery UI, then the update from jquery ui 1.8 to 1.9 would have broken lots of code. Need to be careful about this. bower for the javascript dependencies may be an option.
* autoloader makes handling include files easier

#### Costs
* Requires a directory reorg
* Composer requires PHP 5.3.2+ and its own install. Both can be barriers to new users getting started with QCubed.
* Need a strategy for plugin install, maintenance and migration

There is a whole separate wiki page for [Moving To Composer](Moving To Composer)

### Break Core into Multiple Independent Modules

#### Description
See ...

#### Benefits

#### Costs
* Reorganize directory structures inside _core directories.

### Use php-fig recommendations, including namespacing QCubed

#### Description
php-fig makes recommendations on how third-party code should be organized, including being located in a /vendor directory and using namespacing.

#### Benefits
* Prevent name collisions when mixing code with other third-party tools
* Could provide better Autoloading

#### Costs
* Potentially very destabilizing, as almost all core files would need to change. 
* Would require php 5.3+
* Some amount of directory reorg and configuration.inc.php changes
* Since QCubed started before php namespaces, it used a "Q" as a sort of poor-man's namespace. Would we get rid of the "Q" in front of core class names? That would require major rework of all current QCubed projects.

