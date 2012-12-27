QCubed is an MVC-based framework. Out of the box, it is set up to use multiple controllers. Using Apache .htaccess and some simple conventions, we can route through a front controller making for clean URLs and a more structured application.

## The Front Controller

The first place to start is "/index.php", we will need to set it up to be the front controller. 

```php
<?php
/* Include the most awesome PHP library ever. */
require("qcubed.inc.php");

/**
 * A front controller for handling site routing and template display.
 * @package application
 */
class MyApp extends QForm {
	public $pnlAppController;
	public $strPageTitle;

	protected function Form_Create(){
		parent::Form_Create();
		// Run the dispatcher
		$strClassName = QApplication::Dispatcher();
		
		// Check if the class exists, and load into the AppController
		$this->pnlAppController = new $strClassName($this, 'pnlMain');
		$this->pnlAppController->AddCssFile(__JQUERY_CSS__);
	}
}

/* Kick off the application controller with its chosen template. */
MyApp::Run('MyApp', __VIEW__.'/default.tpl.php');
?>
```

In order for this to work, we need to do a couple of things. There is a call to `QApplication::Dispatcher()` which doesn't exist, and we use `__VIEW__` which isn't defined. QCubed is pretty flexible, but for the purpose of this tutorial I will use "/includes/controller" to hold my QPanels and "/includes/view" to hold my templates. I define the `__VIEW__` global in "/includes/configuration/configuration.inc.php":

`define('__VIEW__', __INCLUDES__.'/view');`

The front controller is a QForm, in this example its template is at "/includes/view/default.tpl.php" and looks like this:

```php
<!doctype html>
<html>
	<head>
		<title><?php _p($this->strPageTitle); ?></title>
	</head>
	<body>
<?php
	$this->RenderBegin();
	$this->pnlAppController->Render();
	$this->RenderEnd();
?>
	</body>
</html>
```

## Dispatching

The dispatcher method is going to be what loads our main panel, our 'page.' It is determined by `QApplication::PathInfo()` and takes advantage of PHP5 autoloading.

For autoloading, in "/includes/configuration/prepend.inc.php", modify the Autoload function:

```php
public static function Autoload($strClassName) {
	// First use the QCubed Autoloader
	if (!parent::Autoload($strClassName)) {
		// TODO: Run any custom autoloading functionality (if any) here...
		
		// Transform a class name that looks like "ControllerAction" to "/controller/action"
		$strClassPath = preg_replace("/[A-Z]+/e", "strtolower(DIRECTORY_SEPARATOR .'$0')", $strClassName);
		if (file_exists($strFilePath = sprintf('%s%s.class.php', __INCLUDES__. '/controller', $strClassPath))) {
			require($strFilePath);
		}
	}
}
```

This will tell the application to look for controller panels in /includes/controller/ and that they will follow a pattern - a class name which looks like `ControllerAction` should be at "/controller/action.class.php" - so in order to load `PageHome` the panel is at "/includes/controller/page/home.class.php"

The dispatcher method also goes into prepend.inc.php, after the comment where it says 'add global functions':

```php
// TODO: Define any other custom global WebApplication functions (if any) here...

/* This is the Dispatcher function that will convert url parameters to class names.
 * Using PathInfo(), You could use query strings instead depending on your htaccess file.
 */
public static function Dispatcher(){
	//$strController = QApplication::QueryString('controller');
	//$strAction = QApplication::QueryString('action');
	$strController = QApplication::PathInfo(0);
	$strAction = QApplication::PathInfo(1);

	// Custom home page
	if (!$strController && !$strAction){
		$strClassName = 'PageHome';
	}
	// If there is a controller, but no action - Index is the action
	elseif (ctype_alpha($strController) && $strAction === null) {
		$strClassName = ucfirst(strtolower($strController)) . 'Index';
	}
	// If controller is valid and action is valid, combine the class name
	elseif (ctype_alpha($strController) && ctype_alpha($strAction)) {
		$strClassName =  ucfirst(strtolower($strController)) . ucfirst(strtolower($strAction));
	}
	// In all other situations, show a custom 404
	else {
		$strClassName = 'ErrorNotfound';
	}

	// Check if the class exists through lazy loading, and else set to 404
	if (!class_exists($strClassName)) {
		$strClassName = 'ErrorNotfound';
	}

	// Return the class name
	return $strClassName;
}
```

This will look for "/includes/controller/page/home.class.php" if "/index.php" is accessed with no parameters. If a controller is passed without an action - it will default to "/includes/controller/.../index.class.php"

Finally, if it can't find a panel to load, it will try to load "/includes/controller/error/notfound.class.php"

## Server setup
Create/modify your .htaccess file:

```
DirectoryIndex index.php

RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d

RewriteCond $1 !^(index\.php)
RewriteRule ^(.*)$ index.php/$1 [L] 
```

## Finishing up and moving on

Here is an example of a Home Page panel:

```php
<?php
/* Application home page. */
class PageHome extends QPanel{
	
	public function __construct($objParentObject, $strControlId = null) {
		try{
			parent::__construct($objParentObject, $strControlId);
		} catch(QCallerException $objExc){ $objExc->IncrementOffset(); throw $objExc; }
        
		// Set the view for this controller
		$this->strTemplate = __VIEW__ . '/page/home.tpl.php';
		// Page Title
		$this->strPageTitle = 'My Home Page';
        }
}
?>
```

Home page template `__VIEW__ . '/page/home.tpl.php'`:

```php
<h1>Welcome to my site</h1>
<p>We are now using QCubed in a front-controller pattern.</p>
```

You should now be able to expand on this, by adding some properties to the front controller and rendering header/footer separately or whatever you can think of. The panel drafts work pretty well under this method - just copy/paste for the most part.

This is based in part on a tutorial from Shahways Romani started here - http://www.qcodo.com/forums/forum.php/2/3236/