## Introduction

There are several good reasons to have strict coding standards for a web development project. They include:

* Standards enforce consistency
* Any programmer can easily read the code
* New programmers can ramp up quickly
* Programmers make fewer mistakes

For these reasons, we should use strict coding standards for all code, including CSS, HTML, Javascript, and PHP. Keep in mind, this is a working document. If for any reason a member of the team has a problem with the standard, we should discuss and possibly revamp the requirement.

## General Coding
Use a single tab for indentation (no spaces please)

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

## Global variables

Global Constants will be in all uppercase notation.

```php
define('SERVER_INSTANCE', 'dev');
define('__PREPEND_INCLUDED__', 1);
```

## Classes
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

## Documentation and Comments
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