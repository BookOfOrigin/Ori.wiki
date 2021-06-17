The autoloader is a major part of using Ori. The autoloader loads classes upon call using a `use` statement. 

The autoloader will load code from one of three places in the code base:

- includes/Controllers/*
- includes/Library/*
- vendor/*

The autoloader can load up any class without a require/include statement. (NOTE: DO NOT USE require/include in your code).

Example:

Class Path: includes/Library/Origin/Utilities/Settings.php
Use Statement: use \Origin\Utilities\Settings;

For more information on what this is/does see [php documentation](http://php.net/manual/en/language.namespaces.basics.php)

## Autoloader Important Notes:

- use statements must match the exact case of your class. 
- when calling use I highly suggest putting a \ before the class. It's not required in PHP, but it can save you troubleshooting time.
- If the autoloader bitches at you about not finding a class check to make sure there's a use line in the file first.
- You must call use in every file where you want to use a given class.
