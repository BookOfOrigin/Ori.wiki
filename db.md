The database engine has sub systems which are not described in this file. I will eventually document those, but not right now.

Use Statement: use \Origin\DB\DB;
About: A [singleton](singleton) class that can connect to databases.

## Configuration

Databases are added to the databases.json file in hidden/config. Example file structure below:

    {
	"exampledatabase" : {
		"hostname" : "test",
		"username" : "test",
		"password" : "test",
		"database" : "test",
		"port" : "3306",
		"type" : "mysql"
	}
    }

You may specify a default database for your project by adding a line like this to the hidden/config/settings.json file in the "origin" section:

    "default_database": "exampledatabase"

## Binds

Our database engine uses named binds. What this means is that unlike many other PHP database engines you don't have to specify ? where you want variables or have to pass variables in any particular order.

Example bind: `:username`

SQL Example:

    SELECT
        Username,
        Password
    FROM
        accounts
    WHERE
        Username = :username`

## Query Function [(string) $sql, (array) $parameters]:

Returns all of the rows from the given query as a hashed array.

Example Usage: 

    private static $lookup_user = <<<'SQL'
    SELECT
        Username,
        Password
    FROM
        accounts
    WHERE
        Username = :username
    SQL;

    public function GetUsers($username){
        $users = DB::Get()->Query(static::$lookup_user, array(
              'username' => $username
         ));

         return $users;
    }

Example output:

    array(
       array(
           'Username' => 'test',
           'Password' => 'test',
       ),
       array(
           'Username' => 'example',
           'Password' => 'password'
       ),
     /* additional rows */
    );

## QueryFirstRow [(string) $sql, (array) $parameters]:

Almost identical to Query() this function returns just the first row it found in the database.

Example Usage: 

    private static $lookup_user = <<<'SQL'
    SELECT
        Username,
        Password
    FROM
        accounts
    WHERE
        Username = :username
    SQL;

    public function GetUser($username){
        $user = DB::Get()->QueryFirstRow(static::$lookup_user, array(
              'username' => $username
         ));

         return $user;
    }

Example output:

    array(
           'Username' => 'example',
           'Password' => 'password'
       );

## QueryFirstColumn  [(string) $sql, (array) $parameters];

Almost identical to Query() this function returns just the first column it found in the database.

Example Usage: 

    private static $lookup_user = <<<'SQL'
    SELECT
        Username,
        Password
    FROM
        accounts
    WHERE
        Username = :username
    SQL;

    public function GetUser($username){
        $user = DB::Get()->QueryFirstColumn(static::$lookup_user, array(
              'username' => $username
        ));

         return $user;
    }

Example output:

    array(
        'test',
        'example',
        /* additional rows */
    );

## QueryOne [(string) $sql, (array) $parameters];

Almost identical to Query() this function returns just the first column of the first row. This will almost always return a string.

Example Usage: 

    private static $lookup_user = <<<'SQL'
    SELECT
        Username,
        Password
    FROM
        accounts
    WHERE
        Username = :username
    SQL;

    public function GetUsername($username){
        $username = DB::Get()->QueryOne(static::$lookup_user, array(
              'username' => $username
         ));

         return $username;
    }

Example output:

    test

## Insert [(string) $table, (array) $parameters];

Inserts a new row into the database for a given table. Accepts a hashed array of parameters for the row. This will automatically generate binds for you.

Returns: true on success, false on failure

Example Usage:

    $username = 'test';
    $password = 'example';

    DB::Get()->Insert('accounts', array(
         'Username' => $username,
         'Password' => $password,
         /* additional columns here */
    ));`

## Update [(string) $table, (array) $parameters, (string) $where, (array) $where_parameters];

This updates rows in the database. 

Returns: true on success, false on failure.

Example Usage:

    $where = 'Username = :username';

    $username = 'test';
    $password_new = 'test';

    DB::Get()->Update('accounts', array(
         'Password' => $password_new,
         /* additional columns to update here here */
    ), $where, array(
         'Username' => $username,
         /* additional where clause binds */
    ));`

This looks more complicated than it is. If you want to use traditional SQL update statements call Execute() instead.

## Execute [(string) $sql, (array) $parameters, (string)];

This should only be called if you don't care about the output of the query. Works identically to Query() just different function name.

## Remove [(string) table, (string) $where, (array) $where_parameters];

If you're considering calling this contact Justin first. Read rules again.

## __construct()

In many classes you may end up calling the database several times. Thus in some cases it can become time saving and memory efficient to assign the database obect to a variable instead of calling DB::Get() each time. Example:

    $database = DB::Get();
    $database->Query();

## Database Selection

In the vast majority of our projects there is only one database. It is therefore recommended you set a default database.

In the event you have more than one and need to call upon it here is an example:

    DB::Get('databasename')->Query();