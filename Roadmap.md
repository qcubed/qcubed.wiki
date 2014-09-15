# The QCubed Project Roadmap

## Preamble
The mission of QCubed is to be a rapid web application development framework targeted to web development **beginners**. 
The technologies a user must to know in order to develop with QCubed are very limited:
* Basic SQL
* PHP
* Basic HTML

This beginner-friendliness of QCubed is its main power and must be maintained carefully. All additions to, and modifications of, the QCubed core must be weighted with this friendliness in mind.

## Goals
The main goals of current QCubed development:

1. Maintain the state of the art in technologies used by QCubed.
 * Fix bugs.
 * Update versions of external libraries used.
 * Update QCubed look-and-feel to meet modern user expectations.
 * Add new popular features that most users expect from any modern PHP framework.
2. Attract more developers to QCubed development.
 1. Improve documentation (API-doc, examples, wiki and tutorials).
 2. Localize documentation to popular languages [the UN languages reference can be a good starting point](http://www.un.org/en/aboutun/languages.shtml)
 3. Add more plugins for popular functionality like menu, social buttons, etc.
 4. Provide a way to use QCubed as a tool to develop plugins/extensions to some top PHP-based CMS systems, like Wordpress, Drupal (see the https://github.com/qcubed/qdrupal), Joomla, phpBB, etc.
3. Enhance the development infrastructure.
 1. Improve all levels of testing to ensure stability.
 2. Split the framework into parts like QORM, QFramework, QControls/QForms, etc.
 3. [Use Composer](Moving to Composer) to replace plugins infrastructure, for external dependencies and to distribute QCubed itself (it requires the ability to use QCubed from a separate directory).
 4. Support for **bundles** of functionality to be included in a project.
 5. Improve communication between developers.