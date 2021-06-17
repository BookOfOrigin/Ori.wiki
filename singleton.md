A singleton is a class that extends \Origin\Utilities\Types\Singleton. Singletons are classes that should only exist one time globally. 

Singletons solve the following problems:

- Prevent resources from being connected to multiple times in the same execution EG: database, log file, etc...
- Prevent the programmer from having to pass around references to a given class everywhere.
- Can be called statically: Class::Get()->Function() while having the benefits of being real objects with the ability to have private changeable variables.

