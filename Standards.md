## Introduction

There are several good reasons to have strict coding standards for a web development project. They include:

* Standards enforce consistency
* Any programmer can easily read the code
* New programmers can ramp up quickly
* Programmers make fewer mistakes

For these reasons, we should use strict coding standards for all code, including CSS, HTML, Javascript, and PHP. Keep in mind, this is a working document. If for any reason a member of the team has a problem with the standard, we should discuss and possibly revamp the requirement.

## General Coding
Use a single tab for indentation (no spaces please)

Linebreaks are Unix style "\n".

Utilize the traditional UNIX style of including the opening brace on the same line as the expression, with the closing brace on it's own line.
```php
if ($intAssetId == 123) {
  ...
}

switch ($blnAssetFlag) {
  case true:
    ...
    break;
  case false:
    ...
    break;
}
```

## PHP
No all-uppercase abbreviations. For example, `GetHTMLStatic()` is incorrect. Instead, use `GetHtmlStatic()`.

PHP code must always be delimited by the full-form, standard PHP tags `<?php ... ?>`

Private variables are in camel case Hungarian notation
```php
$strHello = "Hello";
$intIndex = 0;
$arrStuff = array();
```
### Common prefixes
* str = String
* int = Integer
* flt = Float
* obj = Object
* arr = Array
* bln = Boolean
* pnl = QPanel
* lst = QListBox
* dtg = QDataGrid
* dtr = QDataRepeater
* txt = QTextBox
* btn = QButton
* lbl = QLabel
* ctl = QControl (Generic control)

### Global variables

Global Constants will be in all uppercase notation.

```php
define('SERVER_INSTANCE', 'dev');
define('__PREPEND_INCLUDED__', 1);
```

### Classes
PHP files that are a single class should have the extension .class.php

Class names are super-camel cased
```php
class Asset extends AssetBase {...}
```

Public properties are super-camel cased
```php
$objAsset = new Asset();
$objAsset->AssetId = 42;
```

### Documentation and Comments
We use PHPDoc to generate API documentation from the code comments, please thoroughly comment the *why* and not the *what*.

For private variables, use a simple `//` comment for developers.

All public methods and classes must contain a docblock comment

Classes:
```php
/**
* Short description
* Multiple line detailed description.
* The handling of line breaks and HTML is up to the renderer.
* Order: short description - detailed description - doc tags.
*
* @category QCubed
* @package QCodeGen
* @author Your name here
* @version 1.0.0
*/
```

Methods:
```php
/**
* Generates an asset code based on AssetId
*
* @param integer $intAssetId This is the asset_id needed to generate the asset code
* @param boolean $blnAssetFlag This tells us if we're generating an asset code, defaults true
* @return string $strAssetCode - This is the generated asset code
*/
public function GenerateAssetCode($intAssetId, $blnAssetFlag = true) {
  ...
  return $strAssetCode;
}
```
In addition to the above rules, here are a few important points about documentation:
* **Commenting Properties**: Properties are different from variables of an Object. You read and write variable values as well as property values by using the ```->``` operator for an object. However, properties are not declared anywhere in the class and are accessed using the ```__set``` and ```__get``` magic methods of PHP. When commenting properties for PHPDoc, comment them at the top. Properties that are read-only (ones which are present in the ```__get``` method but are not there in the ```__set``` method) should be declared using ```@property-read``` annotation. For a read-write property, use a ```@property``` annotation. The following example shows the format about how to PHPDoc-comment a property for a class: ```
/**
 * RectangleClass
 * Documentation comment for RectangleClass
 * 
 * @property-read float $Area Get the area of a rectangle ($fltVolume = $objRectangle->Area)
 * @property float $Length Set/Get the Length of a rectangle
 */
```


## Javascript

### Comments
Javascript comments should follow the same general guidelines that apply to PHP.

### jQuery
jQuery is in no-conflict mode. Use `jQuery()`, or `$j()`.
An alternative is to work in a self-executing function, passing jQuery as $, this method will be more familiar to some.
```javascript
(function ($){
...
}(jQuery, undefined));
```

A javascript variable that returns a jQuery collection should begin with $ to indicate chainability
```javascript
$divs = jQuery('div');
$divs.hide();
```

## HTML

We don't enforce any particular doctype, although the framework itself strives to be HTML5. It should also validate XHTML 1.0 Transitional.

Close all tags. Even self-closing tags. `<hr />`,`<br />`, `<input />`

## CSS

The framework itself should only contain the CSS for the drafts, codegen, examples, error and start page. This should be consistent with the default jQuery UI theme and should be as slim as possible.

Do not over-qualify selectors, use a unique class name whenever possible. In keeping with jQuery UI, namespace with hyphens.
```css
/* This is good. */
.ui-datagrid-row { ... }

/* This is (extremely) over-qualified. */
body h2.ui-widget-header span { ... }
```