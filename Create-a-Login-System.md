QCubed did not generate a login form for us! After all, QCubed is a low-level framework and as such doesn't have built-in user authentication. But by using [[QForms|QForm]] it is extremely easy to build a custom one!

A login form is basically a QForm with 3 controls: a username field, a password field and a login button. As we know by now, a QForm consists of 2 pages, so let's create them: login.php for the logic and login.tpl.php for the display.

## Create the controller

**login.php**

```php
<?php
    require_once('../includes/prepend.inc.php');
    class LoginForm extends QForm {
       protected $txtUsername;
       protected $txtPassword;
       protected $btnLogin;
       protected function Form_Create() {
          $this->txtUsername = new QTextBox($this);
          $this->txtUsername->Name = 'Username';
          $this->txtPassword = new QTextBox($this);
          $this->txtPassword->Name = 'Password';
          $this->txtPassword->TextMode = QTextMode::Password;
          $this->btnLogin = new QButton($this);
          $this->btnLogin->Text = QApplication::Translate('Login');
          $this->btnLogin->AddAction(new QClickEvent(), new QServerAction('btnLogin_Click'));
          $this->btnLogin->PrimaryButton = true;

      }
      protected function btnLogin_Click($strFormId, $strControlId, $strParameter) { ... }
   }
   LoginForm::Run('LoginForm', 'login.tpl.php');
?>
```
Nothing new here. We created a class `LoginForm`, which extends QForm. We assign 3 members to it to hold the fields and button, and assigned some properties. We also assigned a `btnLogin_Click()` event to the `$btnLogin`. At the end, we “run” the form.

## Create the View

**login.tpl.php**

```php
<?include "header.inc.php" ?>
   <?php $this->RenderBegin() ?>
      <h1>Login</h1>
      <div class="form-field"><?php $this->txtUsername->RenderWithName(); ?></div>
      <div class="form-field"><?php $this->txtPassword->RenderWithName(); ?></div>
      <div class="form-actions"><?php $this->btnLogin->Render() ?></div>
   <?php $this->RenderEnd() ?>
<? include "footer.inc.php" ?>
```

Nothing special on this page either. We include the header and footer (you do have a header and footer, right?), and for the QCubed framework to do its job, include `RenderBegin()` and `RenderEnd()`. Then, for each member we declared in the login.php page, we call `RenderWithName()`. The difference between this and `Render()` is that now the name we have assigned to the object in `Form_Create()` will be added as a label. It is good practice to have a label for each field, QCubed makes this a no-brainer.

## Verify the User

The form we have created so far does not do anything, as the `btnLogin_Click()` method is still empty. To check if a valid user has authenticated, we need to retrieve the user from the database, and verify the password against the (hashed) value that is present in the database. Let's put this into code:

```php
protected function btnLogin_Click($strFormId, $strControlId, $strParameter) {
    $objUser = User::LoadByUsername($this->txtUsername->Text);
    // This would normally go into Form_Validate(), but that's for another post.
    if (!$objUser || $objUser->Password !== sha1($this->txtPassword->Text)) {
        $this->txtPassword->Text = "";
        $this->txtPassword->Warning = "Unknown user or password";
        return;
    }
    $_SESSION['User'] = serialize($objUser);
    QApplication::Redirect('index.php');
}
```

First, we load the user by their username. As the username field had an UNIQUE index on it, the `LoadByUsername()` method was generated for the User class. Next, we check if the user object is filled. If not, no valid username was specified. We set a warning for the user, and return. Next, we verify if the password we received matches the one in the database. If not, simply set a warning and return. If all checks pass, we know we have a valid user, and we can redirect them to the index.php page. We also store the user object in the plain PHP session variable. This allows us to verify if a user is logged on or not later...

## Protect the Pages

There are many ways to protect pages from unauthorized access. One way to do it is to verify on every page that needs to be protected whether a user is logged in or not. To avoid duplication of code, we create a special file which handles this:

**protected.inc.php**

```php
<?php
    require_once("prepend.inc.php");
    if (!isset($_SESSION['User'])){
        QApplication::Redirect('login.php');
    }
    $objUser = unserialize($_SESSION['User']);
    // make sure no errors occurred in translation and the session's User variable is a User object
    if (!($objUser instanceof User)){
        QApplication::Redirect('login.php');
    }
?>
```

What this file does is to check if the current php session contains the variable "User". If not, it redirects to the login.php page we just created. We then take the value of `$_SESSION["User"]` and put it in the `$objUser`. If the result works out ok, we have a valid user. If not, we redirect to the login page.

Now, on every page we wish to password protect, simply include “protected.inc.php” and the user will be redirected to login.php when not logged in. So, our index.php now becomes:

```php
<? include "protected.inc.php" ?>
<? include "header.inc.php" ?>
...
```

And we should be able to login as well!

## Further Improvements

Instead of using a file include, add a new static method to `QApplication` called `Authenticate()` that will perform the same check and call that method in any QForm that needs authentication.

Redirect with an extra parameter containing the page to return to once authenticated. Extend the authentication method to:

```php
$currentPage = $_SERVER['REQUEST_URI'];
QApplication::Redirect('login.php&strReferrer='.urlencode($currentPage));
```

Then modify the `btnLogin_Click()` like the following:

```php
$strReferrer = QApplication::QueryString("strReferrer");
if ($strReferrer){
    QApplication::Redirect(urldecode($strReferrer));
}else{
    QApplication::Redirect('/');
}
```