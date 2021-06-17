Sometimes while developing it can be useful to log a variable to a file so you can study it further. Ori has a built in log class.

## Use:

    use \Origin\Log\Log;

## Example usage:

    Log::Get()->Log('key', 'value', Log::SEVERITY_ERROR);

## Log Levels

Log will only write to a log file IF the log level is at least as low as the log level specified in settings.json. Log level of error will immediately end execution. If you're running a default install and want to log to the file without exiting set the log level to Log::SEVERITY_WARNING.

Possible Log Levels:

	SEVERITY_ERROR
	SEVERITY_WARNING / Won't exit, but will be placed in log.log as well as the log file you specify.
	SEVERITY_INFO // Things you may want to know about.
	
	// End of normal log levels. These are for debugging purposes (say if something is broken. You can then turn up the log level in settings.)
	SEVERITY_TRACE // For going through a process line by line.
	SEVERITY_KITCHEN_SINK // For logging things that aren't normally important to anyone.
	SEVERITY_EXCESSIVE // For logging everything including what you had for breakfast this morning.
        SEVERITY_SOMETHING_EXTRA // You shouldn't log to this level if you can help it.

## Log files

By default log will write to hidden/logs/log.log. You can specify a specific file to write to (without the .log at the end) like such:

     Log::Get('example')->Log('key', 'value', Log::SEVERITY_ERROR);

Note: Logging to log level error and warning will always write to log.log even if another log file is specified. In the case that one is it will write to BOTH log files.

## Notes:

- Remove log lines from your code prior to going to production unless you're using them to catch odd errors.