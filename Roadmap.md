# The qcubed project roadmap

## The preamble
The mission of qcubed is to be the best web development framework targeted for web development **beginners**. 
The technologies list a user must to know in order to develop with qcubed is very limited:
* basic sql
* php
* basic html

This beginner-friendliness of qcubed is it's main power and must be maintained carefully. All additions and modifications of the qcubed core must be weighted with this friendliness in mind.

## The goals
The main goals of current qcubed development:

1. Maintain the state of the art in technologies used by qcubed
 * fix bugs,
 * update versions of external libraries used,
 * update qcubed look and feel to meet modern user expectations,
 * add new popular features that most users expect from any modern php framework.
2. Attract more developers to qcubed development
 1. Improve documentation (API-doc, examples and tutorials)
 2. Localize documentation to popular languages [the UN languages reference can be a good starting point](http://www.un.org/en/aboutun/languages.shtml)
 3. Add more plugins for popular functionality like menu, social buttons, e.t.c.
 4. Provide a way to use qcubed as a tool to develop plugins/extensions to some top php-based CMS systems, like Wordpress, Drupal, Joomla, phpBB, e.t.c.
3. Enhance the development infrastructure
 1. make use of auto-testing with some kind of a head-less browser technology
 2. split the framework to some self-valuable parts like QORM, QFramework, QControls/QForms, e.t.c
 3. use the composer to replace plugins infrastructure, for external dependencies and to distribute the qcubed itself (it requires the ability to use qcubed from a separate directory)
 4. support for **bundles** of functionality to be included in a project
 5. choose new forum technology