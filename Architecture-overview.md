![QCubed](http://qcu.be/sites/all/themes/qcubednew/images/QCubed.png)
# Architecture Overview (v3)
## RAID
QCubed's primary goal is rapid development of a web application, starting from a SQL database model. QCubed can be used in a lot of other contexts, but much of the architecture is guided by that overarching goal.

Historically, a QCubed application was not particularly fast, but was "fast enough". Starting with version 3, there has been more emphasis on creating faster widgets and an architecture that is more responsive to user input. QCubed works well for applications that have a large data description, and hundreds to thousands of users.

##Code Generation
### CRUD (CReate, Update, Delete)
To accomplish rapid application development, QCubed starts by generating a complete web site starting from a SQL database schema. List forms are generated for each table to display summary information for all the records in a table, and edit forms are created to edit individual records, or create new ones. 

See [[Code Generation|Architecture-codegen]] for more details.

### ORM (Object Relational Model)
The code generation process will also generate PHP objects that mirror to some extent the data in the SQL database.

See ORM Architecture for more details.

## Scaffolding
Web sites change. Much of QCubed's architecture is designed to permit changes in the database schema with minimal impact to a working web site.

To do this, generated code is divided into files that are updated every time you do a code generation, and files that are only created the first time you generate code, and are untouched afterwards. Continually generated files are put in the project/generated directory, and one-time files are put in the project/includes directory. The one-time files are subclasses of the generated files, so that you always get the new capabilities that are a result of changes to your database schema, but you can override those capabilities when you want in the one-time files.

Similarly, most QControls have a base file, that is part of the installation of QCubed and gets updated as QCubed changes, and a subclass, that is put in your project/controls directory and that allows you to customize each control.

See QControl and HtmlAttributeManager for more information on QControls.

## The QForm
Users enter your application by entering the URL of a QForm file. The QForm is the controller of a web page, and is responsible for drawing all the objects on the page, saving and restoring the state of the objects, validation, and routing user events to event handlers. 

See QForm Architecture for more information on the QForm. 


