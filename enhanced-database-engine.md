Ori supports an enhanced database engine that allows you to do the vast majority of tasks with regard to the database without writing SQL. It allows you to use an object and connect that object to the database.

## Table

First you'll need a table in the database. Ori needs a specifically designed table for this to work. If you're dealing with an older code base that you're converting you may not be able to use these features without converting the table structure first. If you're unsure how to do that contact Justin first.

    CREATE TABLE IF NOT EXISTS `accounts` (
        `ID` int(11) NOT NULL,
        `Email` varchar(255) NOT NULL,
        `Password` varchar(255) DEFAULT NULL,
        `Salt` varchar(255) NOT NULL,
        `OAuth` varchar(255) DEFAULT NULL,
        `Deleted` int(1) NOT NULL DEFAULT '0',
        `Genesis` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
        `Mutation` timestamp NULL DEFAULT NULL
    ) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=latin1;

    ALTER TABLE `accounts` ADD PRIMARY KEY (`ID`);

    ALTER TABLE `accounts` MODIFY `ID` int(11) NOT NULL AUTO_INCREMENT;

**Alternatively**: You can define your table using PHPMyAdmin using settings like those shown in this screenshot: http://nerd.guru/screenshots/chrome_2018-12-17_09-53-19.png

Notes:

- All tables must have an ID, Deleted, Genesis and Mutation columns.
- ID must auto increment and be numeric.
- Deleted must be int(1) and have a default of '0'.
- Genesis and mutation must be timestamps.
- Genesis must be the current timestamp.
- Mutation is suggested to be a trigger. See Optional, but Recommended below.

## Connecting PHP to the DB

Once you have a table setup you can then make a model for it in PHP. This object will represent one row in the database.

    use \Origin\Utilities\Bucket\Bucket;
    use \Origin\Utilities\Bucket\Common;
    
    class Account extends \Origin\DB\DatabaseAssistant {
        public $table = 'accounts'; // This must match your table's name.
        use Bucket, Common {
            Number as ID;
            String as Email;
            String as Password;
            String as Salt;
            String as OAuth;
            Boolean as Deleted;
            Date as Genesis;
            Date as Mutation;
        }
    }

## Usage

There are a variety of ways to use the enhanced database system. We'll start with common use cases and move to more advanced.

### Insert A Row

    $email = 'test@test.com';
    $password = 'test'; // Normally we'd encrypt this, but this is just an example.
    $salt = 'test'; // Normally this would be random, but just an example.

    $account = new Account();
    $account->Email($email);
    $account->Password($password);
    $account->Salt($salt);

    if($account->Insert()){
        /* 
         * The row was inserted successfully.
         * At this point the $account variable has automatically had an ID, Genesis and Mutation applied to it from the database.
         * So if you call $account->ID() it'll return the inserted row ID.
         */
    }

### Fetch A Row By ID.

    $id = 11;

    $account = new Account();
    if($account->QueryID($id)){
       // The account object is now populated so we can do things with it:
       echo $account->Email();
    }

### Update An Object

    // This presumes you've already got a populated object. See Fetch A Row By ID above.
    $email = 'new_email@test.com';
    $account->Email($email); // Change the email value.
    if($account->Update(['Email'])){
       // Email has been updated.
    }

Notes: You can neglect to pass an array to Update. When you do it will update all of the fields in the object with their current values.

### Delete An Object

   // This presumes you've already got a populated object. See Fetch A Row By ID above.
   if($account->Delete()){
      // Row marked as deleted.
   }

Notes:

- This doesn't actually delete a row, just marks it as deleted.
- Deleted rows will not be returned by QueryID() by default :D.
- If you need to fetch a deleted row for some reason passing (boolean) true to QueryID() as it's second parameter will fetch it anyway.

### Array To Object.

Sometimes you have an array that you'd like to convert into an object here's how you do that. 

    $array = array(
        'Email' => 'test@test.com',
        'Password' => 'your mom'
    );

    $account = new Account();
    if($account->ArrayToObject($array)){
        // Object is now populated with the array :)
    }

### Query Multiple Objects

Sometimes you want to query multiple objects at the same time. Let's say you wanted to create a list of all accounts. Here's how you'd do it.

    // For this we'll need to use another class. Selector.
    use \Origin\DB\Selector;
    
    ...
   
    $accounts = Selector::Get()->FetchObjects((new Account()));

     // Iterate over all accounts and print the email:
     foreach($accounts as $account){
         echo $account->Email();
     }

    // The result will be all of the account rows in the database in an [array object](http://php.net/manual/en/class.arrayobject.php).

### Query Multiple Objects With Parameters.

