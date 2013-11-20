Codegen creates ORM classes from your database, but it also creates form drafts which are a starting point for your application logic. All controls necessary to Create, Restore, Update, and Delete (CRUD) records are created for you.

There are two types of drafts created, a basic QForm-based version, and a more advanced QPanel-based Ajax dashboard version.

## QForm Drafts

If you take a look at the draft pages, you will notice that these are in fact [[QForms|QForm]]: the list and edit .php files (controllers) each have a corresponding .tpl.php file (views). These files will be located directly under /drafts.

## QPanel Drafts

The dashboard is an advanced code generated, Ajax powered way of providing CRUD functionality. Multiple QPanels work together inside of one QForm to provide a single-page administration interface for your ORM. These files are generated under /drafts/panels.

## Drafts Mean Unfinished

The reason these files are called "drafts" is that they are a starting point, you could actually use them as they are, but more likely you will want to extend these or change them to suit your needs. You will undoubtedly have business logic involving events and actions on these controls that is specific to your application.