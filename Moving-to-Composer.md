[http://getcomposer.org/](Composer) is a dependency management system for PHP. By breaking QCubed apart into a core and submodules, we can offer a more flexible and leaner framework.

I propose we create a new repo for each of the following modules, nesting (roughly) shows dependency tree:
* qcubed-core | Configuration options and constants
  * qcubed-ui | QForms and QPanels
     * qcubed-ui-textbox | Each individual QControl, also plugins can now be packages
     * qcubed-ui-dialog
     * qcubed-ui-...
  * qcubed-orm | Models
     * qcubed-orm-codegen | Generates qcubed-orm Models from various sources.
       * qcubed-orm-codegen-mysql | Would also depend on qcubed-db
       * qcubed-orm-codegen-postgresql | Would also depend on qcubed-db
       * qcubed-orm-codegen-rest | Not even sure this works currently
  * qcubed-view | 
  * qcubed-controller | QForms are technically the controllers, but would abstract out a QForm to a front controller with multiple QPanel controllers.
     * qcubed-route | For the controllers. Determines the controller to run from the URL.
  * qcubed-db | MySQL, PostgreSQL, etc.
     * qcubed-db-qquery | MySQL commands, this may not be easy to abstract.

This will be a huge undertaking. Decoupling a framework like this is nothing to take lightly. This is just a first step towards an end goal. Things will become clearer as this document gets updated.

The examples currently rely on an entire framework, plus with unit tests and [an examples site](http://examples.qcu.be), they seem more like bloat. They may be simply be left behind.

This structure assumes codegen for ORM, this may be inaccurate. We will likely just have `qcubed-codegen -> qcubed-core`. Then if someone needs `qcubed-codegen-mysql` they include one dependency, then its dependencies are `qcubed-codegen + qcubed-db-mysql + qcubed-orm` which will chain down to `qcubed-codegen -> qcubed-core` and `qcubed-db-mysql -> qcubed-db -> qcubed-core` and `qcubed-orm -> qcubed-core` ultimately loading in `qcubed-codegen-mysql + qcubed-codegen + qcubed-db-mysql + qcubed-orm + qcubed-db + qcubed-core` which allow the end-user to codegen their Models from a MySQL database even if they don't use any other piece of QCubed.

The biggest problem is the tightly-woven nature of the framework. The dependency management process currently is that everything requires everything. It may be easiest to begin by removing the non-integral portions of the framework and then focus on only relying on the things we actually need to rely on. Starting small, we can pull out just core, mvc, codegen, controls and leave them as larger packages even if they all depend on each other at the moment, at least it is a start towards decoupling. We should also begin namespacing everything according to the [PSR-1 Standard](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md)
