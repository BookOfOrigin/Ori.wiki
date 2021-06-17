Settings is a class that is designed to retrieve value(s) from json settings files located in hidden/config. Settings is a [singleton](singleton].

## Use

     use \Origin\Utilities\Settings;

## Single Value Request

Returns a single string from settings.json. In this case the site title value.

    Settings::Get()->Value(['site', 'title']);

Example Result:

    Ori Example Site

## Multiple Value Request

Returns an [array object](http://php.net/manual/en/class.arrayobject.php) containing all of the values under a given key.

    Settings::Get()->Values(['site']);

Example Result:

    array(
        'title' => 'Ori Example Site'
    )

## Default Behavior.

Settings will by default read values from settings.json unless it is told to read a different file when called. If you wish to pull from a different settings file specify the name (without .json) in the Get() call. Example:

    Settings::Get('databases')->Value(['test', 'hostname']);

## Editing / Updating Configurations

The system now has localized and cached versions of each config file. What this means in practice is that your local changes to various settings files should now happen in the local directory. Changes you intend to commit should be made in the base hidden/config directory. In the event you want to change a setting in the global config that already exists you may need to delete said setting from the local config on the target systems in question.