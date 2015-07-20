![QCubed](http://qcu.be/sites/all/themes/qcubednew/images/QCubed.png)
# Code Generation Architecture (v3)
Code generation currently is handled from a web page accessible from the startup page. This web page launches the Run method in the QCodeGen class, and everything proceeds from there. 

## Schema Objects
The first step of code generation is reading the database schema and creating PHP objects that correspond to the SQL objects and relationships. Each of these PHP objects contain the SQL name, and the corresponding PHP name(s) of each item.

The definition of these objects can be found in the `vendor/qcubed/framework/codegen` directory.

- **QTable** represents the schema for a SQL table. 
- **QColumn** represents the schema for a SQL column in a table.
- **QIndex** represents an index to a column.
- **QReference** represents a column that is a foreign key to a column in another table.
- **QReverseReference** is a kind of virtual column which indicates another table has a reference to a column in this table. Reverse references can create a one-to-many relatinship, or if they have a  unique index, a one-to-one relationship.
- **QManyToManyReference** is a virtual column which indicates a many-to-many relationship that is created through an intermediate association table. The names of association tables by convention end with a '_assn' suffix.
- **QTypeTable** represents a special kind of table that is converted to a PHP class that represents an enumerated type. Not just the schema is read, but the contents of the table as well, and each record is converted to constants in the PHP class.

## Codegeneration Templates
Template files are loaded, and these template files create the form files and model files that are the scaffolding for the your website. 

The templates have their own scaffolding, which lets the developer insert custom templates, or include templates created by others, without needing to change the default templates that are included with QCubed.

The hierarchy for which directories are searched for templates is defined in the contructor of the `project/includes/codegen/QCodeGen.class.php` file. By default, the `project/includes/codegen/templates` directory is searched first, and then the `vendor/qcubed/framework/codegen/templates` directory. Files found first will overwrite files with the same name found later in the search paths. Edit the QCodeGen.class.php constructor to add additional search paths if needed.

By convention, files that begin with an underscore are the ones processed by QCodeGen. Files that do not begin with an underscore are not processed directly, but can be included into the underscore files.

## Form Generation

The form templates generate list forms, edit forms and model connectors. 

List forms usually display html tables that display the content of the corresponding SQL table. They come with the ability to create a new record, or edit a current record. Since a SQL table might have a lot of data, some kind of paginator is often used to display a subset of the data. Other controls can be added to the form to narrow the number of items displayed and help the user search for a particular item. 

Edit forms draw controls that allow the user to edit a particular record. The list form will send the user to the edit form when the user indicates they want to edit a particular record, or create a new one.

Model connectors are helper classes which instantiate specific types of QControls to edit specific columns in the database, and also contain the code to save and load the data in those controls to and from the database.

#### The Control Code Generators
QCubed Version 3 introduces the concept of giving each control the ability to generate its own code for the ModelConnector. This allows the developer to change the type of control that is mapped to a specific column in the database, and have the model connector automatically know how to move the data to and from the control. It also gives the ability for plugin controls to be created that can be mapped to specific fields in a database and be included in the codegen process.

In the core code for QCubed, each control that can be used by the code generator has a corresponding class in the `vendor/qcubed/framework/codegen/controls` directory. These classes contain specific methods that are called by the codegen templates to assemble the ModelConnector.

See the Creating a Plugin documentation for information on creating a code generator for a plugin.

### The Model Connector Edit Dialog
The Model Connector Edit Dialog lets the developer easily edit the mapping between a particular column in the database schema and a particular type of control. It also allows the developer to specify additional options for the control.

The dialog itself is enabled by defining the "__DESIGN_MODE__" constant in the configuration.inc.php file. To bring up the dialog, the user right clicks on a control that is in a generated edit form. The dialog saves these settigs in the `project/includes/configuration/codegen_options.json` file, and this file is read during the codegen process to control how the ModelConnector files are generated.

### Customizing Form Generation
There are many ways to customize form generation to suit the needs of the developer:

- Place template files in the `project/includes/codegen/templates` directory with the same names as files in the `vendor/qcubed/framework/codegen/templates` and those files will be used instead.
- Use the Model Connector Edit Dialog dialog to change how the ModelConnector class will be generated.
- Directly edit the `codegen_options.json` file.
- Change the default settings that control which type of control is generated for each type of SQL column. To do this, override the `ModelConnectorControlClass` method in QCodeGen.
- Change how a particular type of control is generated by over-riding the code generator for that control. Overriding methods can be put in the files found in the `project/includes/codgen/controls` directory.
 
### Customizing Forms Outside of Code Generation
The scaffolding generated allows forms to be customized in ways separate from code generation, through subclasses of the generated classes. There are many places to make these modifications in the `projects` directory that will not be affected by subsequent code generations:

- The form files
- The edit and list panels
- The model connectors

## Model Generation
The models are PHP objects that represent records in the SQL database. Like other code generations, models are generated in a "base" version that gets over-written every time there is a code generation, and a subclass version that is only generated if the file does not exist.

To make changes to how the base version of models are generated, insert files into the `project/includes/codegen/templates` directory that override matching files in the v`endor/qcubed/framework/includes/codgen/templates` directory. In particular, you can create a `custom_funcs.tpl.php` file to add codegenerated capabilities to your model classes.

See Model Architecture for a more detailed discussion of the ORM architecture.