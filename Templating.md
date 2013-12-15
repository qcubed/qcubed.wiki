## QForms

The most basic way to provide a template to a QForm is to name it the same as the class file but with a .tpl.php extension and save it in the same directory. 'example.php' will automatically look for a template at 'example.tpl.php': 

**example.php**

```php
<?php
class Example extends QForm
{
}
Example::Run('Example');
```

**example.tpl.php**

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

The two methods `RenderBegin()` and `RenderEnd()` delineate the part of the template where the QForm takes over, this is equivalent to `<form></form>` and all QControls must be rendered within the invocation of these methods.

### Adding controls

To add a control, declare it in the QForm and construct it in `Form_Create()`, then render it in the template:

**example.php**

```php
<?php
class Example extends QForm
{
    protected $lblHello;

    protected function Form_Create()
    {
        // The first parameter is the parent control, the second is the control's id.
        $this->lblHello = new QLabel($this, 'hello');
        // All QControls have a Text property.
        $this->lblHello->Text = "Hello World!";
    }
}
Example::Run('Example');
```

**example.tpl.php**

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

This will produce a span with an id of 'hello' containing the text 'Hello World!'.

## QPanels

Things are slightly different when it comes to QPanel templates. Along with being more flexible by not requiring RenderBegin() and RenderEnd(), they also have a new variable available called `$_CONTROL`.

A QPanel must define its template:

**example_panel.php**

```php
<?php
class ExamplePanel extends QPanel
{
    public function __construct($objParent, $strControlId=null)
    {
        parent::__construct($objParent, $strControlId);
        // Define the template to use when rendering this control.
        $this->Template = 'example_panel.tpl.php';
    }
}
```

**example_panel.tpl.php**

```php
<p>I am an example panel.</p>
```

In a QPanel template `$this` maps to the QForm, so we need a new variable in order to get the control's properties. `$_CONTROL` will map to the QPanel rendering the template. So to get to the Text property (every QControl has one) we just modify our template a little bit:

**example_panel.tpl.php**

```php
<p>This control's text is '<?php echo $_CONTROL->Text; ?>'.</p>
```

A template could be as generic as you need or, more likely, it can be tightly coupled with the properties of a single control.

### Automatically Rendering Child Controls

QControls also have a property called `AutoRenderChildren`. Rather than using a template, when setting this property the control will call the preferred render method of each of its children in turn. This is useful when you just want a simple wrapper control to contain a list of sub-controls.

**example_panel.php**

```php
<?php
class ExamplePanel extends QPanel
{
    public function __construct($objParent, $strControlId=null)
    {
        parent::__construct($objParent, $strControlId);
        // Auto Render Child Controls
        $this->AutoRenderChildren = true;
        $childControl = new QPanel($this, 'exampleChild');
        $childControl->Text = 'Child Control';
    }
}
```

The `$childControl` QPanel will automatically render when ExamplePanel is rendered, without the need for a separate template or even being declared in the class. This comes in handy when iterating over a set of data and producing an array of controls.

**example_panel.php**

```php
<?php
class ExamplePanel extends QPanel
{
    public function __construct($objParent, $strControlId=null)
    {
        parent::__construct($objParent, $strControlId);
        // Auto Render Child Controls
        $this->AutoRenderChildren = true;
        for ($i=5; $i>=0; $i--){
            $childControl = new QPanel($this, 'exampleChild'.$i);
            $childControl->Text = 'Child Control '.$i;
        }
    }
}
```

## Misc.

Using `echo` gets sloppy after awhile. QCubed has some helper methods, notably `_p()` and `_t()` which will perform `print()` and `QApplication::Translate()` respectively. The print shortcut is actually a little more beefed up than print, the point is that it can make a template more concise:

```php
<p>This control's text is '<?php _p($_CONTROL->Text); ?>'.</p>
```