## QForms

The most basic way to provide a template to a QForm is to name it the same as the class file but with a .tpl.php extension and save it in the same directory. example.php will automatically look for a template at example.tpl.php: 

example.php

```php
<?php
class Example extends QForm
{
}
Example::Run('Example');
```

example.tpl.php

```php
<!doctype html>
<html>
<head>
<title>Example QForm</title>
</head>
<body>
<h1>Example QForm</h1>
<?php $this->RenderBegin(); ?>
<!-- QForm Content Begin -->

<!-- QForm Content End -->
<?php $this->RenderEnd(); ?>
</body>
</html>
```

Passing a second parameter to the `Run()` method, `Example::Run('Example','/view/example.tpl.php')`, will allow you to specify which file to use if you want to organize your views in a separate directory.

### RenderBegin and RenderEnd

The two methods RenderBegin() and RenderEnd() delineate the part of the template where the QForm takes over, this is equivalent to `<form></form>' and controls must be rendered within the invocation of these methods.

### Adding controls

To add a control, declare it in the QForm and construct it in `Form_Create()` then render it in the template:

example.php

```php
<?php
class Example extends QForm
{
    protected $lblHello;

    protected function Form_Create()
    {
        $this->lblHello = new QLabel($this, 'hello');
        $this->lblHello->Text = "Hello World!";
    }
}
Example::Run('Example');
```

example.tpl.php

```php
<!doctype html>
<html>
<head>
<title>Example QForm</title>
</head>
<body>
<h1>Example QForm</h1>
<?php $this->RenderBegin(); ?>
<!-- QForm Content Begin -->
    <?php $this->lblHello->Render(); ?>
<!-- QForm Content End -->
<?php $this->RenderEnd(); ?>
</body>
</html>
```

## QPanels

Things are slightly different when it comes to QPanel templates. Along with being more flexible by not requiring RenderBegin() and RenderEnd(), they also have a new variable available called `$_CONTROL`.

A QPanel must define its template:

example_panel.php

```php
<?php
class ExamplePanel extends QPanel
{
    public function __construct($objParent, $strControlId=null)
    {
        parent::__construct($objParent, $strControlId);
        $this->Template = 'example_panel.tpl.php';
    }
}
```

example_panel.tpl.php

```php
<div>I am an example panel.</div>
```

In a QPanel template `$this` maps to the QForm, so we need a new variable. `$_CONTROL` will map to the QPanel rendering the template. So to get to the Text property (every QControl has one) we can modify our template a little:

example_panel.tpl.php

```php
<div>This control's text is '<?php echo $_CONTROL->Text; ?>'.</div>
```

A template could be as generic as you need or it can be tightly coupled with the properties of a single control.

## Misc.

Using `echo` gets sloppy after awhile. QCubed has some helper methods, notably `_p()` and `_t()` which will perform `print()` and `QApplication::Translate()` respectively. The print shortcut is actually a little more beefed up than print, the point is it can make a template more concise:

```php
<div>This control's text is '<?php _p($_CONTROL->Text); ?>'.</div>
```
