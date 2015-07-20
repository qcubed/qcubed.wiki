![QCubed](http://qcu.be/sites/all/themes/qcubednew/images/QCubed.png)
## Features
### MVC Architecture

QCubed is an [MVC (Model View Controller)](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) style PHP Development Framework. QCubed accomplishes this through some unique concepts, as described below.

### Platform

QCubed, as of now needs PHP version 5.2 or higher to run. For the model part, it requires the related PHP DB extensions (php-pgsql, php-mysqli etc) to work. For the code generation to work, QCubed requires that XML extensions be present [XMLReader](http://in3.php.net/xmlreader) seems to work fine.

#### Database (Model)

* Support for multiple databases - QCubed supports MySQL, PostgreSQL, Oracle, Microsoft SQL Server and more! You may also use multiple databases in a single QCubed-based application.

* [[Code Generation|Codegen]] - QCubed can generate ORM classes for all of your databases (and tables).

* [[ORM Classes|ORM]] - QCubed turns your database structure into an ORM model in PHP helping you focus on things that matter more while keeping the redundant jobs easy.

* ORM Relationships - QCubed's ORM classes take into account the foreign keys and reverse relationships to make it extremely easy to work with databases and avoid errors in code.

* Query Caching - QCubed supports caching query results to reduce database load for very expensive queries.

* Object Caching - QCubed currently supports caching of single ORM objects using memcached for faster loads on single objects.

* Flexible Querying - With QCubed, you can do most of the SQL job using the Code-Generated classes, but writing your SQL is not prohibited by any means!

* [[Automatic Form Creation|Form Drafts]] - When QCubed runs the 'Code Generation', it also creates 'drafts' which are a starting point for forms which can be used to input data straightaway. No need to write code for CRUD operations in your webapp, simply extend the drafts to suit your business logic.

* Dedicated Control Creation - You get a dedicated control for every single column of every single table of every database you added in your configuration file and ran codegen on! We call them Meta Controls. They are what make up the Drafts, actually!

#### Presentation (View)

* [[QForm]] - QForms are used to create a new webpage/webapp using QCubed. They encompass both the view and controller parts of the MVC model.

* [[HTML Templates|Templating]] - QCubed helps you keep the HTML code separate from the PHP code and saves you from confusion that the combination can create. With QForms, you write a class with PHP code determining what to do and leave the presentation on the template file.

* Full support for jQueryUI - QCubed comes along with the latest version of jQueryUI available at the release time. The best thing is - you can manage your jQueryUI widgets using PHP code since every jQueryUI widget has been made into a QControl.

* Elements are individual Controls - All UI elements such as buttons, textboxes, radio buttons, checkboxes etc are treated as QControls and you can control the behavior and looks any way you want. You might even [[create your own control|Building a custom control]] by combining them and optionally putting them in a QPanel.

* DataGrids - QCubed has a special control called QDataGrid which takes displaying and filtering data in tabular format to a whole new level!

#### Actions and Events (Controller)

* Event Driven Programming - QCubed is fully event driven. You can define each control (like buttons, textboxes, checkboxes etc) with its own set of events and actions.

* Actions - QCubed supports single as well as multiple actions on every control. Actions are taken when an event is fired. Some frequently used actions are QServerAction (does the job by reloading a page), QAjaxAction (does the job using Ajax), and QJavascriptAction (executes client side javascript).

* Events - QForms, the main presentation class of QCubed supports events (e.g. Escape Key press, Enter key press, click, hover, mouse over, focus, blur and more). You can define an Event-Action pair on any QControl of your wish!

* Full support for jQuery - QCubed comes with latest version of jQuery at the release time. So you can write jQuery code in your javascript files seamlessly.

### Freedom to the developer

* Code Customization - QCubed is meant to be built upon and modified. For instance, you could choose to go with a [[front-controller pattern|Front Controller Pattern]].

* Extensible - QCubed is fully based on OOP. You are free to derive and extend every single class and customize it your needs, and as long as you place the code in a separate folder than the rest of the QCubed core code, they will not be overwritten on upgrades! This is the recommended way to stretch your arms.

* Plugins - Think you made something good which can be shared with the world? Well, you can create plugins and help those who are in need without having to modify the core! It also helps you package a large web app based on QCubed into smaller modules and make them 'installable' really easily! Impressive, isn't it? Plugins are available to download from https://github.com/qcubed/plugins

* License - QCubed is released under MIT license. So forget your worries about using it in proprietary projects, we are not coming after you with a lawyer. :)

### Security

* XSS Protection - QCubed now comes with [HTMLPurifier](http://htmlpurifier.org/), one of the best HTML filtering libraries available to prevent Cross Site Scripting attacks. Just add a line to your code. This feature can be enabled, disabled and customized as you wish.

* [[Protection from SQL injection|SQL Injection]] - Your site is protected from SQL injection attacks by default (as long as you stick with QQueries; for custom queries, you must take care of input). Work is underway to support parameterized queries.

* Moving Server-side includes - QCubed allows you to move your includes directory to anywhere on the filesystem hence protecting your most valuable assets.

* Protection for important scripts - You can control the CLI runtime access to sensitive parts of your application based on IP address ranges.

### Scalability

* FormState handling on databases - QCubed saves the 'state' of every page your users view. QCubed allows you to handle them (through periodic garbage collection and storage) in a database, thus enabling you to deploy two or more web servers serving the same application if the load is high.

* Session handling on databases - PHP stores user sessions on local disk. This does not work well when you have more than one web server serving the same site. QCubed allows you to handle all the sessions on a central database of your choice which you are already using in the application. It's as simple as defining a table and enabling it in the QCubed configuration.

### Coding Experience and Support

* Low Learning Curve - Code written in QCubed is easy to write, read and understand. Also, the way everything is structured takes full advantage of code completion features in all the popular IDEs (such as Eclipse, Netbeans, KDevelop, PHPStorm, Visual Studio, etc).

* [Community Support ](https://github.com/organizations/qcubed/teams/235645)- The QCubed community is there to help you with problems, anytime!

* [Documentation](http://api.qcu.be/) - The framework API documentation is available online and can be generated locally, and is constantly improving. Even generated code functions come complete with PHPDoc comment blocks.

## Getting Started

Some tutorials that will help you get started with QCubed:
* Rapid Application Development with QCubed, a step-by-step guide courtesy of Gianni Rossini:

 * [v2.2.0 (PDF)](http://digidownload.libero.it/magiainformatica/doc_qcubed/qcubed-quick-start-guide_v220.pdf) | [Code Samples](http://digidownload.libero.it/magiainformatica/doc_qcubed/qcubed_quick_start_v220_source_chap02_08.zip)

 * [v2.1.0 (PDF)](http://digidownload.libero.it/magiainformatica/doc_qcubed/qcubed-quick-start-guide_v210.pdf) | [Code Samples](http://digidownload.libero.it/magiainformatica/doc_qcubed/qcubed_quick_start_guide_chap2-chap8.rar)

 * [v1.0 (PDF)](http://www.qcu.be/files/qcubed_quickstart_v1_0_rev_c_0.pdf) Very dated, but still useful.

* [[Templating]]

* [[Applying Styles|App Styling]]

* [[Building a custom control|Building a custom control]]

* [[Using a Front Controller pattern|Front Controller Pattern]]

* [[Create a Login System]]

* Building a Wiki [[Part 1|Building a Wiki Part 1]] | [[Part 2|Building a Wiki Part 2]]

* [Video Screencasts](http://qcu.be/content/video-screencasts)


## Examples Site

The [QCubed Examples site](http://examples.qcu.be) is running all the examples for the most recent QCubed version.

## Contributing to QCubed
We are a community-driven PHP framework and welcome your input. Please read through the workflow and standards to learn how to be a better contributor.

* [[Roadmap|Roadmap]]
* [[Development Workflow|Workflow]]
* [[Coding Standards|Standards]]
* [[How to git for svn users|how-to-git-for-svn-users]]
* [[Architecture Overview|Architecture-overview]]

### Report Bugs

Look at the [issues](https://github.com/qcubed/framework/issues). If you find something that hasn't already been reported, create a new issue. Here are some guidelines to use when creating a new issue:

* Use the label 'bug'
* Be as descriptive as possible, include as much information about how to recreate the bug as possible.
* Remember we are not all native English speakers, be clear and concise and avoid slang terms or acronyms.
* Be patient.

### Document Features

Update the [wiki](https://github.com/qcubed/framework/wiki) or fork the framework, update the PHPDoc comment blocks, then make a pull request.

>Wanted to drop a message in here thanking everyone for their efforts, we have a lot to iron out still, but we are definitely moving forward. With the transition to Github, we can return our focus to the framework itself rather than all the infrastructure around it. The community drives QCubed forward, and we thank you for your contributions.

## Developed with PHPStorm

QCubed was selected by Jetbrains as one of the open source projects to receive a license for [PhpStorm](http://www.jetbrains.com/phpstorm/), an incredibly smart IDE for PHP applications. Since then most us, the core developers have been using the same to improve QCubed. Thanks to Jetbrains for supporting QCubed. This banner is here to show our support back towards PhpStorm (and Jetbrains) which helps us move the complex pieces of QCubed with ease so that the development continues.

![PHPStorm IDE](http://trac.qcu.be/projects/qcubed/raw-attachment/wiki/PhpStorm/PhpStorm.png)

## We are still currently working to [migrate content](http://trac.qcu.be/projects/qcubed).