Sometimes you only want to query a subset of a table. EG: accounts older than 30 days. Here's how you do that:

     // For this we'll need to use 2 other classes. Selector and Parameters.
    use \Origin\DB\Selector;
    use \Origin\DB\Parameters;
    
    // Create Parameters.
    $parameters = new Parameters(
        array(
           'Column' => 'Genesis', 
           'Value' => (new DateTime())->modify('-30 days'),
           'Comparitor' => Parameters::LT // less than because we want dates that are less than this value.
    );
    
    // Execute Statement
    $accounts = Selector::Get()->FetchObjects((new Account()), $parameters);

Alternatively this can be done in a more compact format:

    // Execute Statement
    $accounts = Selector::Get()->FetchObjects((new Account()), (new Parameters(
       ['Column' => 'Genesis', 'Value' => (new DateTime())->modify('-30 days'), 'Comparitor' => Parameters::LT]
    )));

Additional parameters can be added by adding more arrays to parameters. So if we wanted accounts older than 30 days with a password of 'password' we'd do:

    // Execute Statement
    $accounts = Selector::Get()->FetchObjects((new Account()), (new Parameters(
       ['Column' => 'Genesis', 'Value' => (new DateTime())->modify('-30 days'), 'Comparitor' => Parameters::LT],
       ['Column' => 'Password', 'Value' => 'password'] // no comparitor needed since the default comparitor is =.
    )));

### Children    

Sometimes you'll have objects which should have children. Let's say the accounts table has a bunch of settings associated with it. We'd create a settings table like this:

    CREATE TABLE IF NOT EXISTS `account_settings` (
        `ID` int(11) NOT NULL,
        `AccountID` int(11) NOT NULL,
        `Name` varchar(255) DEFAULT NULL,
        `Value` varchar(255) NOT NULL,
        `Deleted` int(1) NOT NULL DEFAULT '0',
        `Genesis` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
        `Mutation` timestamp NULL DEFAULT NULL
    ) ENGINE=MyISAM AUTO_INCREMENT=1 DEFAULT CHARSET=latin1; 

So we'd create an object like this:

    use \Origin\Utilities\Bucket\Bucket;
    use \Origin\Utilities\Bucket\Common;
    
    class AccountSetting extends \Origin\DB\DatabaseAssistant {
        public $table = 'account_settings'; // This must match your table's name.
        use Bucket, Common {
            Number as ID;
            Number as AccountID;
            String as Name;
            String as Value;
            Boolean as Deleted;
            Date as Genesis;
            Date as Mutation;
        }
    }

We'd then change our account class to look like this:

    use \Origin\DB\Child
    use \Origin\Utilities\Bucket\Bucket;
    use \Origin\Utilities\Bucket\Common;
    
    class Account extends \Origin\DB\DatabaseAssistant {
        public $table = 'accounts'; // This must match your table's name.
        use Bucket, Common {
            Number as ID;
            String as Email;
            String as Password;
            String as Salt;
            String as OAuth;
            Boolean as Deleted;
            Date as Genesis;
            Date as Mutation;
            Objects as AccountSettings; // A place to store all of this object's children.
        }
       
        // We need to tell Ori about our child.
        public function Children(){
             return array(
                // Parameters for child are as follows: This object's key, that object's value, where we want to store the result and the object itself.
                // You can also pass a parameters object to child as it's 5th item optionally if say you had a dual key or needed a specific date.
		(new Child('ID', 'AccountID', 'AccountSettings', (new AccountSetting())))
	     );
        }
    }

### Child Usage

Once you have a child setup using it is easy.

    // Select all accounts and their children:
    // Execute Statement
    $accounts = Selector::Get()->FetchObjects((new Account()), (new Parameters(
       ['Column' => 'Genesis', 'Value' => (new DateTime())->modify('-30 days'), 'Comparitor' => Parameters::LT]
    )), true);

You'll notice the only thing that we changed is by passing a 3rd parameter to fetch objects (true). Which designates that yes we want to fetch the children.

    // We can then say print a user's email and all of their settings:
    foreach($accounts as $account){
        echo $account->Email().' - ';
        foreach($account->AccountSettings() as $setting){
            echo $setting->Name().' : '.$setting->Value();
        }
    }

## Limit Statements

Limits can be added to queries by specifying a parameter with LimitStart and optionally LimitCount

    ['LimitStart' => 100, 'LimitCount' => 100] // Skip the first 100 records, fetch 100 records.

## Efficiency thoughts.

- Only ask for children when you need them.
- The parent child structure will only call the database one time per child type. What this means is you can have 1000 accounts with 1000 settings under each and the database will be queried only 2 times (one time for accounts and one time for settings). This is WAY more efficient than most systems and took a lot of effort to create correctly.

## Optional, but Recommended

Tables should use this trigger. It updates the mutation automatically when the row is updated so there's no need to write code to do this:

    DELIMITER //
    CREATE TRIGGER `update_accounts_trigger` BEFORE UPDATE ON `accounts`
     FOR EACH ROW SET NEW. `Mutation` = NOW()
    //
    DELIMITER ;