Bucket is a getter/setter that allows strict typing in PHP. I highly encourage the use of buckets over public variables.

## Use

    use \Origin\Utilities\Bucket\Bucket;
    use \Origin\Utilities\Bucket\Common;

## Creating Buckets On an Object

     class Example {
          use Bucket, Common {
              Number as ID;
              String as Username;
              Date as Genesis;
              Boolean as Deleted;
          }
     }

## Setting a bucket to a value

    $example = new Example();
    $example->ID(11); // Class will now store ID = 11

## Get a bucket value back

     echo $example->ID(); // Prints 11

## Empty Bucket Response

Empty buckets will return null.

Example:

    if($example->Genesis() === null){
       // No genesis has been set
    }

## Supported Bucket Types:

- Boolean (true or false)
- Date (DateTime object)
- Float
- Hash (array)
- Number
- Objects (any object)
- String
- Any (no strict typing, not recommended)

## Additional Features

Any bucket can be instantly converted into a hashed array.

    var_dump($example->ToArray());