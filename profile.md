Sometimes while debugging why something is executing slowly you need to actually time how long each piece takes. Good news Ori supports this too.

## Use:

    use \Origin\Utilities\Profile;

## Non-loop usage:

This is used when you aren't inside a loop to determine how long something takes:

     Profile::Get()->Start('example');
     // Code you want to profile.
     Profile::Get()->End('example');

Example log output:

    Total time for example: 12 ms

You can log as many unique events as you like or strings of code. Just change 'example' in the code above to be whatever it is you're profiling EG:

     Profile::Get()->Start('chicken crosses the road');
     // Chicken crossing the road
     Profile::Get()->End('chicken crosses the road');

Example log output:

     Total time for chicken crosses the road: 4 ms

## Loop usage:

This is used when you'd like to log the average time each iteration of a loop takes to complete:

    for($i=0;$i<1000;$i++){
        Profile::Get()->Start('iterations example');
        // Execute code in loop.
        Profile::Get()->Stop('iterations example');
    }
    Profile::Get()->End('iterations example');

Example log output:

     iterations example had 1000 iterations over 230 ms with an average time of 0.3 ms, a high of 1 ms and a low of 0.1 ms.

## Log file

By default profile will log to hidden/logs/profile.log
