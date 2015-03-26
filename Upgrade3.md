# Upgrading from 2.2 to 3.0

QCubed 3.0 is such a significant change to QCubed, that we recommend you start with the clean install of QCubed 3, and then copy files and functions into the correct places from your 2.2 project. The process will take time, but should be relatively straight forward.

One of the first changes you will deal with is that we now use Composer to install QCubed, install plugins, and
manage updating to new versions. This change required a major change to the directory structure, and corresponding
changes to the configuration.inc.php file. Whereas in 2.2, your modified files were intertwined with core QCubed files,
using Composer requires having all of the core QCubed files in a 'vendor' directory which you do not edit, and all
the subclass files and other files which you modify to be in a separate directory. By convention, we name that
the 'project' directory, but you can call it whatever you like and point to it with defines in the configuration.inc.php
file. An additional advantage of the new structure is that its much easier to keep your modified files in a version control system like Git or Subversion and keep them separate from the core QCubed files.

A good portion of your upgrade work will be to move files from the old structure to the new one.

## Requirements
* PHP 5.4 or higher
* Composer installed on your development computer

## Getting Started

See the [Installation Instructions](/qcubed/framework/blob/alpha-3.0/INSTALL.md) to setup your initial directory structure.

## Codegen

1. Make the minimum amount of changes to your configuration.inc.php file for now, just enough to get codegen working. This
would normally include just your login information for your databases.
2. Compare the codegen_settings.xml file in the project directory to your file. Note that the name for `columnCommentForModelConnector` is
the new name for `columnCommentForMetaControl`. However, new features in version 3 make this feature obsolete.
3. Go to the QCubed start page and code generate. Review the messages output, and then verify that the correct files
appear in your `generated` directory in your `project` directory.

## Edit ModelConnector

The MetaControl has been renamed the ModelConnector, and has a new editor dialog that lets you control what type
of control is matched with each field in each table, and specify many of the options for each control. You may have created
custom templates or overrides in the MetaControl class to do some of these things,
which you can now use the ModelConnector editor to do more easily.

1. Copy changes you may have made to QCodeGen.class.php to the new one in `project/includes/configuration`.
2. Edit the `project/includes/configuration/configuration.inc.php` file and uncomment the line that reads
```
		//define ('__DESIGN_MODE__', 1);
```
3. Codegen
4. Go to the start page, and go to the form drafts.
5. Click `Create New` on a table
6. Right click on a control that appears
7. Change options for each control as appropriate
8. Click Save, Regenerate and Reload to see the results of your changes.

Repeat the above for each control and each table in your database. A few key options:
* ControlClass - The class name for the control. Any control that has registered itself to handle the given control type will appear in the list.
* PreferredRenderMethod - This allows you to set `AutoRenderChildren` on the super class and this render method will be called.

Note that you do not need to complete this step before moving on. Since these options are generated into the ModelConnectorBase class, at any time you
can right click on a control to modify its options and code generate. If you ever get into a situation that you can't
correct through the dialog, (like if you completely remove a control from the connector), you can edit the raw data
for the dialog at `project/includes/configuration/codegen_options.json`.

Now, examine your MetaControl classes in your 2.2 project, and move any overrides you still need to the corresponding
ModelConnector class in the `project/includes/connector` directory. Look particularly for places you changed the type of
control connected to a field, or modified parameters for that control. All of those should be done through the
ModelConnector editor dialog instead.

Click through the various form drafts and make sure everything is still working.

## Copy Model overrides

Copy any overrides you made to the files in `qcodo/includes/data_classes` to the `projects/includes/model`. Do not copy
anything in the `generated` directory.

## Move custom templates

If you made custom codegen templates, examine them and move the appropriate parts into the appropriate directory in
`project/includes/codegen/templates`. Note that the templates have had a few formatting changes to consider:

* Instead of `<?php echo` we now use the shorthand `<?=` tag, which is equivalent.
* The options on the first line of each template is no longer xml, but rather PHP code. See the core templates for an
example.
* ModelConnector (old MetaControl) controls are no longer created in the templates, but rather in classes that you
can override.

## Copy your QForm files

Copy your QForm files and base files to the new directory structure, then make the following global search and replace changes to them,
in the following order:

1. Replace `QMetaControl` with `QModelConnector`
2. Replace `MetaControl` with `Connector`
3. Replace `MetaAddColumn` with `AddConnectedColumn`
4. Replace `MetaAddEditLinkColumn` with `AddEditLinkColumn`
5. Replace `MetaAddEditProxyColumn` with `AddEditProxyColumn`
6. Replace `MetaDataBinder` with `ConnectorDataBinder`

## Problems?

Please post problems and issues to the forum so we can update this wiki for everyone.